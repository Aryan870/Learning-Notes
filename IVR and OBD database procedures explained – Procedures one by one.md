# Procedures one by one

For each procedure: who calls it, what goes in and out, which tables it reads and writes, and what it does step by step. “Reads” means it only looks at the table; “Writes” means it inserts, updates, creates or drops.

## IVR procedures and events

### 1. CREATE\_IVR\_EVR\_DETAILS\_PROC

- **Called by:** event CALL\_CREATE\_IVR\_EVR\_DETAILS every day with 1, and once at install with 0.
- **In:** `i_days`, how many days from today.
- **Reads:** `information_schema.tables`, to see if the table exists.
- **Writes:** creates `IVR_EVR_DETAILS_DDMM`.

1. Work out the date: today + `i_days`. Format it as day and month, e.g. 21 December gives `2112`.
2. Build the table name, e.g. `IVR_EVR_DETAILS_2112`.
3. Ask `information_schema` whether that table exists in schema `IVR`.
4. If not, create it with the 17 EVR columns. If it exists, do nothing.

### 2. DELETE\_IVR\_EVR\_DETAILS\_PROC

- **Called by:** event CALL\_DELETE\_IVR\_EVR\_DETAILS every day with 30.
- **In:** `i_days`, how many days back.
- **Reads:** `information_schema.tables`.
- **Writes:** drops `IVR_EVR_DETAILS_DDMM`.

1. Work out the date `i_days` ago and build the table name.
2. If the table exists and `i_days` is above 0, drop it. Today’s table can never be dropped.
3. On any error, print “Error Occurred” and stop.

### 3. Event CALL\_CREATE\_IVR\_EVR\_DETAILS

Runs once a day, starting from the moment it is installed, and calls procedure 1 with 1. Tomorrow’s table therefore exists before midnight. Events only run when the server’s `event_scheduler` is ON, which CreateIvrdb.sql switches on.

### 4. Event CALL\_DELETE\_IVR\_EVR\_DETAILS

Runs once a day and calls procedure 2 with 30, so about one month of daily tables is kept.

### 5. ivr\_mis\_cumulative\_main\_proc

- **Called by:** nothing in these scripts. The application or a scheduler must call it.
- **In / Out:** nothing.
- **Reads:** `GUI_PROCEDURE_EXC_TIME`.
- **Writes:** `GUI_PROCEDURE_EXC_TIME` (through procedure 6 also `IVR_SNAPSHOT_CUMULATIVE`).

1. Set `start_time` = now minus 1 minute. The minute gap avoids counting rows still being written.
2. Start a transaction and set a savepoint.
3. Read `from_date` for `IVR_SNAPSHOT_CUMULATIVE_PROC`. This is where the last run stopped.
4. For each day from `from_date` up to `start_time`, call procedure 6 with that day’s table name and the range `from_date` to `start_time`.
5. If procedure 6 reports an error, roll back to the savepoint and stop the loop.
6. If all went well, save `start_time` as the new `from_date`, then commit.

### 6. gui\_mis\_snapshot\_cumulative\_proc

- **Called by:** procedure 5, once per day.
- **In:** table name, from time, to time. **Out:** `EXCEPTION_KEY` (0 fine, 1 error).
- **Reads:** the day’s `IVR_EVR_DETAILS_DDMM`.
- **Writes:** `IVR_SNAPSHOT_CUMULATIVE`, and a temporary table `MIS_TEMP_TABLE`.

1. Look for one row in the range. If the table is missing or has no rows in range, leave quietly (this is not an error).
2. Make a temporary table and fill it with one row per date + event + cause + reason, with the number of rows and total duration.
3. Go through the temporary rows one by one and insert each into `IVR_SNAPSHOT_CUMULATIVE`.
4. If that date and code combination is already there (duplicate key), add the new count and duration to it instead.
5. On any other error, set `EXCEPTION_KEY = 1` so procedure 5 rolls back.

## OBD: launching a campaign

### 7. obd\_val\_and\_sch\_camp\_proc

