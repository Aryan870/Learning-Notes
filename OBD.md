# OBD (OutBound Dialer) – Full Flow Guide

A beginner's guide to how OBD works on our IVR platform.
Source: the code in `obd/` and `etc/scripts/` of the `vri-imp` repo.

---

## 1. What is OBD and why does it exist?

- **IVR = inbound.** A customer calls us, the IVR answers and plays a menu.
- **OBD = outbound.** *We* call the customers automatically.

Example: a company wants to call 10,000 customers and say
*"Your bill is due tomorrow. Press 1 to pay."*
Nobody can dial that by hand. OBD takes the number list and calls everyone,
at a controlled speed, at allowed times, and saves the result of every call.

**Important:** OBD does **not** make the phone call itself.
OBD is the **planner** (who, what, when, how fast).
The **IVR** is the **caller** (it actually dials through Aculab).

```
  OBD  ──"please call 98xxxxxxxx with this message"──>  IVR  ──>  Aculab  ──>  customer's phone
  OBD  <──"result: answered / busy / no answer"──────   IVR
```

---

## 2. The three layers on the server

OBD sits on top of the IVR, and the IVR sits on top of Aculab.

```
  +----------------------------------------------+
  | 3. OBD     (planner)   ObdStart / ObdStop    |
  +----------------------------------------------+
  | 2. IVR     (caller)    IvrStart / IvrStop    |
  +----------------------------------------------+
  | 1. Aculab  (phone lines)  acuresmgr,         |
  |                           ProsodySServ       |
  +----------------------------------------------+
```

- **Start order:** Aculab → IVR → OBD
- **Stop order:** OBD → IVR (leave Aculab running)

---

## 3. Basic words (concept map)

| Word | Meaning |
|---|---|
| **Client** | The company that owns campaigns. Has a status, an expiry date and a **call quota**. |
| **Campaign** | One calling job, e.g. "bill reminder". |
| **Campaign type** | How the message is made: single audio file, canned template, VAS menu, VXML app, or TTS. |
| **Dial list (DL)** | The list of phone numbers to call. |
| **Blacklist** | Numbers that must **never** be called. |
| **Schedule** | When the campaign runs (start/end time). |
| **Time rules** | Time zone, holidays, barring hours (e.g. no calls at night). |
| **TPT (throughput)** | How many calls at the same time a client is allowed. |
| **Channel** | One phone line on the IVR. All clients share the channels. |
| **Priority** | 0 Normal, 1 Important, 2 Urgent, 3 Emergency. |
| **Retry policy** | If busy / no answer → try again later, N times. |
| **CLI** | The caller number the customer sees. |
| **Result / EVR** | What happened on each call, saved for reports. |
| **Alert** | SMS / email notice (campaign started, completed, quota finished ...). |

---

## 4. The 12 OBD programs

All live in `/opt/ivr/bin`.

| # | Program | Job in one line |
|---|---|---|
| 1 | `OBD_CgiMsgHdlr` | Takes requests from the web GUI. |
| 2 | `OBD_CallFlowBuilder` | Builds the VXML for what the customer will hear. |
| 3 | `OBD_ClientTptInfoLoader` | Loads each client's call limit (TPT) into shared memory. Runs once, then exits. |
| 4 | `OBD_ClientPrMgr` | Gatekeeper: says yes/no to "may this client make one more call?" |
| 5 | **`OBD_Scheduler`** | **The heart.** Picks due campaigns and numbers, and tells the IVR to dial. |
| 6 | `OBD_RspHdlr` | Saves each call result and frees the channel. |
| 7 | `OBD_ResetChannelTpt` | Keeps the channel / TPT counters correct. |
| 8 | `OBD_CampAlertMgr` | Creates alerts about campaigns. |
| 9 | `OBD_ClientAlertMgr` | Creates alerts about clients. |
| 10 | `OBD_AlertMsgHdlr` | Sends the alerts out (SMS / email via GGI). |
| 11 | `OBD_RpcAlrtClient` | Sends alerts to another server. |
| 12 | `OBD_RpcAlrtServer` | Receives alerts from another server. |

