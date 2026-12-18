# Agent changelog
One line per change to an agent or command. Every change has an AGT entry and a git commit.

| ID | Agent | Change | Status | Metric | Before | After |
|---|---|---|---|---|---|---|
| AGT-0001 | orchestrator | /build: brief parallel tasks on shared runtime resources; serialize shared integration runs (1.0.1; reverted in 1.1.4) | reverted | parallel-interference log entries per feature | 1.4 (10 in 7) | 2.0 (8 in 4) |
| AGT-0002 | architect | Prove relied-on platform behaviour with code or plan its verification (1.0.2) | trial (extended) | wrong-platform-assumption deviations per feature | 0.86 (6 in 7) | ~2.5 per feature |
| AGT-0003 | pm | Cap prd.md at 15 requirements and 1,500 words; propose a split when bigger (1.0.3) | kept | prd.md words / requirements | median 2,433 / 15 | median 1,497 words / 15 |
| AGT-0004 | architect | Cap architecture.md at 3,000 words, tasks at 200 words (after AGT-0002 is evaluated) | proposed | architecture.md words; words per task | median 6,473; ~350 | |
| AGT-0005 | orchestrator | /build: leave the loop when only owner steps remain, write a "Waiting for owner" list, close out with those ACs partially met (1.1.1) | kept | features with closing missing at /retro (per feature with owner steps) | 3 of 3 | 0 of 3 |
| AGT-0006 | reviewer | Compare the test run with the CI workflow; each relevant difference is a finding (1.1.2) | trial (extended) | CI failure causes in approved tasks per feature | ~9 in 4 CI-heavy features | 0 in 2 (confounded) |
| AGT-0007 | implementer | Every behaviour or coverage claim carries evidence or is marked unverified (1.1.3) | trial (extended) | review findings on unbacked claims per feature | 11 in 5 (≈1.2 over 9) | ~1.5 per feature |
| AGT-0008 | architect | Read the knowledge of repositories the plan builds on (queued after AGT-0002, before AGT-0004) | proposed | relearned related-repo lessons per feature | 3 of 3 features, ≥2 each | |
| AGT-0009 | orchestrator | /build: own test instance per parallel task or serial; cap and clean up containers; distinct scratch folders; commit named paths only (1.1.5) | trial | parallel-interference log entries per feature | 2.0 (8 in 4) | |
| AGT-0010 | implementer | Show each guard test can fail by breaking the guarded code once; report the red run (1.1.6) | trial | tests found that cannot fail, per feature | ~3.25 (13 in 4) | |
| AGT-0011 | architect | Name every consumer of a changed value or surface and every test the change breaks, each with its task (1.1.7) | trial | ownership extensions + plan gaps per feature | ~3.3 (13 in 4) | |