- **Called by:** the OBD application when a campaign is started, restarted or relaunched.
- **In:** client id, campaign id, home time zone (minutes). **Out:** `o_scheduler` (the result code) plus the campaign’s details: flags, list id, record count, blacklisted count, launch and end time, type, status, quota, call limit, caller id.
- **Reads:** `ivr_config_main`, `obd_campaign_mast`, `obd_client_mast`, `obd_dl_mast`, `obd_dl_details`, `obd_bl_mast`, `obd_schedule`.
- **Writes:** `obd_schedule` (new rows), `obd_campaign_mast` (status, launch time, record count), `obd_client_mast` (`in_progress`), `obd_dl_mast` (`dl_status`).
- **Calls:** procedures 10, 13, 8, 9.

1. Read the parallel campaign limit from config, the campaign row and the client row.
2. If the client already runs as many campaigns as allowed and this one is not active, return 207 (limit reached).
3. Ask procedure 10 for the allowed start and end time.
   - 205 (no window): mark the campaign Stopped (10) and finish.
   - 202 (past its end date): mark it Expired (6). If it was Active, free the list and lower the client’s `in_progress`. Finish.
   - 201 (holiday): mark it Stopped and finish.
4. If the client uses GMT time zones, pass both times through procedure 13. Otherwise use them as they are.
5. **If the campaign is new (status 0):**
   1. Check the list is free (status 0). If not, return 203 and finish.
   2. Count the numbers in the list.
   3. If the list is a TTS list (`dl_type` 4), call procedure 8. Otherwise copy each number into `obd_schedule` with the window and the list’s five values, leaving out any number whose start matches a blacklist entry.
   4. Call procedure 9 to log the blacklisted numbers.
   5. Count the schedule rows made. If there are none, mark the campaign Completed (5) and return 211. Otherwise save the count in `list_rec_count`.
   6. If the start time is in the future, mark the campaign Rescheduled (9) with that `launch_time` and return 209. Otherwise return 208.
6. **If it is Rescheduled (9):** move the waiting rows’ times to the new window. Return 209 if the start is still in the future, else 226.
7. **If it is Active (2):** move the waiting rows’ times, mark it Rescheduled, return 209.
8. **If it is Retry rescheduled (11):** return 210.
9. If the window starts after the campaign’s end date, stop everything: campaign Stopped, list freed, waiting rows Stopped, return 212.
10. On 208, 226 or 210, mark the campaign Scheduled (1), add 1 to the client’s `in_progress`, and mark the list In use (2).

### 8. tts\_plc\_hldr\_sub

- **Called by:** procedure 7 for text-to-speech lists.
- **In:** client id, campaign id, list id, launch time, end time.
- **Reads:** `obd_campaign_mast` (`tts_msg`), `obd_dl_mast` (`param1_key`…`param5_key`), `obd_dl_details`, `obd_bl_mast`.
- **Writes:** `obd_schedule`.

1. Read the campaign’s message text and the list’s parameter names.
2. For every number in the list that is not blacklisted, insert a schedule row.
3. In that row, take the message and replace `__$1__` with the number’s first value, `__$2__` with the second, up to `__$5__`. Save this personal text in `param_6`.

As installed this procedure cannot work: neither `obd_campaign_mast.tts_msg`, `obd_dl_mast.param1_key` nor `obd_schedule.param_6` exists in the table scripts. Its error handler prints the error and the campaign ends up with no rows.

### 9. obd\_blacklist\_evr

- **Called by:** procedure 7 after a new campaign’s schedule is built.
- **In:** campaign id, caller id, client id, list id.
- **Reads:** `information_schema.tables`, `obd_dl_details`, `obd_bl_mast`.
- **Writes:** today’s `ivr_evr_details_DDMM` (creates it if missing).

1. Build today’s table name and create the table if it does not exist.
2. Insert one event row for every list number that matches the system blacklist (client 0): event 51, cause 52, reason 206.
3. Insert one event row for every list number that matches the client’s own blacklist: reason 212.

A number on both lists gets two rows.

## OBD: working out when calls may go out

