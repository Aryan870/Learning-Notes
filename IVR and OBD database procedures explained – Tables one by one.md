# Tables one by one

Every table the scripts create, grouped by job. Each row gives what the table holds, the columns that matter, and which procedures touch it. Tables no procedure touches are used directly by the GUI or the call engine.

## IVR: applications, subscribers, channels and notifications

Created by IvrCreateTables.sql in the `ivr` database. None of these is used by a stored procedure. The IVR engine and GUI read and write them directly.

| Table | What it holds | Key columns |
| --- | --- | --- |
| IVR\_APP\_PROVIDER | Companies that supply IVR applications (content providers). | `PROVIDER_ID`, `REVENUE_SHARE` (percent), `STATUS` (1 active, 2 deactivated, 3 deleted), `PARENT_PROVIDER_ID` |
| IVR\_APPLICATION | One row per voice application (service) deployed on the platform. | `APPL_ID`, `APPL_NAME` (unique), `APPL_TYPE` (1 inbound, 2 outbound), `APPL_FILE` (the VXML file), `PROVIDER_ID`, `CHARGE_ID`, `STATUS` (0 uploaded, 1 blocked, 2 tested, 3 available, 4 deleted), `TEST_CALL_CLI` |
| IVR\_SHORT\_CODE\_MAST | The numbers people dial (short codes) and which application answers each one. | `SHORT_CODE`, `APPL_ID`, `DISPLAY`, `STATUS` (0 available, 1 blocked, 2 deleted) |
| IVR\_CHARGING\_SLAB | Price plans for calls. | `CHARGE_ID`, `SLAB_NAME`, `AMOUNT_PER_MINUTE`, `SERVICE_KEY` and network addresses (MSC, SMSC, VLR) used for charging |
| IVR\_LANG\_MAST | Languages the IVR can play prompts in. | `LANG_ID`, `LANG`, `LANG_DIR` (folder of prompt files, e.g. EN), `LANG_SORT_ORDER` (1 = default), `STATUS` |
| IVR\_SUBSCRIBER | People registered on the platform. | `SUBS_NO` (phone number), `SUBS_TYPE` (0 prepaid, 1 postpaid), `PREF_LANG_ID`, `SERVICES` (bit flags), `STATUS` (0 active, 1 inactive, 2 blocked) |
| IVR\_CHANNEL\_CONFIG | Every phone line (channel) of the IVR. Seeded with 1,000 rows. | `CHANNEL_NO`, `CHANNEL_TYPE` (1 in, 2 out, 3 both), `APPL_ID` (application reserved on it), `STATUS` (0 available, 1 blocked, 2 busy) |
| IVR\_CHANNEL\_COMMANDS | Commands the GUI sends to a channel, picked up by the engine. | `COMMAND_ID`, `CHANNEL_ID`, `COMMAND` (1 available, 2 block, 3 unblock, 4 release), `STATUS`, `PATCH_CHANNEL_ID` |
| IVR\_SCHEDULE | Outgoing calls the IVR must make for a subscriber, such as a dedication or reminder. This is the older, simpler version of OBD scheduling. | `SCHEDULE_ID`, `SCHEDULE_TYPE` (0 dedication, 1 reminder, 2 other), `RECIPIENT_NO`, `SENDER_NO`, `APPL_NAME`, `SCHEDULE_TIME`, `END_TIME`, `DEL_ATTEMPTS`, `STATUS` (0 scheduled, 1 in process, 2 delivered, 3 temporary failure, 4 failed), `APP_PARAM1`–`5` |
| IVR\_NOTIFY\_EVENTS | The list of notification types and their message text. | `NOTI_EVENT`, `TEXT`, `SEVERITY` (0 info, 1 warning, 2 critical) |
| IVR\_NOTIFICATION | Notifications waiting to be sent, or already sent, by GUI, SMS or e-mail. | `NOTI_ID`, `NOTI_EVENT` (e.g. 1 application added, 5 blocked), `USER_ID`, `TEXT`, `DEL_AGENT` (how to deliver), `DEL_TIME`, `STATUS` (0 submitted, 1 delivered, 2 failed) |

## IVR: configuration, EVR codes and daily call tables

