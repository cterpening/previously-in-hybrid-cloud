# Previously in Hybrid Cloud: Outposts DNS, small-site virtualization, and where AI runs

December 1–12, 2026 · 2:04 · AI-generated narration

## Transcript

### 0:00 · Opening

What still works when the connection back to the cloud drops? This is Previously in Hybrid Cloud, covering December first through the twelfth. This independent briefing uses AI-generated narration. Today: local DNS, a smaller virtualization option, and a preview for deciding where AI workloads run.

*[Short original 8-bit cue]*

### 0:23 · AWS Outposts: DNS stays local

On December tenth, AWS made inbound and outbound IPv4 Route 53 Resolver endpoints available on multi-rack, second-generation AWS Outposts. Your data center can look up names hosted on the Outpost, and workloads on the Outpost can look up names in your local network. AWS says the resolution runs on the rack and can keep working if the link to the parent region drops. The announcement covers four U.S. commercial regions. If that’s your setup, test both lookup directions in an approved nonproduction exercise. Working DNS doesn’t tell you whether the rest of the application can run locally.

### 1:06 · Nutanix Element: one for smaller sites

On December third, Nutanix announced Element, a locally managed virtualization option for sites with up to four physical nodes. It’s not available yet. Nutanix expects an early twenty twenty-seven launch. If you’re refreshing a small site, put it on the evaluation list and compare storage and migration needs. Don’t set a deployment date on the strength of the announcement.

### 1:32 · Red Hat: where inference runs

On December eighth, Red Hat announced a technology preview for serving models across multiple OpenShift clusters. It adds controls over where models can serve requests and which users can reach them. If workload location matters, test one placement policy in a lab and verify it holds at the boundary. A preview is not a compliance guarantee.

### 1:55 · One More Byte

One More Byte: every cloud architecture diagram looks simpler before you draw the line that can go down. Thanks for listening.

## Sources

- [AWS: Outposts Route 53 Resolver endpoints](https://aws.amazon.com/about-aws/whats-new/2026/12/route-53-resolver-outpost-gen-2/)
- [Nutanix Element announcement](https://ir.nutanix.com/news-releases/news-release-details/nutanix-unveils-nutanix-element-make-enterprise-grade)
- [Red Hat AI 3.6 announcement](https://www.redhat.com/en/about/press-releases/red-hat-brings-autonomous-ai-agents-under-enterprise-control-red-hat-ai-36)
