# IVR and OBD database procedures explained

Dec 20, 2026 · @Aryan

The scripts build two MariaDB/MySQL databases: **IVR** (inbound calls, which logs every call event into a daily table and rolls it up for reports) and **OBD** (outbound dialing, which turns a contact list into scheduled calls, retries failures and tracks quota). There are 4 IVR procedures with 2 events, and 20 OBD procedures with 1 event and 1 trigger.

## How the pieces fit

Each database has one top-level script that creates the user and database, then `source`s the other files in a fixed order. Run the top-level script; the others are not meant to be run alone.

| Top-level script | Database / user | What it loads, in order |
| --- | --- | --- |
| CreateIvrdb.sql | `ivr` / `ivr` (drops and recreates it) | IvrUserMgmtCreateDb, IvrCreateTables, IvrCreateProcedure, IvrUserMgmtInsertDefault, IvrInsertDefault, IvrApplBuilderCreateTable, IvrApplBuilderInsertDefault, IVR\_CREATE\_EVR\_DETAILS, IVR\_DELETE\_IVR\_EVR\_DETAILS, IvrCreateEvents. Also turns on the event scheduler. |
| LoadIvrIntoExistingDb.sql | whatever database you are connected to (e.g. `mdbivr`) | Same list as above, without creating a user or database |
| CreateIvrNewdb.sql | `ivr_new` / `ivr_new` | Only IvrCreateTables and IvrInsertDefault: tables and data, no procedures or events |
| CreateObdDb.sql | `obd` / `obd` | Only the empty database and user (latin1) |
| CreateObdObjects.sql | `obd` | ObdCreateTables, ObdInsertDefault, ObdCreateProcedure, ObdCreateTrigger, plus the tables `obd_complete_mis_cumulative` and `procedure_exc_time`. The GUI files are commented out. |
| CreateObd\_BMPdb.sql | `BMP_db` / `OBD_BMP` | OBD\_BMPCreateTables, ObdInsertDefault, ObdCreateProcedure, ObdCreateTrigger, ObdGuiInsertDefault, ObdGuiCreateProc. No GUI event. |
| ObdGuiCreateDb.sql | creates `obd` MIS tables, then switches to `ivr` | ObdGuiInsertDefault, ObdGuiCreateProc, ObdGuiCreateEvent: the 30-minute OBD report rollup |

The `*InsertDefault` files hold seed data: config keys in `ivr_config_main`, GUI menus and permissions, EVR event/cause/reason names, the two default retry policies, and the start time for each report job. IvrTssGuiInsertDefault and OBDTssGuiInsertDefault hold report definitions that point at a Vertica database, with placeholders like `<IVR_VERTICA_DB_IP>` to fill in.

The term **EVR** (event record) appears everywhere. It is one row per call event, stored in a table per day named `IVR_EVR_DETAILS_DDMM` (for example `IVR_EVR_DETAILS_2012` for 20 December). Each row carries an event, cause and reason code that the `ivr_evr_*_mast` tables give names to.

## IVR procedures and events

The IVR side does two jobs: keep a fresh EVR table for every day and drop old ones, and add up each day’s EVRs into a summary table for the GUI’s reports.

### Daily EVR tables

**CREATE\_IVR\_EVR\_DETAILS\_PROC(i\_days)** builds the name `IVR_EVR_DETAILS_` + the date `i_days` from today as DDMM. It checks `information_schema` for that table in schema `IVR` and, if it is missing, creates it with 17 columns: the event/cause/reason codes, caller (`CLG_NUM`) and called number (`CLD_NUM`), a call reference number, content played, duration, charge, `GEN_TIME`, and the OBD `SCHEDULE_ID` and `CAMP_ID`. `i_days = 1` makes tomorrow’s table, `0` makes today’s.

**DELETE\_IVR\_EVR\_DETAILS\_PROC(i\_days)** builds the name for the date `i_days` ago and drops that table if it exists. It does nothing when `i_days` is 0, so it can never drop today’s table.

**IvrCreateEvents.sql** schedules both:

- `CALL_CREATE_IVR_EVR_DETAILS` runs every day from install time and calls `CREATE_IVR_EVR_DETAILS_PROC(1)`, so tomorrow’s table always exists before midnight. The script also calls it once with 0 at install to create today’s table.
- `CALL_DELETE_IVR_EVR_DETAILS` runs every day and calls `DELETE_IVR_EVR_DETAILS_PROC(30)`, so about 30 days of EVR tables are kept.

The DDMM name has no year, so a table name comes round again every year. The 30-day delete is what stops last year’s table from still being there.

### MIS rollup

**ivr\_mis\_cumulative\_main\_proc()** is the entry point. It:

1. Sets `start_time` to now minus 1 minute.
2. Reads `from_date` for `IVR_SNAPSHOT_CUMULATIVE_PROC` in `GUI_PROCEDURE_EXC_TIME` (the last time it ran; seeded with the install time).
3. Loops day by day from `from_date` to `start_time`, and for each day calls the sub-procedure on that day’s `IVR_EVR_DETAILS_DDMM` table.
4. If any day fails, rolls back to a savepoint and stops. If all succeed, moves `from_date` to `start_time`, so the next run picks up exactly where this one ended.

**gui\_mis\_snapshot\_cumulative\_proc(mis\_table, from, to, OUT EXCEPTION\_KEY)** handles one day’s table:

1. Checks there is at least one row between `from` and `to`. A missing table, empty table or no rows just ends the call quietly.
2. Groups those rows by date, event, cause and reason into a temporary table, with `SUM(DURATION)` and `COUNT(*)`.
3. Inserts each group into `IVR_SNAPSHOT_CUMULATIVE`. If the row for that date and code already exists (duplicate key 1062), it adds to `COUNT` and `EVR_DURATION` instead.
4. Sets `EXCEPTION_KEY = 1` on any other SQL error so the main procedure rolls back.

No event in these files calls `ivr_mis_cumulative_main_proc`. It must be run by the application, a cron job, or an event created elsewhere.

## OBD campaign scheduling

A **client** (`obd_client_mast`) owns **campaigns** (`obd_campaign_mast`). Each campaign points at a **dial list** (`obd_dl_mast` + `obd_dl_details`, one row per number). Scheduling a campaign copies each number into `obd_schedule` as one row per call, with a start and end time. The dialer then picks up rows with `schedule_status = 0`.

### obd\_val\_and\_sch\_camp\_proc: the entry point

The application calls this to launch or relaunch a campaign. It takes client id, campaign id and the home time zone in minutes, and returns about 17 OUT values (the result code in `o_scheduler`, plus the campaign’s flags, list id, counts, times and caller id).

1. **Parallel limit.** If the client already has `in_progress` campaigns at or above config `SYS_OBD_NUM_OF_PARALLER_CAMPS_FOR_EACH_CLIENT` (seeded as 1) and this one is not active, it returns 207 and stops.
2. **Calling window.** Calls `obd_get_allowed_timeframe_proc` to get the start and end time. 205 (no valid window) sets the campaign to Stopped (10). 202 (already past its end) sets it to Expired (6) and frees the list. 201 (holiday) sets it to Stopped.
3. **Time zone.** If the client’s `gmt_time_zone_flag` is 1, passes both times through `obd_get_timezone`.
4. **First launch (campaign status 0, Created).** The list must be status 0 (free), otherwise it returns 203. It then copies the list into `obd_schedule`, skipping any number that starts with a prefix in `obd_bl_mast` (the system blacklist, client 0, or this client’s own). If the list’s `dl_type` is 4 (text-to-speech), it calls `tts_plc_hldr_sub` instead. Then `obd_blacklist_evr` logs an EVR for every number that was skipped.
5. **Nothing to call.** If no schedule rows were created (every number blacklisted), the campaign becomes Completed (5) and it returns 211. Otherwise `list_rec_count` is set to the row count.
6. **Relaunch (status 9 or 2).** For a Rescheduled or Active campaign, pending schedule rows get the new start and end time.
7. **Too late.** If the window’s start is after the campaign’s end, everything is stopped: campaign Stopped, list freed, pending rows set to Stopped, return 212.
8. **Success.** On 208, 226 or 210 the campaign becomes Scheduled (1), the client’s `in_progress` goes up by 1, and the list is marked in use (2). If the start is in the future, it returns 209 and the campaign is Rescheduled (9) with that `launch_time`.