Three rules limit calling times. **Barring hours** are a nightly quiet period for everyone (config, seeded as 3:00 to 9:00). **Holidays** are dates a client does not call on, if its `holiday_flag` is 1. **Time slots** are fixed daily hours for a client, if its `time_zone_flag` is 1.

### 10. obd\_get\_allowed\_timeframe\_proc

- **Called by:** procedure 7, when a campaign is launched.
- **In:** campaign id, client id, time zone flag, holiday flag. **Out:** start time, end time, status (201 holiday, 202 expired, 205 no window, 224 otherwise).
- **Reads:** `ivr_config_main`, `OBD_CAMPAIGN_MAST`, `TIME_ZONE_MAST`, `TIME_ZONE_DETAILS`, `HOLIDAY_MAST`, `HOLIDAY_DETAILS`.
- **Writes:** nothing.
- **Calls:** procedures 11 and 12.

1. Read the barring start and end hours from config.
2. **Client uses time slots:**
   1. Find the slot that covers the current hour.
   2. Move today past holidays with procedure 12. If that gives nothing, return 201.
   3. Window = that day at the slot’s start hour to the slot’s end hour.
   4. If no slot covers now, take the next slot later today. If there is none, take the first slot of the next non-holiday day. If the client has no slots at all, return 205.
   5. If the window starts after the campaign’s end, return 205.
3. **No time slots and no barring (both hours 0):**
   1. Start = now moved past holidays (procedure 12). Nothing found gives 201.
   2. End = one second before the client’s next holiday, or the campaign’s end time if there is no holiday before it.
4. **No time slots, barring set:**
   1. Ask procedure 11 for a window from now to the campaign’s end that avoids the barring hours. If it returns none, pass its status on (202 or 205).
   2. Move that start past holidays (procedure 12). Nothing found gives 201.
   3. End = the day before the next holiday, or the campaign’s end time of day.
5. If start or end is still empty, return 205 with both times set to 1900-01-01.

### 11. obd\_get\_schedule\_time\_against\_barring

- **Called by:** procedures 10 and 14.
- **In:** range start, range end, barring start hour, barring end hour. **Out (in/out):** window start, window end, status.
- **Reads / Writes:** no tables. Pure time arithmetic.

1. If the range start is already past its end, return 202 (expired) with no window.
2. Work out today’s barring period: from the barring start hour to the barring end hour. If the end hour is smaller, it ends the next day.
3. If the range starts before barring begins, the window runs from the range start to barring start, or to the range end if that comes first.
4. If the range starts during or after barring, and the range end is after barring ends, the window starts when barring ends (or at the range start if later). It runs to tomorrow’s barring start, or to the range end if that comes first.
5. Otherwise there is no time left: return 205.

### 12. obd\_check\_holiday\_proc

- **Called by:** procedure 10.
- **In:** a date, client id, campaign id, holiday flag. **Out:** the first usable date, or NULL.
- **Reads:** `holiday_mast`, `holiday_details`, `obd_campaign_mast`.
- **Writes:** nothing.

1. If the holiday flag is 0, return the date unchanged.
2. Otherwise check whether the date is one of the client’s holidays (and not after the campaign’s end).
3. If it is not a holiday, return it.
4. If it is a holiday and also both today and the campaign’s last day, return NULL (no day left).
5. Otherwise try the next day. Give up after 15 tries.

### 13. obd\_get\_timezone

- **Called by:** procedure 7 when the client’s `gmt_time_zone_flag` is 1.
- **In:** client id, list id, a date, home time zone in minutes. **Out:** a date.
- **Reads:** `obd_dl_mast`, `obd_dl_details`.
- **Writes:** nothing.

1. Read the list’s lowest and highest time zone.
2. Turn the home time zone from minutes into hours and work out a difference.
3. Return the input date unchanged. The difference is never applied, so this procedure has no effect.

### 14. get\_next\_tf

