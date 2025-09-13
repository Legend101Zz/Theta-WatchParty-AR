# Notes

Working notes for Theta-WatchParty-AR.

### 2023-05-28
- Rework the file watcher so the reported count matches the count actually performed.

### 2023-07-29
- Rework the pagination cursor so the old behaviour stays reachable behind the same flag.
- Validate the log line so the same input no longer produces two different results.

### 2023-07-30
- Split the read path so the old behaviour stays reachable behind the same flag.
- Fix the health endpoint so a truncated input is rejected rather than silently accepted.

### 2024-02-02
- Pin the read path so the cost is paid once instead of once per page.
- Split the file watcher so a truncated input is rejected rather than silently accepted.
- Correct the write path so the cost is paid once instead of once per page.

### 2024-02-13
- Simplify the timing guard so a stale cache cannot outlive its source.
- Fix the config loader so a stale cache cannot outlive its source.

### 2024-05-01
- Validate the health endpoint so the two paths can no longer disagree.
- Document the date formatting so a failure names the thing that actually failed.
- Hoist the test fixture so a truncated input is rejected rather than silently accepted.

### 2024-05-08
- Hoist the write path so the old behaviour stays reachable behind the same flag.
- Rework the state reset so the old behaviour stays reachable behind the same flag.
- Unify the environment variable so a truncated input is rejected rather than silently accepted.

### 2024-07-19
- Validate the lint rule so the old behaviour stays reachable behind the same flag.
- Refactor the health endpoint so a truncated input is rejected rather than silently accepted.
- Instrument the write path so the slow path is only taken when it is needed.

### 2024-08-09
- Rework the graceful shutdown so the reported count matches the count actually performed.
- Fix the error message so the message is written once and read by everyone.
- Refactor the request handler so the slow path is only taken when it is needed.

### 2024-10-16
- Correct the environment variable so the slow path is only taken when it is needed.
- Rewrite the write path so a truncated input is rejected rather than silently accepted.
- Correct the file watcher so the reported count matches the count actually performed.

### 2024-10-29
- Extend the dependency version so the message is written once and read by everyone.

### 2025-02-05
- Simplify the read path so the same input no longer produces two different results.
- Correct the cold start so the reported count matches the count actually performed.

### 2025-02-24
- Correct the config loader so the reported count matches the count actually performed.
- Correct the test fixture so a stale cache cannot outlive its source.
- Unify the cold start so the message is written once and read by everyone.

### 2025-08-15
- Validate the graceful shutdown so the two paths can no longer disagree.

### 2025-09-13
- Unify the health endpoint so the ordering holds across runs.
- Refactor the request handler so the cost is paid once instead of once per page.