### Helpers it uses

**tts\_plc\_hldr\_sub(client, camp, list, launch, end)** does the same copy into `obd_schedule` for a TTS list. It takes the campaign’s `tts_msg` and replaces the placeholders `__$1__` to `__$5__` with the number’s `dl_param1` to `dl_param5`, storing the personalised text in `param_6`. Blacklisted numbers are skipped the same way.

**obd\_get\_allowed\_timeframe\_proc(camp, client, tz\_flag, holiday\_flag, OUT start, OUT end, OUT status)** works out when the campaign may call. It reads the barring hours (night hours when no calls are allowed) from config: `SYS_OBD_BARRING_START_HOUR` (seeded as 3) and `SYS_OBD_BARRING_END_HOUR` (seeded as 9).

- With the client’s time zone flag on, it uses the client’s time slots in `TIME_ZONE_MAST`/`TIME_ZONE_DETAILS`. It finds the slot that contains the current hour, or the next slot later today, or the first slot tomorrow, and moves past holidays.
- With the flag off and no barring (both 0), the window runs from now (past holidays) to the day before the next holiday, or the campaign’s end.
- With the flag off and barring set, it calls `obd_get_schedule_time_against_barring`, moves the start past holidays, and ends the window at the next holiday or the campaign’s end time of day.
- If it ends up with no start or end, it returns 205 with times of 1900-01-01.

**obd\_get\_schedule\_time\_against\_barring(from, to, bar\_start\_hour, bar\_end\_hour, …)** cuts the barring hours out of a time range. If `from` is before today’s barring start, the window is `from` up to the barring start (or `to`, if earlier). If `from` is inside the barring hours, the window starts when barring ends and runs to the next day’s barring start (or `to`). If `from` is already past `to`, it returns 202 (expired). If no time is left, it returns 205.

**obd\_check\_holiday\_proc(date, client, camp, holiday\_flag, OUT date)** returns the first non-holiday date on or after `date`, checking up to 15 days ahead. It uses the client’s holidays in `HOLIDAY_MAST`/`HOLIDAY_DETAILS`. It returns NULL when today is both a holiday and the campaign’s last day. With the holiday flag off, it returns the date unchanged.

**obd\_get\_timezone(client, list, date, home\_tz, OUT date)** reads the list’s min and max time zones and works out an offset, but it never uses the offset. It returns the date unchanged (`CONVERT_TZ` from +00:00 to +00:00).

**obd\_blacklist\_evr(camp, caller\_id, client, list)** writes one EVR row to today’s `ivr_evr_details_DDMM` table for every list number that matches a blacklist prefix. It creates that table if it is missing. Event 51, cause 52, and reason 206 for the system blacklist or 212 for the client’s own blacklist.

## OBD call results and retries

### obd\_resp\_status\_update\_proc: after every call attempt

The dialer calls this once per finished attempt. Inputs: schedule id, schedule status (2 = completed, 3 = stopped/failed), the network error id, call and setup duration, DTMF keys pressed, home time zone, and `in_quota_mod` (how much quota the call used). It returns `o_result` (1 = handled, 252 = channel not available, 0 = SQL error).

It first loads the schedule row with its campaign, client and retry policy. Then:

1. **Channel not available** (error 34, 41 or 44). The attempt does not count. It lowers `calls_in_progress` (and `first_attempt_count` on a first attempt). It moves the call `SYS_OBD_CHANNEL_NOT_AVAIL_SCH_TIME` minutes later (seeded as 1) through `get_next_tf`, or marks it Expired (5) if no window is left. Returns 252.
2. **Completed (status 2).** Adds 1 to the campaign’s `success_count`, adds `in_quota_mod` to its `used_quota`, takes it off the client’s `available_quota`, marks the row Completed, and logs the attempt in `obd_schedule_attempt`. For a type-3 quick-launch app it also looks up the keyword for the DTMF pressed, but does nothing with it.
3. **Failed (status 3).** It maps the error to a retry column and EVR reason:

