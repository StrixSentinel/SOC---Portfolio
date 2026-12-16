# SOC Tier-1 Alert Triage Workflow

> A Tier-1 analyst's job is not to read millions of logs — it's to turn a queue
> of alerts into clear verdicts, fast and defensibly. This is the workflow I use.

---

## 1. From event to alert

Every alert sits at the end of a pipeline:

```
Event          →  Log              →  SIEM / EDR        →  Detection rule  →  ALERT
(login,           (OS, firewall,      (millions/day)        fires on            (the few
 process,          cloud record)                            suspicious          worth a look)
 download)                                                  patterns)
```

- **Event** — something happened (a user logged in, a process started, a file was downloaded).
- **Log** — the record of that event.
- **Alert** — a notification raised when an event (or a chain of them) matches a rule.

So the analyst reviews **dozens of alerts** instead of **millions of logs**. Alerts
are managed in a **SIEM** (Splunk ES, Elastic), sometimes fed into a **SOAR** for
automation or an **ITSM** (Jira, TheHive) for case tracking.

---

## 2. Alert properties I check first

Whatever the platform, alerts share the same core fields. The ones that drive a
Tier-1 decision:

| Field | Why it matters |
|---|---|
| **Name** | Comes from the detection rule — tells me the category at a glance |
| **Severity** | Low → Medium → High → Critical. A starting hint, **not** a verdict |
| **Status** | New → In Progress → Closed. Keeps analysts from colliding |
| **Verdict** | True Positive (real) vs False Positive (noise) — the output of triage |
| **Fields** | The concrete values that fired the rule: host, user, command line, IP |

> **Alert time ≠ event time.** The alert usually lands a few minutes after the
> event it describes — worth remembering when reconstructing a timeline.

---

## 3. Prioritisation: which alert first?

When the queue is full, order matters. My rule of thumb — **new → severe → old**:

1. **Filter** — take only new, unassigned alerts (don't double-work a colleague's case).
2. **By severity** — Critical first, then High, Medium, Low.
3. **By age within a severity** — **oldest first**. If two intrusions are real, the
   older attacker is likely already further along (exfiltrating), while the newer
   one is still finding their footing.

Then I **assign the alert to myself** and set it to **In Progress** so the whole
team can see it's being handled.

---

## 4. The triage itself — three phases

```
1. INITIAL ACTIONS        2. INVESTIGATION              3. FINAL ACTIONS
──────────────────        ─────────────────             ────────────────
Assign to me              Who/what is affected?         Verdict: TP or FP?
Set "In Progress"         What happened?                Write the comment
Read name, description,   Check context (before/        Set "Closed"
indicators                after the event)              (escalate to L2 if needed)
                          Check threat intel
```

**Investigation** is the hard part. With a playbook/runbook I follow it; without
one, I answer four questions:

| Question | Example |
|---|---|
| **Who/what** is at risk? | User, host, cloud resource, network, website |
| **What action** does the alert describe? | Suspicious login, malware, phishing |
| What happened **just before/after**? | Other suspicious events on the same user/host |
| What does **threat intel** say? | Reputation of the IP / hash / domain (VirusTotal, AbuseIPDB) |

Every verdict ends with a **comment** that states what I checked and why I decided
the way I did. Structure I use:

> *What fired* (host / user / volume / destination) → *what I checked and what it
> means* → "**Therefore**, this is a True / False Positive."

---

## 5. Worked example (training scenario)

Three alerts from a lab queue, triaged in priority order. The lesson matters more
than the alerts:

| # | Alert | Severity | Verdict | Deciding evidence |
|---|---|---|---|---|
| 1 | Potential Data Exfiltration | Critical | **False Positive** | Meeting-room device talking to `*.zoom.us`; ~5.8 GB sent / 5.2 GB received — a two-way video-call pattern. Real exfiltration would be one-sided. |
| 2 | Double-Extension File Creation | High | **True Positive** | `…​.mp4.exe` downloaded via browser onto an HR laptop, Mark-of-the-Web pointing to a suspicious domain → escalate to L2 (did it execute?). |
| 3 | Download from GitHub Repository | Low | **False Positive** | A well-known open-source repo pulled by an IT laptop on the developer VPN — normal engineering activity. |

**Takeaway: severity decides nothing.** The Critical alert was harmless; the High
one was the real threat. Only the investigation reveals which is which — so a
Tier-1 analyst earns their keep in phase 2, not by trusting the severity label.

---

## Key terms

- **TP / FP** — True Positive (real threat) / False Positive (noise).
- **MotW (Mark of the Web)** — Windows tags downloaded files with their source URL.
- **Mimikatz** — a tool that dumps credentials/hashes from Windows memory (LSASS); its appearance in an alert is almost always worth escalating.
- **SOAR** — Security Orchestration, Automation & Response: collects alerts, enriches them, runs standard steps automatically.
- **NDR** — Network Detection & Response: like EDR, but for network traffic rather than individual hosts.