- **Called by:** procedure 15, to place a retry or a “no free line” call.
- **In:** client id, campaign id, the earliest wanted time. **Out:** start, end, valid flag (1 found, 0 none).
- **Reads:** `IVR_CONFIG_MAIN`, `OBD_CAMPAIGN_MAST`, `OBD_CLIENT_MAST`, `HOLIDAY_MAST`, `HOLIDAY_DETAILS`, `TIME_ZONE_MAST`, `TIME_ZONE_DETAILS`.
- **Writes:** nothing.
- **Calls:** procedure 11.

1. Read the barring hours, the campaign (end date) and the client’s flags.
2. Look ahead at most 7 days, and never past the campaign’s end.
3. If the client observes holidays, move the wanted time forward one day at a time until it is not a holiday.
4. **With time slots:** if the wanted time falls in a slot today, use it (start now, end at the slot’s end). Otherwise use the next slot later today. Otherwise use the first slot of the next non-holiday day. If none fits before the end, return valid = 0.
5. **Without time slots:** if there is no barring, the window is the wanted time to the campaign’s end. Otherwise ask procedure 11 to cut out the barring hours. Valid = 1 if a window came back.

## OBD: handling call results

### 15. obd\_resp\_status\_update\_proc

- **Called by:** the dialer, once after each call attempt.
- **In:** schedule id, result status (2 completed, 3 failed), network error id, call duration, ring time, keys pressed, home time zone, quota used. **Out:** `o_result` (1 handled, 252 no free line, 0 error).
- **Reads:** `OBD_SCHEDULE`, `OBD_CAMPAIGN_MAST`, `OBD_CLIENT_MAST`, `OBD_RETRY_POLICY`, `IVR_CONFIG_MAIN`, `OBD_QL_TYPE3_MAST`, `OBD_QL_TYPE3_DETAILS`.
- **Writes:** `OBD_SCHEDULE`, `OBD_SCHEDULE_ATTEMPT`, `OBD_CAMPAIGN_MAST` (counters and quota), `OBD_CLIENT_MAST` (`available_quota`).
- **Calls:** procedures 14, 16, 17.

1. Load the schedule row together with its campaign, client and retry policy.
2. **No free line (error 34, 41 or 44).** This does not count as an attempt.
   1. Lower `calls_in_progress` by 1 (and `first_attempt_count` if this was the first try).
   2. Ask procedure 14 for a window starting `SYS_OBD_CHANNEL_NOT_AVAIL_SCH_TIME` minutes from now.
   3. If found, put the row back to waiting (or paused/stopped, following the campaign) with the new times. If not, mark it Expired.
   4. Call procedure 17, return 252 and finish.
3. Add 1 to the attempt count. Read whether the client allows retries and which policy the campaign uses.
4. If the call failed, turn the error into a reason and a retry column: busy (17) gives 244 and SUBS\_BUSY\_AT; no answer (18, 19) gives 243 and NO\_ANSWER\_AT; not reachable (20) gives 241 and NOT\_REACH\_AT; switched off (21, 27) gives 242 and SWITCH\_OFF\_AT. Anything else gives 251 and no retry.
5. **Call completed:**
   1. Campaign: `success_count` +1, `used_quota` + quota used, `calls_in_progress` -1.
   2. Client: `available_quota` - quota used.
   3. Schedule row: Completed, with duration, ring time, keys pressed, attempts +1.
   4. Add a row to `OBD_SCHEDULE_ATTEMPT`.
   5. For a key-press menu campaign, look up which keyword the pressed key means. The result is not used.
6. **Call failed, no retry allowed** (client retries off, policy -1, or “other” error): campaign `failure_count` +1, quota charged, row Stopped, attempt row added.
7. **Call failed, retries left** (attempts so far below the policy’s attempts + 1):
   1. Ask procedure 16 how many minutes to wait for this failure type and attempt number.
   2. Ask procedure 14 for a window starting after that wait.
   3. Add an attempt row.
   4. If a window was found, charge quota, lower `calls_in_progress`, and put the row back to waiting with the new times.
   5. If not, mark the row Stopped and count a failure.
8. **Call failed on the last attempt:** add an attempt row, mark the row Stopped, count a failure and charge quota.
9. Call procedure 17 to see if the campaign is finished. Return 1.

### 16. col\_sel\_proc

