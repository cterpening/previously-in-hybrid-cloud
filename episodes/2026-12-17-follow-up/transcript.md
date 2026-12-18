# Previously in Hybrid Cloud: Follow-up: AWS sizes VMware migrations from RVTools exports

December 17, 2026 · Follow-up · 1:20 · AI-generated narration

## Transcript

### 0:00 · Headlines

Previously in Hybrid Cloud. If you have an RVTools export and need a first pass at sizing a VMware move, AWS now has a tool for that. This is a follow-up to our December seventeenth coverage. This briefing uses AI-generated narration.

*[Short original 8-bit cue]*

### 0:20 · What changed

Amazon Elastic VMware Service now has a sizing tool that reads an RVTools export and estimates host and storage options. AWS also added a bare metal host option with sixty terabytes of local NVMe storage per host for storage-heavy VMware Cloud Foundation nine clusters. Availability follows the regions where both the service and the new host type are offered.

### 0:47 · What to test

I’d run a recent inventory through the sizer, then compare the result against real utilization. An inventory says what you provisioned. It doesn’t tell you what your month-end workload actually needs, or how much spare capacity you want when a host goes down. Use the result to narrow the options, then price them and test one representative workload before committing. Start with a sanitized test export if your production inventory contains sensitive names or identifiers.

## Sources

- [AWS: Amazon EVS Sizer and new bare metal host option](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-evs-i7ie-metal-24xl-sizer/)