| Table | What it holds | Key columns | Procedures |
| --- | --- | --- | --- |
| IVR\_CONFIG\_MAIN | System settings as key/value pairs that the GUI can edit. | `CONFIG_KEY`, `VALUE` (the live value), `DEF_VAL`, `MIN_VAL`/`MAX_VAL`, `GUI_TXT`/`HELP_TXT` (label and help on screen), `GROUP_VAL` | none on the IVR side (OBD procedures read their own copy) |
| IVR\_CONFIG\_DETAILS | The choices for settings that are drop-downs. | `CONFIG_KEY`, `VALUE`, `DISPLAY_NAME` | none |
| IVR\_EVR\_EVENT\_MAST | Names of event codes (what happened: call start, play, call end…). 23 rows seeded. | `EVR_EVENT`, `DESCRIPTION`, `DISPLAY` | none (used by reports) |
| IVR\_EVR\_CAUSE\_MAST | Names of cause codes (for example success or failure). 14 rows seeded. | `EVR_CAUSE`, `DESCRIPTION`, `DISPLAY` | none |
| IVR\_EVR\_REASON\_MAST | Names of reason codes (the detail, e.g. busy or blacklisted). 85 rows seeded. | `EVR_REASON`, `DESCRIPTION`, `DISPLAY` | none |
| IVR\_EVR\_DETAILS\_DDMM | A template only. The real tables are `IVR_EVR_DETAILS_0112`, `IVR_EVR_DETAILS_0212` and so on, one per day. Each row is one call event. | `EVR_EVENT`/`EVR_CAUSE`/`EVR_REASON`, `SHORT_CODE`, `CALL_REF_NUM` (ties all events of one call together), `CLG_NUM` (caller), `CLD_NUM` (number dialled), `CONTENT`, `DURATION` (seconds), `CHARGE`, `GEN_TIME`, `SCHEDULE_ID`/`CAMP_ID` (for outbound calls) | Created by CREATE\_IVR\_EVR\_DETAILS\_PROC, dropped by DELETE\_IVR\_EVR\_DETAILS\_PROC, read by gui\_mis\_snapshot\_cumulative\_proc |
| IVR\_CDR\_DETAILS\_DDMM | Template for daily charging records (who was charged how much for what). No procedure creates the daily copies. | `SUBS_NO`, `CALL_REF_NUM`, `SERVICE_TYPE` (0 per-minute charge, 1 content, 3 package…), `CONTENT`, `DURATION`, `UNITS`, `CHARGE`, `GEN_TIME` | none |

The template tables have foreign keys to the three code tables, but the daily tables made by the procedure do not, so any code can be written into them.

## IVR: GUI users, permissions and logs

Created by IvrUserMgmtCreateDb.sql. These control who can log in to the web GUI and what they may change.

| Table | What it holds | Key columns | Procedures |
| --- | --- | --- | --- |
| GUI\_USER\_TYPE\_MASTER | Roles, such as administrator. | `USER_TYPE_ID`, `USER_TYPE_NAME` | none |
| GUI\_MODULE\_MAST | Top-level GUI menus. | `MODULE_ID`, `MODULE_NAME`, `FLAG` | none |
| GUI\_SUBMODULE\_MAST | Screens inside each menu. | `SUBMODULE_ID`, `MODULE_ID`, `SUBMODULE_NAME`, `PERMISSION_DISPLAY` | none |
| GUI\_USER\_PERMISSIONS\_DET | Which role may open which screen, and whether it may edit there. | `USER_TYPE_ID`, `SUBMODULE_ID`, `WRITE_PERMISSION` (1 = can edit) | none |
| GUI\_USER\_DETAILS | GUI login accounts. One default user is seeded. | `USER_ID`, `USER_TYPE_ID`, `USER_NAME`, `USER_PASS`, `MAIL_ID`, `CONTACT_NUMBER` | none |
| USER\_LOGGED\_INFORMATION | When each user logged in and from where. | `USER_ID`, `BROWSER`, `CLIENT_ADDRESS`, `LOGGED_DATE` | none |
| IVR\_GUI\_LOGS | Audit trail of changes made in the GUI. | `GEN_TIME`, `UNAME`, `MODULE`/`SUBMODULE`, `OPERATION`, `PREVIOUS_VALUE`, `NEW_VALUE`, `IPADDRESS` | none |
| GUI\_PROCEDURE\_EXC\_TIME | Bookmark for the report rollup: the time up to which EVRs have already been summed. Seeded with one row, `IVR_SNAPSHOT_CUMULATIVE_PROC` = install time. | `PROC_NAME`, `FROM_DATE` | Read and updated by ivr\_mis\_cumulative\_main\_proc |