The `OBD_STUB_*` programs are **test tools** (they send fake messages to test one program alone). They are not part of normal running.

---

## 5. The full flow, step by step

### Phase A – Setup (done once, by a person in the GUI)

```
 1. User creates:  Client → Campaign → Dial list → Schedule
        │
        ▼
 2. OBD_CgiMsgHdlr receives the GUI request → saves it in the OBD database
        │
        ▼
 3. OBD_CallFlowBuilder builds the campaign's call flow (VXML)
    = "what the customer will hear" (play audio, press 1, ...)
```

### Phase B – Start-up (when `ObdStart` runs)

```
 4. OBD_ClientTptInfoLoader reads each client's limit from the DB
    → puts it into SHARED MEMORY → exits
 5. OBD_ClientPrMgr starts and guards that shared memory
 6. Alert managers, RspHdlr, Scheduler, ResetChannelTpt, RPC start
```

### Phase C – One call (repeats for every number)

```
 7. OBD_Scheduler: "campaign X is due now" (DB) → takes the next number
        │   (checks schedule, time zone, holiday, barring hours, blacklist)
        ▼
 8. OBD_Scheduler ──> OBD_ClientPrMgr: "may client X make 1 more call?"
    OBD_ClientPrMgr ──> "yes, use a channel"  /  "no, limit reached → wait"
        │ yes
        ▼
 9. OBD_Scheduler ──> IVR: "call 98xxxxxxxx with campaign X's flow"
        │
 ====== the IVR does the call ======
        ▼
10. IVR_SessionManager gets the request → loads the outbound call flow
        │
        ▼
11. ACU_SipHandler → Aculab → SIP INVITE to the gateway (SIP_DEST_IP)
        │
        ▼
12. Customer's phone rings
        ├── answers    → message plays, keys (DTMF) collected
        └── busy / no answer / failed
        │
        ▼
13. IVR_SessionManager sends the RESULT back to OBD
 ====== back in OBD ======
        ▼
14. OBD_RspHdlr saves the result in the DB, gives the channel back,
    and (if busy / no answer) the retry policy plans the next attempt
        │
        ▼
15. Channel is free again → back to step 7 for the next number
```

### Phase D – Background (all the time)

```
16. OBD_ResetChannelTpt refreshes the channel / TPT counters
17. OBD_CampAlertMgr / OBD_ClientAlertMgr notice events
       (campaign started / completed / paused / stopped, quota finished,
        account created / expiring / renewed)
       → alert queue → OBD_AlertMsgHdlr → SMS / email
       → OBD_RpcAlrtClient / Server → other servers
```

### Whole picture in one diagram

```
  GUI ──> OBD_CgiMsgHdlr ──> DB (client, campaign, numbers, schedule)
                                 │
         OBD_CallFlowBuilder ────┤  builds VXML
                                 │
  OBD_ClientTptInfoLoader ──> [shared memory: limits] <── OBD_ClientPrMgr
                                 │                              ▲
                                 ▼                              │ channel freed
                           OBD_Scheduler ──"call"──> IVR ──> Aculab ──> customer
                                                      │
                                       result ◄───────┘
                                          ▼
                                     OBD_RspHdlr ──> DB (result)

  OBD_ResetChannelTpt : keeps counters right
  Alert managers ──> OBD_AlertMsgHdlr ──> SMS / email
```

---

## 6. Campaign types (what the customer hears)

| Type | Name | What it plays | Table |
|---|---|---|---|
| VXML | VXML app | an existing IVR application | – |
| QL1 | Single file | one uploaded audio file | `OBD_QL_TYPE1` |
| QL2 | Canned | a ready-made template | `OBD_QL_TYPE2_*` |
| QL3 | VAS campaign | a full flow with menus | `OBD_QL_TYPE3_*` |
| TTS | Text-to-speech | typed text → computer voice (internet TTS service) | `OBD_QL_TYPE4` |

> For first tests, use **QL1 (single audio file)**. It is the simplest.