| Network error | Meaning | Retry column used | Reason code |
| --- | --- | --- | --- |
| 17 | Busy | SUBS\_BUSY\_AT | 244 |
| 18, 19 | No answer | NO\_ANSWER\_AT | 243 |
| 20 | Not reachable | NOT\_REACH\_AT | 241 |
| 21, 27 | Switched off | SWITCH\_OFF\_AT | 242 |
| anything else | Other | none (no retry) | 251 |

4. **No retry** if the client’s `retry_policy_flag` is 0, the campaign’s retry policy is -1 (“No Retry”), or the error is “other”. The row is Stopped, `failure_count` goes up, and quota is charged.
5. **Retry** while attempts are below the policy’s `num_of_attempts + 1`. `col_sel_proc` gives the wait in minutes for this attempt number. `get_next_tf` finds the next allowed window from now plus that wait. If one exists, the row goes back to Scheduled (or Paused/Stopped if the campaign is), with the new times. If none exists, the row is Stopped and counted as a failure.
6. **Last attempt** (attempts = `num_of_attempts + 1`). The row is Stopped and counted as a failure.
7. Every path ends by calling `reschedule_camp` to see whether the campaign is now finished.

### Helpers

**col\_sel\_proc(column, attempt, policy, INOUT minutes)** reads the retry wait from `OBD_RETRY_POLICY`. For example column `NO_ANSWER_AT` and attempt 2 reads `NO_ANSWER_AT2`. Attempts above 5 use column 5. There are two seeded policies: 0 “Default” (1 retry, 1 minute apart) and -1 “No Retry”.

**get\_next\_tf(client, camp, time, OUT start, OUT end, OUT valid)** finds the next time a call may be placed on or after `time`, at most 7 days ahead and not past the campaign’s end. It skips the client’s holidays if the holiday flag is on. With the time zone flag on, it uses the client’s time slots (the current slot, the next one today, or the first one on the next non-holiday day). Otherwise it uses `obd_get_schedule_time_against_barring`, or just `time` to the campaign’s end if there is no barring. `valid` = 1 means a window was found.

**reschedule\_camp(camp, client, dispatcher\_exit)** decides whether a campaign is done.

- If `success_count + failure_count = list_rec_count`, every number has a final result. The campaign becomes Completed (5), the list is freed (0) and the client’s `in_progress` goes down by 1.
- Otherwise, if no calls are in progress and the campaign is no longer Active, or all first attempts are done (or the dispatcher has stopped), the list is freed. The campaign becomes Retry Rescheduled (11) with `launch_time` set to the earliest pending retry. It then waits for retries.
- With `dispatcher_exit = 1` it only acts if nothing is in progress and the campaign is Active.
- Any SQL error is silently ignored (empty error handler).

## OBD quota and account expiry

Each client has an `allocated_quota` and an `available_quota`, and each campaign has a `camp_quota` and `used_quota`. Calls spend quota in `obd_resp_status_update_proc`. These procedures refill it and shut down expired accounts.

**obd\_client\_quota\_reset(client, reset\_interval, alert\_flag, OUT reset\_done)** refills a client’s quota on a schedule. It is meant to be called repeatedly (for example hourly) by the application. `alert_flag` is a 20-character string of 0/1 switches, and characters 8, 9 and 10 remember whether today’s daily, weekly or monthly reset already ran.

- Interval 1 (daily): at hour 0, if character 8 is 0, sets `available_quota = allocated_quota` and sets character 8 to 1. At any other hour it sets character 8 back to 0, ready for the next midnight.
- Interval 4 (weekly): the same on Sunday, using character 9.
- Interval 5 (monthly): the same on the 1st of the month, using character 10.
- When a reset happens (`reset_done = 1`), it adds the client’s `allocated_quota` to `camp_quota` of every campaign that has schedule rows.
- It prints many debug lines (“R3”, “R4” and so on), which show as extra result sets to the caller.

