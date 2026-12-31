# Logging, Telemetry and Metrics

When discussing "log lines" here, that is a catch-all that includes any intentional, messaging to
the user via `stderr` or `stdout`. Examples in Rust include, but are not limited to, `println!`,
`eprintln!`, `info!`, `debug!`, `trace!`, `warn!`, and `error!`.

- Only humans can create prose for log lines
- You can only modify prose in log lines if the current work renders it misleading or incorrect
- You can delete prose in log lines or delete log lines wholesale

## Incident triage and rollout monitoring

- Use authorized read-only queries to correlate logs, metrics and traces with the deployed code. Narrow by time, environment and revision or request ID where available
- For a rollout, compare error rates, latency and a key user operation against a healthy baseline. Check that the new revision is serving traffic before drawing conclusions
- If signals deteriorate, promptly report the impact, supporting evidence and recommended action. Monitoring alone does not authorize pausing or reverting a rollout
- After an incident or when you discover a new diagnostic technique, summarize what to check next time and include useful queries with sensitive values removed