---

## 7. How the programs talk to each other

They do **not** call each other directly. They use Linux IPC:

- **Message queues** – like mailboxes. One program drops a message, another picks it up.
  Keys are in `ipc.cfg` (e.g. `MSG_CHANNEL_MGMT_REQ_Q`, `MSG_SCHEDULE_RSP_Q_RCV`, `MSG_ALERT_QUEUE_RCV`).
- **Shared memory** – a common notice board. The client limits (TPT) live here.

Check them with:
```bash
ipcs -q     # message queues
ipcs -m     # shared memory
```

**Rule:** the program that **receives** messages must start **before** the program that **sends** them.
That is why `OBD_Scheduler` starts near the end.

---

## 8. Start, stop and control

### Start order (from `ObdStart`)

| Order | Program | Note |
|---|---|---|
| 1 | `OBD_ClientTptInfoLoader 0 1` | runs and exits (loads limits) |
| 2 | `OBD_ClientAlertMgr 1` | |
| 3 | `OBD_CampAlertMgr 1` | |
| 4 | `OBD_CallFlowBuilder 1` | |
| 5 | `OBD_ClientPrMgr 1` | |
| 6 | `OBD_RspHdlr 1` | |
| 7 | `OBD_Scheduler 1` | starts calling |
| 8 | `OBD_ResetChannelTpt` | |
| 9 | `OBD_RpcAlrtClient 1` | |
| 10 | `OBD_RpcAlrtServer 1` | |

The `1` is the instance number.

### Commands (as user `ivr`)

```bash
/opt/ivr/etc/scripts/ObdStart       # start all
/opt/ivr/etc/scripts/ObdStop        # stop all
/opt/ivr/etc/scripts/ObdConfig      # re-read config without restart (signal 10)
/opt/ivr/etc/scripts/ObdTrace       # turn traces on/off
ps -ef | grep [O]BD_                # see what is running (expect 9)
```

### Full platform start on the server

```bash
# as root – Aculab
cd /usr/local/tayana/v6 && source setV6.sh
nohup ./bin64/acuresmgr -start    > /var/log/aculab/acuresmgr.out 2>&1 &
sleep 3
nohup ./bin64/ProsodySServ -start > /var/log/aculab/prosodys.out  2>&1 &
sleep 10; ./bin64/prosody_ip_card_mgr --list      # must say Connected

# as ivr – IVR then OBD
/opt/ivr/etc/scripts/IvrStart
/opt/ivr/etc/scripts/ObdStart
ps -ef | grep -E "[A]CU_|[I]VR_|[O]BD_"
```

---

## 9. Configuration

All in `/opt/ivr/etc/config/`. OBD and IVR **share the same files** (the OBD settings are added at the end).

| File | What OBD reads from it |
|---|---|
| `kernel.cfg` | `OBD_DB_CLIENT`, country code, time zone, app prefixes (`QL_`, `CANNED_`, `CAMP_`, `TTS_`, `NTTS_`), paths, DTMF timeout |
| `system.cfg` | `OBD_DB_CLIENT` (Scheduler reads it here), TTS settings |
| `ipc.cfg` | queue and shared-memory keys |
| `trace.cfg` | trace on/off per program |
| `LogText.cfg` | log message texts |

Database login is in `/opt/ivr/etc/scripts/ivr.env`:
```
OBD_DB_NAME=host@dbname
OBD_DB_USER=...
OBD_DB_PASS=...
```

`OBD_DB_CLIENT` values: **1 = MySQL/MariaDB**, **10 = PostgreSQL**, other = Oracle.
It **must be the same** in `kernel.cfg` and `system.cfg`.

> Never paste DB passwords or API keys into chat, Teams or git.

---

## 10. Main database tables