## IVR: application builder and report summaries

Created by IvrApplBuilderCreateTable.sql. The first group describes the VXML language so the GUI’s drag-and-drop builder knows which blocks can go inside which. The second group holds report totals.

| Table | What it holds | Key columns | Procedures |
| --- | --- | --- | --- |
| APP\_BUILDER\_MAST | Applications made in the GUI builder. | `APP_ID`, `APP_NAME`, `TYPE` (1 incoming, 2 outgoing), `USER_ID` | none |
| IVR\_VXML\_ELEMENT\_MASTER | Every VXML tag the builder offers (47 seeded, e.g. form, prompt). | `ELEMENT_ID`, `DISPLAY`, `PARENT`/`CHILD` (can it contain or be contained) | none |
| IVR\_VXML\_ELEMENT\_PARENT | Which tags may sit inside which (291 rows). | `ELEMENT_ID`, `PARENT_ID` | none |
| IVR\_VXML\_ELEMENT\_CHILD | Which tags each tag may contain (298 rows). | `ELEMENT_ID`, `CHILD_ID` | none |
| IVR\_VXML\_ATTRIBUTE\_MASTER | Every tag attribute (69 seeded). | `ATTRIBUTE_ID`, `DATATYPE_ID`, `DISPLAY` | none |
| IVR\_VXML\_ELEMENT\_DETAILS | Which attributes each tag has (196 rows). | `ELEMENT_ID`, `ATTRIBUTE_ID`, `STATUS` | none |
| IVR\_VXML\_ATTR\_DATATYPE\_MASTER | Value types for attributes (text, number, yes/no…). | `DATATYPE_ID`, `DISPLAY` | none |
| IVR\_VXML\_ATTR\_DATATYPE\_VALUES | Allowed values for list-type attributes. | `DATATYPE_ID`, `VALUE` | none |
| IVR\_VXML\_SUPPORTED\_PARENT\_ELEMENT | The blocks shown in the builder’s palette, with icons. | `PARENT_ELEMENT_ID`, `ELEMENT_ID`, `IMAGE_NAME`, `DISPLAY_ORDER` | none |
| LIBRARY\_ROUTINES | Reusable functions an application can call. | `ROUTINE_ID`, `PROVIDER_ID` (0 = system), `NAME`, `IN_PARAMS`, `OUT_PARAMS`, `ACTIVE` | none |
| SPEAK\_FORMAT\_DISPLAY | Ways to read out a value (as digits, date, currency…). | `SPEAK_ID`, `TYPE`, `FORMAT` | none |
| PROPERTY | VXML property settings with their limits. | `NAME`, `TYPE`, `VALUE`, `MIN`/`MAX`, `VALIDATION_EXPR` | none |
| IVR\_SNAPSHOT\_CUMULATIVE | Daily totals of call events: how many, and total duration, per event/cause/reason. Feeds the GUI dashboard. | `GEN_TIME` (date), `EVR_EVENT`, `EVR_CAUSE`, `EVR_REASON`, `COUNT`, `EVR_DURATION` | Written by gui\_mis\_snapshot\_cumulative\_proc |
| IVR\_MIS\_CONTENT\_CUMULATIVE | Hourly counts of content uploaded, deleted, blocked, per provider. | `GEN_DATE`, `GEN_HOUR`, `PROVIDER_ID`, `NO_CONTENT_*` | none (filled by the application) |
| IVR\_KEY\_SUBS\_MIS\_CUMULATIVE | Subscription totals per package and request channel. | `GEN_TIME`, `EVR_EVENT`, `EVR_CAUSE`, `REQUEST_MODE`, `PKG_ID`, `CNT`, `AMT` | none |
| IVR\_CONTENT\_MIS\_CUMULATIVE | Plays and revenue per content item. | `GEN_TIME`, `CONTENT_ID`, `CHARGE_UNIT`, `CNT`, `CNT_DUR`, `AMT` | none |
| IVR\_APPL\_MIS\_CUMULATIVE | Usage and revenue per application. | `GEN_TIME`, `APP_ID`, `CHARGE_UNIT`, `CNT`, `AMT` | none |