- **Called by:** procedure 15.
- **In:** column group name (e.g. `NO_ANSWER_AT`), attempt number, policy id. **In/Out:** minutes to wait.
- **Reads:** `OBD_RETRY_POLICY`.
- **Writes:** nothing.

1. If the attempt number is above 5, use 5.
2. Read the matching column, for example `NO_ANSWER_AT2` for the second no-answer retry, from that policy.
3. Return the value as the wait in minutes. It also prints debug lines such as “NO\_ANSWER\_AT 2”.

### 17. reschedule\_camp

- **Called by:** procedure 15 after every result. With `dispatcher_exit = 1`, by the dialer when it stops working on a campaign.
- **In:** campaign id, client id, dispatcher exit flag.
- **Reads:** `OBD_CAMPAIGN_MAST`, `OBD_SCHEDULE`.
- **Writes:** `OBD_CAMPAIGN_MAST` (status, launch time), `OBD_DL_MAST` (`dl_status`), `OBD_CLIENT_MAST` (`in_progress`).

1. Read the campaign’s counters and status.
2. If called on dispatcher exit, carry on only when no calls are in progress and the campaign is Active (2).
3. **All numbers done** (success + failure = list size): mark the campaign Completed (5), free the list (0), and lower the client’s `in_progress` by 1.
4. **Not done yet:**
   1. If no calls are in progress and the campaign is not Active, free the list, lower `in_progress`, and find the earliest waiting retry.
   2. If every number has had its first try (or the dialer has stopped on an Active campaign) and no calls are in progress, do the same, then mark the campaign Retry rescheduled (11) with `launch_time` = the earliest waiting retry.
5. Any error is silently ignored.

## OBD: quota and account expiry

### 18. obd\_alert\_on\_accnt\_expiry

- **Called by:** the application, probably on a regular check.
- **In:** client id. **In/Out:** expired flag (1 = account just expired).
- **Reads:** `OBD_CLIENT_MAST`, `OBD_CAMPAIGN_MAST`.
- **Writes:** `OBD_CLIENT_MAST`, `OBD_CAMPAIGN_MAST`, `OBD_SCHEDULE`.

1. Check whether the client’s `expiry_date` has passed and the client is not already Inactive.
2. If not, set the flag to 0 and finish.
3. If so, set the client to Inactive (1).
4. Set every running or waiting campaign of that client to Expired (6).
5. Go through all the client’s campaigns and set every schedule row to Expired (5).
6. Commit and set the flag to 1.

### 19. obd\_client\_add\_quota

- **Called by:** the GUI when an operator tops up a client.
- **In:** client id, quota to add, new alert flag string.
- **Reads:** `obd_schedule`, `obd_campaign_mast`.
- **Writes:** `obd_client_mast` (`alert_flag`, `add_to_current_quota`), `obd_campaign_mast` (`camp_quota`).

1. Call procedure 21 (it does nothing).
2. Save the new alert flag on the client and set `add_to_current_quota` back to 0.
3. For each of the client’s campaigns that has schedule rows, add the quota to its `camp_quota`.

It does not change the client’s own `available_quota`. The caller must do that.

### 20. obd\_client\_quota\_reset

- **Called by:** the application, repeatedly (for example every hour).
- **In:** client id, reset interval (1 daily, 4 weekly, 5 monthly), current alert flag. **Out:** 1 if quota was refilled.
- **Reads:** `obd_client_mast`, `obd_schedule`, `obd_campaign_mast`.
- **Writes:** `obd_client_mast` (`available_quota`, `alert_flag`), `obd_campaign_mast` (`camp_quota`).

1. Call procedure 21 (it does nothing) and read the client’s `allocated_quota`.
2. **Daily:** during hour 0, if character 8 of the flag is 0, refill `available_quota` to `allocated_quota` and set character 8 to 1. At any other hour, set character 8 back to 0. This makes sure the refill happens only once per night.
3. **Weekly:** the same on Sundays, using character 9.
4. **Monthly:** the same on the 1st of the month, using character 10.
5. If a refill happened, add `allocated_quota` to `camp_quota` of every campaign that has schedule rows. The list is not limited to this client and repeats a campaign once per row (see the first tab, point 6).
6. Prints many debug lines (“R3” … “R19”).