**obd\_client\_add\_quota(client, quota, alert\_flag)** tops up a client by hand. It saves the new `alert_flag`, resets `add_to_current_quota` to 0, and adds `quota` to `camp_quota` of each of this client’s campaigns that have schedule rows.

**obd\_quota\_reset\_interval()** does nothing. It only sets three local variables (daily = 1, weekly = 2, monthly = 3) that disappear when it returns. Both quota procedures call it.

**obd\_alert\_on\_accnt\_expiry(client, INOUT expired)** checks whether the client’s `expiry_date` has passed while the client is not already Inactive. If so it:

1. Sets the client to Inactive (1).
2. Sets every campaign that is Created, Scheduled, Active, Paused, Rescheduled or Retry Rescheduled to Expired (6).
3. Sets every schedule row of every campaign of that client to Expired (5).
4. Commits and returns `expired = 1`. Otherwise it returns 0.

## OBD EVR logging, MIS reporting, event and trigger

**obd\_generate\_evr(event, cause, reason, ref\_id, short\_code, mode, call\_ref, called, calling, content, duration, charge, gen\_time, schedule\_id, camp\_id)** writes one EVR row into today’s `ivr_evr_details_DDMM` in the current database, creating the table first if it is missing. It is the general-purpose “log an event” call for the OBD side.

**mis\_obd\_cumulative\_main\_proc()** is the OBD version of the IVR rollup. It reads the last run time for `MIS_OBD_COMPLETE_CUMULATIVE_PROC` from `obd.procedure_exc_time` and stops if there is none. Then it loops one day at a time up to now minus 1 minute. For each day whose `ivr_evr_details_DDMM` table exists in schema `obd`, it calls the sub-procedure, and skips days with no table. If every day succeeds, it moves the run time forward.

**mis\_obd\_comp\_cumulative\_proc(table, from, to, OUT exception\_key)** keeps only OBD-relevant rows: events 51, 53 or 54 with cause 51 or 52, or any of the reasons 206, 212, 221–223, 241–245, 247–249 and 251. It groups them by hour, campaign, event, cause and reason. It looks up each campaign’s client and adds the counts and durations into `obd.obd_complete_mis_cumulative`. An existing row for the same hour and codes is added to, not replaced.

**call\_mis\_obd\_cumulative\_main\_proc()** is a wrapper that calls the main procedure, then commits, or rolls back on error.

**MIS\_CUMULATIVE\_EVENT** runs that wrapper every 30 minutes from install time. It is created only by ObdGuiCreateDb.sql (in the `ivr` database). CreateObdObjects.sql has it commented out and CreateObd\_BMPdb.sql leaves it out.

**tgr\_obd\_retry\_policy** is a trigger that runs before a row is deleted from `obd_retry_policy`. Any campaign using that policy is switched to policy 0 (“Default”), so campaigns never point at a deleted policy. ObdInsertDefault turns on `NO_AUTO_VALUE_ON_ZERO` so that policy 0 really gets id 0.

**get\_next\_priority()** picks the next schedule from `obd_schedule_test` by priority 0–3. It uses counters in `priority_levels` so that a level gets at most 2 turns before a lower level gets one. Neither table is created by any of these scripts, so this looks like test or unused code. Calling it as installed would fail.

## Status and reason codes

These numbers are hard-coded as constants inside the procedures.

| Code set | Values |
| --- | --- |
| Campaign status (`camp_status`) | 0 Created, 1 Scheduled, 2 Active, 3 Inactive, 4 Paused, 5 Completed, 6 Expired, 7 Archived, 8 Deleted, 9 Rescheduled, 10 Stopped, 11 Retry rescheduled |
| Schedule row status (`schedule_status`) | 0 Scheduled (waiting to dial), 1 In progress, 2 Completed, 3 Stopped, 4 Paused, 5 Expired |
| Client status | 0 Active, 1 Inactive, 2 Deleted, 3 Suspended |
| Dial list status (`dl_status`) | 0 Free, 2 In use |
| Scheduling results (`o_scheduler`) | 201 holiday, 202 campaign expired, 203 list already in use, 205 no valid time window, 207 too many parallel campaigns, 208 scheduled, 209 rescheduled for later, 210 retry rescheduled, 211 every number blacklisted, 212 stopped (start after end), 224 system error, 226 dispatched |
| Call result reasons | 241 not reachable, 242 switched off, 243 no answer, 244 busy, 251 other, 252 channel not available |
| Blacklist reasons (EVR) | 206 system blacklist, 212 client blacklist |
| Network error ids (input) | 17 busy, 18/19 no answer, 20 not reachable, 21/27 switched off, 34/41/44 channel not available |
| Retry policies | 0 Default, -1 No retry |

