# 6. Speed & Parallel Processing

*Making agents fast enough for production*

Read it on the site, with the interactive parts: https://learnagenticpatterns.com/pm/speed-at-scale

Agents can run multiple tasks simultaneously: researching, analyzing, and drafting at the same time instead of sequentially. This dramatically reduces wait times. But each parallel branch costs money, so you are trading dollars for speed. This module teaches PMs how to identify parallelizable tasks, calculate cost-speed trade-offs, and design UX for progressive results.

## Why it matters

User patience is measured in seconds. A sequential 5-step agent taking 25 seconds will lose users. Running 3 of those steps in parallel might cut total time to 12 seconds. But 3 parallel branches mean 3x the API cost for that portion. The PM must define the right balance for each use case.

## Key decisions

- What is the maximum acceptable response time for your use case?
- Which tasks are independent and can run simultaneously?
- Is the cost of parallel execution justified by the UX improvement?
- Should you show a progress indicator or stream partial results?

## Questions to ask engineering

- What is our current end-to-end latency and where are the bottlenecks?
- Which steps can we safely parallelize without dependency issues?
- What is the cost impact of running N branches in parallel?
- Can we implement progressive streaming to show results as they arrive?