### 21. obd\_quota\_reset\_interval

- **Called by:** procedures 19 and 20.
- **Reads / Writes:** nothing.

1. Sets three local variables: daily = 1, weekly = 2, monthly = 3.
2. Returns. The values are lost, so it has no effect.

## OBD: event logging, reports, event, trigger

### 22. obd\_generate\_evr

- **Called by:** the OBD application whenever it wants to log an event.
- **In:** the 15 EVR values (event, cause, reason, ref id, short code, request mode, call reference, called number, calling number, content, duration, charge, time, schedule id, campaign id).
- **Reads:** `information_schema.tables`.
- **Writes:** today’s `ivr_evr_details_DDMM` (creates it if missing).

1. Build today’s table name, e.g. `ivr_evr_details_2112`.
2. If it does not exist in the current database, create it.
3. Build an INSERT from the 15 values and run it.
4. On error, print the message and stop.

### 23. mis\_obd\_cumulative\_main\_proc

- **Called by:** procedure 25.
- **Reads:** `obd.procedure_exc_time`, `information_schema.tables`.
- **Writes:** `obd.procedure_exc_time` (through procedure 24 also `obd.obd_complete_mis_cumulative`).

1. Set `start_time` = now minus 1 minute.
2. Read `from_date` for `MIS_OBD_COMPLETE_CUMULATIVE_PROC`. If there is none, stop.
3. For each day from `from_date` to `start_time`, check whether `ivr_evr_details_DDMM` exists in schema `obd`.
4. If it exists, call procedure 24 for it. If it does not, print “SKIPPING” and go on.
5. If procedure 24 reports an error, stop the loop.
6. If there was no error, save `start_time` as the new `from_date`.

### 24. mis\_obd\_comp\_cumulative\_proc

- **Called by:** procedure 23, once per day.
- **In:** table name, from time, to time. **Out:** `exception_key` (0 fine, 1 error).
- **Reads:** the day’s EVR table (in the current database), `obd.obd_campaign_mast`.
- **Writes:** `obd.obd_complete_mis_cumulative`, temporary table `mis_temp_table`.

1. Count matching rows in the time range. Rows match if they are OBD events (event 51, 53 or 54 with cause 51 or 52) or carry an OBD reason (206, 212, 221–223, 241–245, 247–249, 251).
2. Make a temporary table and fill it with one row per hour + campaign + event + cause + reason, with the row count and total duration. Look up each campaign’s client.
3. Insert those rows into `obd_complete_mis_cumulative`. If the same hour and codes are already there, add to the existing totals.
4. Drop the temporary table. On any error set `exception_key = 1`.

### 25. call\_mis\_obd\_cumulative\_main\_proc

- **Called by:** event MIS\_CUMULATIVE\_EVENT.

1. Call procedure 23.
2. Commit. If anything failed, roll back and print a notice.

### 26. Event MIS\_CUMULATIVE\_EVENT

Runs procedure 25 every 30 minutes from the moment it is installed, and stays after each run. Only ObdGuiCreateDb.sql installs it.

### 27. Trigger tgr\_obd\_retry\_policy

- **Fires:** just before a row is deleted from `obd_retry_policy`.
- **Writes:** `obd_campaign_mast`.

1. Find every campaign whose `retry_policy_id` is the one being deleted.
2. Set it to 0, the seeded “Default” policy.

### 28. get\_next\_priority

- **Called by:** nothing in these scripts.
- **Reads and writes:** `priority_levels`, `obd_schedule_test`, neither of which is created anywhere.

1. Read how many turns priority levels 0–3 have had in a row.
2. Start with level 3. If it has had 2 turns already, also allow level 2, and so on down to level 0.
3. Pick the waiting row with the best priority and earliest end time.
4. Update the turn counters, mark that row In progress, and stop.
5. If nothing was found, widen to the next level and try again.

This is a fair-share picker for the dialer that looks like test code. As installed it would fail because its tables do not exist.