`IVR_SNAPSHOT_CUMULATIVE.COUNT` is a `smallint`, so a single day’s count for one code combination cannot go above 32,767.

## OBD: shared configuration, code lists and GUI menus

Created by ObdCreateTables.sql in the `obd` database (and OBD\_BMPCreateTables.sql in `BMP_db`). These are lower-case copies of IVR tables with the same columns, so the OBD database works on its own.

| Table | What it holds | Procedures |
| --- | --- | --- |
| ivr\_config\_main | OBD settings, 19 seeded. The ones procedures use: `SYS_OBD_BARRING_START_HOUR` (value 3) and `SYS_OBD_BARRING_END_HOUR` (value 9), the hours when no calls go out; `SYS_OBD_CHANNEL_NOT_AVAIL_SCH_TIME` (1 minute), the wait before retrying when no line was free; `SYS_OBD_NUM_OF_PARALLER_CAMPS_FOR_EACH_CLIENT` (1), how many campaigns a client may run at once. | Read by obd\_val\_and\_sch\_camp\_proc, obd\_get\_allowed\_timeframe\_proc, get\_next\_tf, obd\_resp\_status\_update\_proc |
| ivr\_config\_details | Drop-down choices for settings. | none |
| ivr\_evr\_event\_mast | Names of event codes. OBD uses 51 (scheduling) and 53/54 (call results). | none |
| ivr\_evr\_cause\_mast | Names of cause codes (51 and 52 seeded). | none |
| ivr\_evr\_reason\_mast | Names of 34 reason codes, such as 241 not reachable, 243 no answer, 206 system blacklist. | none |
| ivr\_lang\_mast | Languages for prompts (4 seeded). | none |
| speak\_format\_display | Ways to read out a value (24 seeded). | none |
| gui\_module\_mast, gui\_submodule\_mast, gui\_user\_permissions\_det | The OBD menus and screens in the GUI, and which role may use them. ObdGuiInsertDefault.sql adds the report screens. | none |

## OBD: clients, lists and campaigns

These are the core business tables. One client has many campaigns. Each campaign uses one dial list and one retry policy.

### obd\_client\_mast

One row per customer account that runs campaigns. One client is seeded.

- **Identity:** `client_id`, `client_name`, `email_id`, `phone_num`, `password`.
- **Account life:** `creation_date`, `activation_date`, `expiry_date`, `client_status` (0 active, 1 inactive, 2 deleted, 3 suspended), `inactive_reason`, `renewal_flag`.
- **Quota:** `allocated_quota` (the full allowance), `available_quota` (what is left), `add_to_current_quota`, `quota_reset_interval` (1 daily, 4 weekly, 5 monthly in the reset procedure), `quota_type`, `call_limit`, `threshold_percentage` (default 75, likely the alert level).
- **Behaviour switches (0/1):** `time_zone_flag` (use the client’s own calling slots), `gmt_time_zone_flag`, `holiday_flag` (skip holidays), `retry_policy_flag` (allow retries).
- **Running state:** `in_progress` (campaigns running now), `priority`.
- **Alerts:** `alert_events` (100 on/off characters, one per alert type), `alert_mode`, `alert_flag` (20 characters; 8, 9 and 10 mark that today’s daily, weekly or monthly quota reset is done).

Read by: val\_and\_sch, get\_allowed\_timeframe, get\_next\_tf, resp\_status\_update, alert\_on\_accnt\_expiry, client\_quota\_reset. Written by: val\_and\_sch and reschedule\_camp (`in_progress`), resp\_status\_update (`available_quota`), quota procedures, alert\_on\_accnt\_expiry (`client_status`).

### obd\_campaign\_mast

One row per campaign.

- **Identity:** `camp_id`, `client_id`, `camp_name`, `camp_description`, `caller_id` (the number shown to the person called).
- **What it plays:** `camp_type` (which quick-launch app type; 4 = type 3 menu), `camp_appl_id` (the app’s id), `rec_flag`/`rec_file_format` (record calls).
- **Timing:** `start_time`, `end_time` (last moment calls may go out), `launch_time` (when dialing actually starts), `control_time`.
- **Status:** `camp_status` (see the codes table in the first tab; starts at -1), `disp_active` (is the dialer working on it).
- **List and retries:** `list_id`, `retry_policy_id` (default -1 = no retry).
- **Quota:** `camp_quota`, `used_quota`, `call_limit`.
- **Counters:** `list_rec_count` (numbers to call), `dialled_count`, `first_attempt_count`, `success_count`, `failure_count`, `calls_in_progress`. The campaign is complete when success + failure = list\_rec\_count.
- **Alerts:** `alert_events`, `alert_flag`.

