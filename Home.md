<p align="center"><img src="https://raw.githubusercontent.com/yatuk/multi-model-orchestra/main/docs/assets/logo.png" width="120" alt="multi-model-orchestra logo: a cartoon conductor with a red bow tie raising a baton"></p>

# multi-model-orchestra wiki

**Let one expensive model conduct, cheaper models play, and check every answer before it's used.**

This wiki is a map. The real documentation lives in the repo, so it is versioned with the code and reviewed in pull requests. Every link below points there.

## Start here

| If you want to | Read |
|---|---|
| Install it and try it in five minutes | [Quick start](https://github.com/yatuk/multi-model-orchestra#quick-start) |
| Understand routing, briefs, the runner and its status codes | [How it works](https://github.com/yatuk/multi-model-orchestra/blob/main/docs/how-it-works.md) |
| Leave an agent working while you are away | [otomode](https://github.com/yatuk/multi-model-orchestra/blob/main/docs/otomode.md) |
| See the numbers (lane benchmark, A/B test) | [Benchmark](https://github.com/yatuk/multi-model-orchestra/blob/main/docs/benchmark.md) |
| Get answers to the usual questions | [FAQ](https://github.com/yatuk/multi-model-orchestra/blob/main/docs/faq.md) |
| Read the README in your language | [19 languages](https://github.com/yatuk/multi-model-orchestra) (language line at the top of the README) |
| See what changed | [CHANGELOG](https://github.com/yatuk/multi-model-orchestra/blob/main/CHANGELOG.md) and [v1.0.0](https://github.com/yatuk/multi-model-orchestra/releases/tag/v1.0.0) |

## The idea in four steps

1. **Route.** Each job goes to the cheapest tier that can carry it: Opus for hard work, Sonnet for routine work, Haiku or a cheap GPT/DeepSeek lane for bulk.
2. **Brief.** Each tier gets a brief written for it: loose for Opus, step by step for strict executors, rules plus examples for bulk.
3. **Run.** Every external lane goes through one runner, `mmo-run`, which ends with a hard status (`ok`, `failed`, `timeout`, `empty`, `limit`, `auth`, `model`). Lanes that write files run only in a git worktree.
4. **Check.** A lane's "done" is a claim. The conductor reads the diff and runs the check itself before anything is merged.

## Numbers so far

- **A/B, skill vs. plain "use subagents"** (2 runs per arm): the same hidden-test score (36/36 in every run). The skill arm cost about 40% less, because its sub-agents ran on Sonnet instead of inheriting the main model. Small n, cost is a list-price proxy. [Details](https://github.com/yatuk/multi-model-orchestra/blob/main/docs/benchmark.md)
- **One 5-hour otomode run:** 13 tasks, one commit each. The weekly limit went from 25% to 31%. One run, not a benchmark.

## Get involved

- Questions and ideas: [Discussions](https://github.com/yatuk/multi-model-orchestra/discussions)
- Bugs, new lanes, benchmark results: [open an issue](https://github.com/yatuk/multi-model-orchestra/issues/new/choose) (forms are provided)
- Code: [CONTRIBUTING](https://github.com/yatuk/multi-model-orchestra/blob/main/CONTRIBUTING.md)
- Security: [SECURITY](https://github.com/yatuk/multi-model-orchestra/blob/main/SECURITY.md)

Never paste secrets, personal data or private code into an issue, a brief or a benchmark result. Briefs leave your machine.