| Table | Holds |
|---|---|
| `OBD_CLIENT_MAST` | clients, status, quota |
| `OBD_CAMPAIGN_MAST` | campaigns, type, status |
| `OBD_DL_MAST`, `OBD_DL_DETAILS` | dial lists and numbers |
| `OBD_BL_MAST` | blacklist |
| `OBD_SCHEDULE` | calls to make / made |
| `OBD_SCHEDULE_ATTEMPT` | every attempt (for retries) |
| `OBD_SCHEDULE_HISTORY` | finished calls |
| `OBD_RETRY_POLICY` | retry rules |
| `OBD_CLI_DETAILS` | caller numbers |
| `OBD_QL_TYPE1/2/3/4` | message content per campaign type |
| `HOLIDAY_*`, `TIME_ZONE_*` | holidays and time zones |
| `ALERT_*` | alert settings |

### Campaign status (`CAMP_STATUS`)
`0` Created · `1` Scheduled · `2` Active · `3` Inactive · `4` Paused · `5` Completed · `6` Expired · `7` Archived · `8` Deleted · `9` Rescheduled

### Client status
`0` Active · `1` Inactive · `2` Deleted · `3` Suspended · `4` Created

---

## 11. How to check a call (logs)

Traces are in `/opt/ivr/var/trace/` (or on the terminal where the program was started).

What a good outbound call looks like:
```
OBD_Scheduler     → picks campaign, sends call request to IVR
IVR_SessionManager→ outgoing call
ACU_SIP           → INVITE sent ... Call Connected
ACU_SIP           → PLAY ... Play Completed Successfully
OBD_RspHdlr       → result saved, channel released
```

Useful SQL:
```sql
SELECT CAMP_ID, CAMP_STATUS FROM OBD_CAMPAIGN_MAST;
SELECT * FROM OBD_SCHEDULE ORDER BY 1 DESC LIMIT 10;
```

---

## 12. Common problems and what they mean

| You see | Meaning | Fix |
|---|---|---|
| `CfgKey:XXX ... Parameter not found in file` → `Exiting` | a setting is missing in the config file | add `XXX=value` to the file named in the message |
| `Table '...' doesn't exist` | DB table not created | create it from `obd/etc/dbscripts/` (ask the lead which scripts) |
| `Process already running` | an old copy is still running | `ObdStop` first, then `ObdStart` |
| `... not found` when starting | missing library | check `ldd /opt/ivr/bin/OBD_xxx` |
| Calls not going out | IVR / Aculab / route problem | check `ps` for `IVR_*`, `ACU_SipHandler`; check `SIP_DEST_IP` gateway |
| `Q_BYTES_LIMIT_ERR` | a queue is full because its reader is not running | start the missing program |

**Tip:** if a program dies, start it alone in the foreground and read the **last lines**:
```bash
source /opt/ivr/etc/scripts/ivr.env
/opt/ivr/bin/OBD_CallFlowBuilder 1 2>&1 | tail -30
```

---

## 13. Known gaps on the new RHEL 9 server

- **TTS campaigns:** table `OBD_QL_TYPE4` is not in any DB script in git; it needs internet access to the TTS service. Skip TTS for now.
- **MariaDB scripts are older** than the PostgreSQL scripts (some newer tables only exist in `psql/`). The team must decide which DB OBD uses.
- Some settings were missing from the config files in git (`TYPE_TTS_APP_PREFIX`, `TYPE_NTTS_APP_PREFIX`, `OBD_TTS_CONV_MODEL_ID`, `OBD_NTTS_CAMP_PATH`, `OBD_DTMF_TIMEOUT`); temporary values were added – confirm real values with the team.
- **Aculab licence** is temporary: 1 call channel, expires around 24 Dec. Only one call at a time.
- **Nothing starts automatically after a reboot** yet (Aculab, IVR, OBD must be started by hand).

---

## 14. First test (simplest end-to-end)

1. All running: `ps -ef | grep -E "[A]CU_|[I]VR_|[O]BD_"`
2. GUI: 1 client (quota 5) → 1 **single-file audio** campaign → dial list with **1 test number** → schedule **now**.
3. Phone rings → answer → you hear the audio.
4. DB shows the result in `OBD_SCHEDULE`, campaign ends with `CAMP_STATUS = 5`.

If all four happen, the OBD core flow works.
