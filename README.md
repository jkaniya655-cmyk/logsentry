# LogSentry: Security Log Analyzer

A browser tool that reads web server and SSH logs and flags signs of attack.

**Live site:** (paste your GitHub Pages link)

## How to use
Open the site, click **Load sample** (or open your own log file), then **Analyze logs**.

## Security architecture

```mermaid
flowchart LR
  A[User pastes or opens a log] --> B[Decode each line]
  B --> C[Signature rules]
  B --> D[Per-IP behaviour counters]
  C --> E[Findings table]
  D --> E
  E --> F[CSV download]
```

Everything inside this flow runs in the user's browser. There is no server or database.

| Detection | Rule | Severity |
|---|---|---|
| SQL injection | UNION SELECT, OR 1=1, DROP TABLE | High |
| Cross-site scripting | script tags, javascript:, onerror= | High |
| Path traversal | ../ or /etc/passwd | High |
| Account takeover | successful login after 5 or more failures | High |
| Brute force | 5 failed logins from one IP | Medium |
| Directory scanning | 5 "404 not found" responses to one IP | Medium |

### Protecting the tool itself
| Risk | Defence |
|---|---|
| Malicious log text running in the page | Output is written with `textContent` |
| Data leaking to other servers | Nothing is sent; Content Security Policy blocks outside requests |
| CSV formula injection | Cells starting with = + - @ are prefixed |

## Testing report
Tested on: (date, browser). Only made-up sample data with documentation IP addresses was used.

| # | Test | Expected | Actual | Pass/Fail |
|---|---|---|---|---|
| 1 | Load sample | 16 lines checked, 6 findings | | |
| 2 | Analyze an empty box | Message asks for log lines | | |
| 3 | One normal line with status 200 | 0 findings | | |
| 4 | 4 failed logins from one IP | No brute force finding | | |
| 5 | 5 failed logins from one IP | 1 brute force finding | | |
| 6 | Line containing `<script>alert(1)</script>` | Flagged, no popup appears | | |
| 7 | Download CSV after loading sample | File with 6 findings | | |

## Limitations
- Pattern matching can miss disguised attacks or raise false alarms.
- Counts cover the whole file and ignore time windows.
- Only IPv4 addresses and the log styles above are supported.

## Ethics
Analyze only logs from systems you own or have written permission to test.
https://jkaniya655-cmyk.github.io/logsentry/
| 1 | Load sample | 16 lines checked, 6 findings | 16 lines, 6 findings | Pass |
