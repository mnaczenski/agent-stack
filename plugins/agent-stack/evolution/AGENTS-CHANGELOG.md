# Agent changelog
One line per change to an agent or command. Every change has an AGT entry and a git commit.

| ID | Agent | Change | Status | Metric | Before | After |
|---|---|---|---|---|---|---|
| AGT-0001 | orchestrator | /build: brief parallel tasks on shared runtime resources; serialize shared integration runs (1.0.1) | trial | parallel-interference log entries per feature | 1.4 (10 in 7) | |
| AGT-0002 | architect | Prove relied-on platform behaviour with code or plan its verification (1.0.2) | trial | wrong-platform-assumption deviations per feature | 0.86 (6 in 7) | |
| AGT-0003 | pm | Cap prd.md at 15 requirements and 1,500 words; propose a split when bigger (1.0.3) | trial | prd.md words / requirements | median 2,433 / 15 | |
| AGT-0004 | architect | Cap architecture.md at 3,000 words, tasks at 200 words (after AGT-0002 is evaluated) | proposed | architecture.md words; words per task | median 6,473; ~350 | |
