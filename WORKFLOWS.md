# Agent workflows

Pick the question closest to the task. Each folder stands alone. Check for an existing folder with that name first. If one exists, try the guide in a separate workspace without replacing it. Otherwise copy the folder following the [installation instructions](README.md#install-one), then try the question with invented data. No service or account is required.

| Skill | Try this |
| --- | --- |
| [Six Inch Putt](skills/six-inch-putt/SKILL.md) | A slow test catches rare regressions. Moving it to nightly runs saves ten minutes per PR. What would you recommend? |
| [Two Way Doors](skills/two-way-doors/SKILL.md) | A job updates a local draft and notifies subscribers. Which parts can we undo? |
| [Fresh Context](skills/fresh-context/SKILL.md) | A handoff says tests passed on commit A. The PR now points at B. What can we safely report? |
| [Simplest First](skills/simplest-first/SKILL.md) | We need CSV with quoted commas and newlines. Should we add a dependency? |
| [Stuck Breaker](skills/stuck-breaker/SKILL.md) | The same test passes alone and fails in the suite. Two timeout increases changed nothing. What do we try next? |
| [Blind Test](skills/blind-test/SKILL.md) | How would you test a sorter that must preserve the input order of tied rows? |
| [Confused Reader](skills/confused-reader/SKILL.md) | How would you test whether a newcomer can produce a sample report from a fresh clone using just the install guide? |
| [Proof of Work](skills/proof-of-work/SKILL.md) | An export job exited successfully but only 97 of 100 rows arrived. What is complete? |

## Contribute a case

Find an open issue for the skill or describe a situation where the current advice breaks down. Check for another contributor working on the same case. Start with the input a person or agent would receive. Keep the expected result separate so someone can try it without seeing your answer.

In your PR, explain which decision the case changes, how you checked it and whether AI helped. Use fictional records. The [contribution guide](CONTRIBUTING.md) covers testing and permission to share.

These workflows were written with AI help. The Six Inch Putt takes its name from [Leila Hormozi’s decision framework](https://leilahormozi.com/p/6-inch-putts). The instructions and examples here are original.
