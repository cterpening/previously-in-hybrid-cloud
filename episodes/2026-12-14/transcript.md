# Previously in Hybrid Cloud: Apigee hybrid 1.14 gets a runtime patch

December 14, 2026 · 1:16 · AI-generated narration

## Transcript

### 0:00 · Headlines

Previously in Hybrid Cloud. If your team runs its own Apigee hybrid runtime, there’s a new maintenance release for the one point fourteen branch. This briefing uses AI-generated narration.

*[Short original 8-bit cue]*

### 0:16 · What changed

Google’s December fourteenth note identifies version one point fourteen point twelve as a patch for Apigee hybrid. Among the fixes is a safeguard that limits the work the runtime performs when it processes certain XML documents. This is for the hybrid software that you manage. It is not an announcement that Google has patched every customer’s runtime. Google says the patch images are delivered with the Helm chart rather than requiring a normal manual image swap.

### 0:47 · What to test

First check the branch actually running in your cluster. If it is the one point fourteen branch, read the version-specific upgrade guide and stage the matching chart in a test environment. Verify the new image versions, run a normal API request through your gateway, and check runtime health and latency. If your runtime is on another branch, use that branch’s release notes instead of applying these version numbers to it.

## Sources

- [Google Cloud: Apigee hybrid release notes](https://docs.cloud.google.com/apigee/docs/release-notes#December_14_2026)
