# Incident Report — SSH Brute Force Attack
**Report ID:** IR-2026-001
**Severity:** HIGH
**Status:** Contained
**Analyst:** poushali.sec
**Date:** 2026-05-10
**Time to Detect:** < 2 minutes (automated SIEM alert)
**Time to Contain:** 4 minutes

---

## 1. Executive Summary

An SSH brute force attack was detected against the SOC lab environment
by the automated SIEM pipeline. The attack originated from 192.168.77.132
(Kali Linux attack VM) targeting the root account with 135 failed
authentication attempts. The source IP was blocked via UFW within 4
minutes. No successful authentication was recorded.

---

## 2. Timeline

| Time (UTC)  | Event |
|---|---|
| 20:23:54 | First failed SSH login from 192.168.77.132 |
| 20:24:00 | 5th failed attempt — detection threshold crossed |
| 20:24:01 | SIEM alert fires — event_type: authentication_failure |
| 20:24:15 | 135 total attempts logged |
# Incident Report — SSH Brute Force Attack

**Report ID:** IR-2026-001
**Severity:** HIGH
**Status:** Contained
**Analyst:** poushali.sec
**Date:** 2026-05-10
**Time to Detect:** 2 minutes
**Time to Contain:** 4 minutes

---

## 1. Executive Summary

An SSH brute force attack was detected against the SOC lab environment by the automated SIEM pipeline. The attack originated from 192.168.77.132 (Kali Linux attack VM) targeting the root account with 135 failed authentication attempts. The source IP was blocked via UFW within 4 minutes. No successful authentication was recorded.

---

## 2. Timeline

| Time (UTC) | Event |
|---|---|
| 20:23:54 | First failed SSH login from 192.168.77.132 |
| 20:24:00 | 5th failed attempt — detection threshold crossed |
| 20:24:01 | SIEM alert fires — event_type: authentication_failure |
| 20:24:15 | 135 total attempts logged |
| 20:28:00 | Analyst reviews alert in Kibana |
| 20:28:30 | Source IP blocked via UFW |
| 20:29:00 | Attack stops — no further attempts |

---

## 3. Detection Details

- SIEM Rule: SSH Brute Force (elastalert/rules/01_ssh_brute_force.yml)
- Detection Logic: 5+ failed SSH logins from same IP within 2 minutes
- Log Source: /var/log/auth.log via Filebeat to Logstash
- Index: soc-logs-linux_auth-2026.05.10
- Total Events: 135 authentication failures

Sample log entry:
Failed password for root from 192.168.77.132 port 35256 ssh2

---

## 4. Attack Details

| Field | Value |
|---|---|
| Source IP | 192.168.77.132 |
| Target Account | root |
| Target Host | ubuntu-soc-lab |
| Protocol | SSH TCP/22 |
| Tool Used | Hydra v9.5 |
| Attempts | 135 failed, 0 successful |
| MITRE Tactic | Credential Access |
| MITRE Technique | T1110 - Brute Force |
| Threat Score | 3/10 |

---

## 5. Containment

Commands used to contain the attack:

sudo ufw deny from 192.168.77.132 to any
sudo ufw status | grep 192.168.77.132
last | grep 192.168.77.132
grep "Accepted" /var/log/auth.log | grep 192.168.77.132

No successful logins confirmed after containment.

---

## 6. Root Cause

- SSH port 22 exposed on public interface
- Root login via password enabled (intentional lab configuration)
- No fail2ban or rate limiting configured

---

## 7. Recommendations

| Priority | Action |
|---|---|
| Critical | Disable SSH password auth: PasswordAuthentication no |
| Critical | Disable root SSH login: PermitRootLogin no |
| High | Install fail2ban: sudo apt install fail2ban |
| Medium | Move SSH to non-standard port |
| Low | Enable MFA for SSH logins |

---

## 8. MITRE ATT&CK Mapping

- Tactic: Credential Access
- Technique: T1110 - Brute Force
- Sub-technique: T1110.001 - Password Guessing
- Platform: Linux
- Data Source: Authentication logs via auth.log
- Detection Method: Threshold alerting via ElastAlert 2

---

## 9. Lessons Learned

The SIEM pipeline detected the attack within seconds of the threshold being crossed. Automated MITRE tagging and threat scoring allowed instant triage without manual log analysis.

What worked well:
- Automated detection with under 30 second latency
- MITRE ATT&CK auto-tagging by Logstash pipeline
- 135 events captured with full source IP and timestamp context

What to improve:
- Add automated IP block response via Python and UFW API
- Integrate AbuseIPDB for IP reputation lookup before alerting
- Tune detection threshold based on normal baseline traffic