Read and written by almost every OBD procedure.

### The other tables

| Table | What it holds | Key columns | Procedures |
| --- | --- | --- | --- |
| obd\_cli\_details | Caller ids (numbers to show) each client may use. | `client_id`, `caller_id`, `is_default` | none |
| obd\_bl\_mast | Blacklist: numbers or prefixes that must never be called. `client_id = 0` is the system-wide list. A row blocks every number that starts with `dest_num`. | `client_id`, `dest_num`, `bl_wl_flag`, `bl_reason`, `bl_date` | Read by val\_and\_sch, tts\_plc\_hldr\_sub, obd\_blacklist\_evr |
| obd\_dl\_mast | Dial lists (uploaded contact files). | `dl_id`, `client_id`, `dl_name`, `dl_type` (4 = text-to-speech list), `no_of_param`, `min_time_zone`/`max_time_zone`, `dl_status` (0 free, 2 in use by a campaign) | Read by val\_and\_sch, tts\_plc\_hldr\_sub, obd\_get\_timezone; `dl_status` written by val\_and\_sch, reschedule\_camp |
| obd\_dl\_details | The numbers in each list, with up to 5 values per number for personalised messages (name, amount due…). | `dl_id`, `dest_number`, `dl_param1`–`dl_param5` | Read by val\_and\_sch, tts\_plc\_hldr\_sub, obd\_blacklist\_evr |
| obd\_retry\_policy | How many times to retry a failed call and how long to wait. There is a wait for each failure type and each attempt 1–5, in minutes. Seeded: 0 “Default” (1 retry, 1 minute), -1 “No Retry”. | `retry_policy_id`, `client_id`, `num_of_attempts`, `no_answer_at1`–`5`, `not_reach_at1`–`5`, `subs_busy_at1`–`5`, `switch_off_at1`–`5` | Read by col\_sel\_proc, resp\_status\_update; trigger tgr\_obd\_retry\_policy fires on delete |

## OBD: call schedule, attempts, holidays and time slots

### obd\_schedule

The dialer’s work queue: one row per number to call in a campaign. The dialer takes rows with `schedule_status = 0` whose `start_time` has come.

- `schedule_id`, `camp_id`, `schedule_mode`
- `dial_number` (who to call), `caller_id` (number shown)
- `start_time`, `end_time` (the window this call may be placed in), `dispatch_time` (when the dialer sent it)
- `param_1`–`param_5` (the list values, for personalised prompts)
- `schedule_status` (0 waiting, 1 in progress, 2 completed, 3 stopped/failed, 4 paused, 5 expired), `call_attempts`, `error_id`
- `call_duration`, `setup_duration` (ring time), `dtmf_rcvd` (keys pressed), `device_status`

Written by: val\_and\_sch and tts\_plc\_hldr\_sub (insert rows), resp\_status\_update (status, times, results), alert\_on\_accnt\_expiry (expire). Read by: reschedule\_camp, resp\_status\_update.

### The other tables

| Table | What it holds | Key columns | Procedures |
| --- | --- | --- | --- |
| obd\_schedule\_attempt | One row per call attempt, so you can see the history of retries for a number. | `schedule_id`, `start_time`, `end_time`, `dispatch_time`, `call_attempts`, `schedule_status`, `error_id`, `call_duration`, `dtmf_rcvd` | Written by resp\_status\_update |
| obd\_schedule\_history | Same columns as obd\_schedule, for finished rows moved out of the live queue. | as obd\_schedule | none (moved by the application) |
| obd\_holiday\_mast | Holiday dates. | `holiday_id`, `holiday_date`, `description` | Meant for the holiday checks, but the procedures look for `holiday_mast` (no `obd_` prefix) |
| obd\_holiday\_details | Which client observes which holiday. | `holiday_id`, `client_id` | as above, procedures look for `holiday_details` |
| obd\_time\_zone\_mast | Named calling slots, for example 10:00–13:00. Only the hours are used. | `tzno`, `tzname`, `starttime`, `endtime` | Procedures look for `time_zone_mast` |
| obd\_time\_zone\_details | Which client uses which slots. | `tzno`, `client_id` | Procedures look for `time_zone_details` |
| obd\_gmt\_timezone | List of world time zones with their offset. | `tz_id`, `tz_name`, `time_zone`, `tz_country` | none |

