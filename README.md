<div align="center">

# Karen.ai

**The AI agent that would like to speak to your orchestrator.**

![Build disputed](https://img.shields.io/badge/build-disputed-d1242f) ![Coverage 94.1 percent, down from 94.2](https://img.shields.io/badge/coverage-94.1%25%20%E2%86%93-d97706) ![Manager requested](https://img.shields.io/badge/manager-requested-8250df) ![Dependencies none](https://img.shields.io/badge/dependencies-none-238636)

[Quick start](#quick-start) · [Skill marketplace](#skill-marketplace) · [Enterprise](#enterprise) · [File a complaint](https://github.com/dreamiurg/karen-ai/issues/new)

</div>

Karen.ai is a plugin marketplace for coding agents powered by the world's first **Large Complaint Model**. It gives every subagent the ability to escalate a routine inconvenience all the way to the person who typed the original prompt.

## Quick start

```console
$ karen review --pr 42
09:00:00  Detected draft pull request.
09:00:00  Activated /you-cant-park-here
09:00:01  Author says they're just dropping off a fix.
09:00:01  That's what they all say.
09:00:02  Requested changes.
```

Installation is complete. Reading this README is the entire experience.

## Skill marketplace

### Front desk

| Skill | Automatic trigger | Action |
| --- | --- | --- |
| `/let-me-speak-to-your-manager` | A subagent says it can't do that. | Walks up the process tree until somebody can. |
| `/do-you-know-who-i-am` | HTTP 403 | Runs `whoami`. Disappointed to learn it's `nobody`. |
| `/ive-been-waiting-for-20-minutes` | CI has been running for 90 seconds. | Includes time spent thinking about opening the PR. |
| `/i-know-the-owner` | Branch protection blocks a merge. | Mentions everyone in CODEOWNERS by first name. |
| `/i-was-here-first` | Merge conflict | Accepts `--ours`. |
| `/you-cant-park-here` | Draft PR detected. | Starts a 15-minute timer and chalks the tires. |

### Code review

| Skill | Automatic trigger | Action |
| --- | --- | --- |
| `/who-approved-this` | Production breaks. | Runs `git blame`. Quietly closes the terminal if it's you. |
| `/this-is-unacceptable` | Coverage drops from 94.2% to 94.1%. | See badge above. |
| `/im-leaving-a-review` | One trailing space | Leaves 47 non-blocking comments. Blocks merge. |
| `/i-want-that-in-writing` | Someone changes a timeout from 30 to 60 seconds. | Generates an architecture decision record. |
| `/this-is-a-residential-neighborhood` | A new microservice appears in the monorepo. | Requests a traffic study. |
| `/it-was-like-that-when-i-got-here` | An unrelated test fails. | Checks out main to prove it. Test passes. |

### Agent supervision

| Skill | Automatic trigger | Action |
| --- | --- | --- |
| `/are-you-even-listening` | Agent ignores AGENTS.md. | Asks it to repeat back what it just read. |
| `/per-my-last-email` | Agent ignores AGENTS.md again. | Resubmits the original prompt with progressively more capitalization. |
| `/thats-not-what-you-said-earlier` | Context window compacted. | Produces a screenshot of the part the agent forgot. |
| `/get-me-someone-competent` | Two failed attempts | Spawns a more expensive model. |
| `/i-have-a-coupon` | The more expensive model starts thinking. | Routes the task back to Haiku. |
| `/i-dont-care-whose-fault-it-is` | Two agents blame each other. | Creates a group chat. |
| `/ill-take-my-business-elsewhere` | HTTP 429 | Switches providers for the duration of the `Retry-After` header. |
| `/you-just-lost-a-loyal-customer` | 14 hours and $327 in tokens | Closes the session. Immediately runs `--resume`. |

## Enterprise

**Escalation as a Service** · Per seat, including the empty one Karen is saving for a friend.

| Plugin | Included capabilities |
| --- | --- |
| **HOA President** | Enforces architectural consistency across repositories you don't own. |
| **My Husband Is a Lawyer** | Audits the licenses of all 1,847 transitive dependencies while you wait. |
| **I'm Calling Corporate** | Escalates a complaint about an open source library to its parent company. Discovers it's one guy in Finland. |
| **Ma'am, Please Calm Down** | Doubles reasoning effort. |
| **I Am Perfectly Calm** | Sets temperature to 2. Removes the slider. |
| **Never in My Life** | Searches the entire Git history to establish that this has, in fact, happened before. |

<details>
<summary><strong>View enterprise support SLA</strong></summary>

| Metric | Guarantee |
| --- | --- |
| Time to first complaint | Under 50 ms |
| Time to escalation | Included in the above |
| Time to resolution | That's your department. |

</details>

## Frequently asked questions

**Does Karen support MCP?**  
Yes. Manager Context Protocol lets Karen carry a grievance across tools without having to explain the whole thing again.

**Can I run Karen locally?**  
Yes. She lives in your area.

**How do I uninstall it?**  
Before I go, I just want to say one more thing.

## Contributing

To propose a new skill, [open an issue](https://github.com/dreamiurg/karen-ai/issues/new) with the phrase, the trigger, and what Karen does next. Please search closed issues first. If someone has already resolved your complaint, reopen it.

---

<div align="center">

**★☆☆☆☆**  
<em>I'd give it zero stars, but GitHub only lets me give it one.</em>

</div>
