# OWASP Juice Shop VAPT (with Wireshark / Wazuh Detection Notes)

Notes and report from practicing web/API VAPT on a **local** OWASP Juice Shop container. Since I already have a SOC background, I also replayed the main bugs while capturing packets in Wireshark (and Wazuh logs) to see what each attack actually looks like on the defender side.

All testing was strictly against localhost (`127.0.0.1:3000`).

## Running the lab
```bash
docker run --rm -p 127.0.0.1:3000:3000 bkimminich/juice-shop
```
Hook Burp Suite up to `127.0.0.1:8080` and add only `http://127.0.0.1:3000` to Scope before doing anything.

## Files
- `report/VAPT_Report_JuiceShop_Template.html` - printable A4 report (fill in real PoCs/screenshots, remove `[TODO]` markers, save as PDF)
- `rules/detection_notes.md` - Wireshark filters and Splunk/Wazuh query ideas for each bug
- `evidence/` - redacted screenshots from Burp, ffuf, and Wireshark

## Findings checklist
Update this table once each finding is tested and reproduced manually:

| ID | Issue | WSTG | Severity | CVSS v3.1 | Done |
|---|---|---|---|---|---|
| F-01 | SQL Injection (login / search) | WSTG-INPV-05 | Critical/High | `[Score]` | [ ] |
| F-02 | IDOR (basket / user API) | WSTG-ATHZ-04 | High | `[Score]` | [ ] |
| F-03 | XSS | WSTG-INPV-01/02 | Medium/High | `[Score]` | [ ] |
| F-04 | Hidden / admin route access | WSTG-ATHZ-02 | High | `[Score]` | [ ] |
| F-05 | Sensitive data exposure / misconfig | WSTG-CONF-04 | Medium | `[Score]` | [ ] |
| F-06 | Auth / JWT / session issue | WSTG-ATHN / SESS | Medium/High | `[Score]` | [ ] |

## How I tested
1. Start Wireshark on loopback.
2. Walk the app normally first with Burp proxying.
3. Reproduce bugs manually in Repeater (and run `ffuf` with `-fs`/`-fw` filtering for paths).
4. Check how those exact requests show up in Wireshark / logs and save detection notes.
5. Write up PoC, impact, fix, and detection notes in the report.
