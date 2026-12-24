# Detection Notes (Juice Shop Lab)

Quick defender-side notes I took while replaying web bugs locally. Update these with the exact strings/URIs from your own captures.

## SQLi (login / search)
- Wireshark filter: `http.request.uri contains "search" or (http.request.method == "POST" and frame contains "login")`
- Look for single quotes (`'`, `%27`), `OR 1=1`, `--`, or `UNION SELECT` in query strings or JSON login bodies.
- Splunk idea:
  ```spl
  index=web_logs (uri_query="*%27*" OR uri_query="*UNION*" OR uri_query="*OR%201=1*" OR status=500)
  | stats count by src_ip, uri_path, status
  | where count >= 3
  ```

## IDOR (basket / API endpoints)
- Wireshark filter: `http.request.uri contains "/rest/basket/" or http.request.uri contains "/api/"`
- Same auth token hitting multiple sequential IDs (`/rest/basket/1`, `/2`, `/3`) with `200 OK`.
- Splunk idea:
  ```spl
  index=api_logs status=200 uri_path="/rest/basket/*"
  | stats dc(uri_path) as unique_ids count by src_ip, user_id
  | where unique_ids > 3
  ```
- Best fix on logging side: log both `session.user_id` and `target_object_owner_id`, alert when they don't match.

## XSS
- Wireshark filter: `http contains "script" or http contains "onerror" or http contains "%3C"`
- Watch for unencoded tags/event handlers in GET params or POST bodies, plus CSP violation reports.

## ffuf / dir brute-forcing
- Wireshark filter: `http.response.code == 404 or http.response.code == 403`
- Easy giveaway: big spike of 404/403 from one IP with a scanner User-Agent in a short window.
- Splunk idea:
  ```spl
  index=web_logs (status=404 OR status=403)
  | bucket _time span=1m
  | stats count by _time, src_ip, user_agent
  | where count > 30
  ```

## Login brute force / JWT issues
- Repeated `401` on `/rest/user/login` (>10 in 2 min per IP/user).
- Watch for invalid signature / `"alg":"none"` errors separately from normal wrong-password logs.