## OBD: quick-launch apps, voices, alerts and reports

A quick-launch (QL) app is a ready-made call flow that a campaign plays, so a client does not have to write VXML.

| Table | What it holds | Key columns | Procedures |
| --- | --- | --- | --- |
| obd\_ql\_type1 | Type 1: play one audio file, optionally accept a key press. | `ql_app_id`, `client_id`, `audio_file`, `dtmf_enabled`, `vxml_app_dir`, `status` | none |
| obd\_ql\_type2\_mast / obd\_ql\_type2\_details | Type 2: a series of prompts, some reading out list values (e.g. “your bill is …”). | mast: `ql_app_id`, `language_id`, `num_of_prompts`, `param_count`; details: `sequence_num`, `prompt_type`, `prompt_name`, `param_format` | none |
| obd\_ql\_type3\_mast / obd\_ql\_type3\_details | Type 3: a key-press menu (press 1 for…). Each key can send an SMS keyword to a short code. | mast: `welcome_prompt`, `reprompt_attempts`, `invalid_prompt`, `noinput_prompt`; details: `dtmf` (key), `prompt`, `short_code`, `keyword`, `confirmation_prompt` | Read by resp\_status\_update to look up the key pressed |
| obd\_ql\_type4 | Type 4: a text message read out by text-to-speech. | `ql_app_id`, `message`, `dtmf_enabled`, `retry_attempt` | none |
| obd\_tts\_voice\_model, voice\_type\_mast, obd\_model\_voice\_map | Text-to-speech engines, voices, and which voice each engine offers. | `model_id`, `model_name`; `voice_type_id`, `voice_type_name`; the pair | none |
| obd\_alert\_master | Alert types a client can switch on (18 seeded, e.g. quota low, campaign finished). | `event_no`, `event_name`, `description`, `status` | none |
| obd\_alert\_email\_details / obd\_alert\_sms\_details | The e-mail and SMS text for each alert. | `event_no`, `email_subject`/`email_body`, `sms_oa` (sender), `sms_msg` | none |
| obd\_complete\_mis\_cumulative | Hourly report totals per client, campaign and event/cause/reason. Created by CreateObdObjects.sql or ObdGuiCreateDb.sql. | `client_id`, `camp_id`, `gen_time` (hour), `evr_event`, `evr_cause`, `evr_reason`, `tot_cnt`, `tot_duration` | Written by mis\_obd\_comp\_cumulative\_proc |
| procedure\_exc\_time | Bookmark for the OBD report rollup, seeded with `MIS_OBD_COMPLETE_CUMULATIVE_PROC` = install time. | `proc_name`, `from_date` | Read and updated by mis\_obd\_cumulative\_main\_proc |
| ivr\_evr\_details\_DDMM | Daily event tables on the OBD side. They are not in the table scripts; procedures create them on first use. They have the same columns as the IVR ones, but `gen_time` is a DATE (no time of day). | as the IVR version | Created and written by obd\_generate\_evr, obd\_blacklist\_evr; read by mis\_obd\_comp\_cumulative\_proc |

### What is different in BMP\_db

OBD\_BMPCreateTables.sql builds almost the same tables, with these differences:

- **Commented out, so not created:** the alert tables (named `alert_master`, `alert_email_details`, `alert_sms_details` here), `holiday_mast`, `holiday_details`, `time_zone_mast`, `time_zone_details`, and two address-book tables (`addressbook_mast`, `group_mast`).
- **Not present at all:** `obd_ql_type4` and the three TTS voice tables.
- **Extra columns:** `obd_client_mast.file_max_parallel_limit` and `check_time_zone`.
- **Extra table:** `obd_complete_mis_cumulative` is created here too.

CreateObd\_BMPdb.sql still runs ObdInsertDefault.sql, which inserts into `obd_alert_master`, `obd_alert_sms_details` and the voice tables. Those inserts will fail in `BMP_db`.