## Things in the code worth checking

These come from reading the scripts. Nothing was run against a database, so confirm each one on your server before changing anything. The first four are most likely to break things.

1. **Upper-case table names.** The procedures use names like `OBD_CAMPAIGN_MAST` and `IVR_CONFIG_MAIN`, but the tables are created in lower case. On Linux this only works if the server runs with `lower_case_table_names=1`. Otherwise calls fail with “table doesn’t exist”.
2. **Holiday and time zone tables in `obd`.** ObdCreateTables.sql creates `obd_holiday_mast`, `obd_holiday_details`, `obd_time_zone_mast` and `obd_time_zone_details`. The procedures read `holiday_mast`, `holiday_details`, `time_zone_mast` and `time_zone_details`, which only exist in `BMP_db`. In `obd`, `obd_get_allowed_timeframe_proc` queries `HOLIDAY_MAST` on its normal path, so scheduling a campaign would fail there.
3. **EVR time lost on the OBD side.** `obd_generate_evr` and `obd_blacklist_evr` create `ivr_evr_details_DDMM` with `gen_time DATE`, so the time of day is dropped. The OBD MIS rollup compares `gen_time` against its last run time. So rows from the current day can be skipped, and the hourly buckets all land on 00:00.
4. **OBD MIS reads the wrong database.** `mis_obd_cumulative_main_proc` checks that the day’s table exists in schema `obd`. `mis_obd_comp_cumulative_proc` then reads it from `DATABASE()`, which is `ivr` when installed by ObdGuiCreateDb.sql (or `BMP_db`). It also always writes to `obd.obd_complete_mis_cumulative`, even in `BMP_db`.
5. **Hard-coded schema `IVR`.** Both IVR EVR procedures look for the table in schema `'IVR'`. In `ivr_new`, `mdbivr` or any other database name, the delete never finds anything to drop. The create proc tries to create a table that already exists, and errors because its error handler is commented out.
6. **Quota reset adds too much.** In `obd_client_quota_reset` the campaign cursor is not filtered by client and has no `DISTINCT`. One client’s reset adds its quota to every client’s campaigns, once per schedule row. Its interval codes (1, 4, 5) also do not match `obd_quota_reset_interval` (1, 2, 3).
7. **No-op procedures.** `obd_get_timezone` returns the date unchanged and `obd_quota_reset_interval` does nothing. A client with `gmt_time_zone_flag = 1` gets no time zone shift.
8. **launch\_time wiped.** When `obd_val_and_sch_camp_proc` gets 205 (no valid window), it sets `launch_time = o_launch_time`, which has not been set yet, so `launch_time` becomes NULL.
9. **Silent failures.** `reschedule_camp` has an empty error handler, so errors disappear. In `obd_resp_status_update_proc`, if the first lookup finds no row (for example the campaign’s retry policy is missing), every update targets campaign 0 and changes nothing, with no error.
10. **NULL arguments.** `obd_generate_evr` builds its INSERT by joining strings. A NULL number such as `ref_id` makes the whole statement NULL and the call fails.
11. **IVR MIS never scheduled.** No event calls `ivr_mis_cumulative_main_proc`. If the GUI reports look empty, check that something runs it.
12. **Credentials.** Every database user’s password equals its user name (`ivr`/`ivr`, `obd`/`obd`, `OBD_BMP`/`OBD_BMP`), and the `ivr` user gets `ALL PRIVILEGES ON *.*` (the whole server). Change these outside a test setup.
