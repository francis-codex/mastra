---
'@mastra/inngest': patch
---

Inngest agents now run one agentic loop per memory thread at a time, enforced by Inngest. Before, the thread lease lived only in the caller process, so if the caller died mid-run a new stream on the same thread could start a second run alongside the first. The loop function is now keyed on resourceId + threadId with a concurrency limit of 1, so a second run on the thread queues until the first ends. Runs without a thread are unaffected.
