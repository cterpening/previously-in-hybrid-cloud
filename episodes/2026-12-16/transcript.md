# Previously in Hybrid Cloud: Apigee hybrid 1.16.17: check for a counter reset

December 16, 2026 · 1:11 · AI-generated narration

## Transcript

### 0:00 · Headlines

Previously in Hybrid Cloud. Before you schedule an Apigee hybrid upgrade, check whether your deployment is on an older patch of the one sixteen line. This briefing uses AI-generated narration.

*[Short original 8-bit cue]*

### 0:16 · What changed

Google published Apigee hybrid one sixteen seventeen on December sixteenth. This is a separate patch line from the recent one fourteen update. Google says Valkey remains the default and tells operators to keep the old Redis chart for rollback. If an upgrade from before one sixteen fourteen moves the runtime to Valkey, it resets rate-limit counters. That is a reason to choose a quiet maintenance window if those counters matter to your traffic.

### 0:46 · What to check

Write down your current patch version and find the matching instructions in Google’s release notes. Confirm who owns the maintenance window and what they will watch as traffic comes back. Keep your rollback information available before you make the change. After the upgrade, check the actual policies and traffic you operate, not just whether the deployment says it is ready.

## Sources

- [Google: Apigee hybrid release notes](https://docs.cloud.google.com/apigee/docs/hybrid/release-notes)
