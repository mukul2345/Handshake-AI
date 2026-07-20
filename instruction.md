There is an Apache-style access log located at `/app/access.log`. Analyze the traffic and summarize your findings in a JSON report.

Save your report to `/app/report.json`. The JSON object must contain exactly the following keys:
* `total_requests`: The total number of requests in the log (integer).
* `unique_ips`: The total number of unique client IP addresses (integer).
* `top_path`: The exact path that was requested the most frequently (string).