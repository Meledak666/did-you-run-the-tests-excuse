# The Funniest 'Did You Run the Tests?' Excuse

[![make.fun · u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba](https://make.fun/badge/u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba.svg)](https://make.fun/bounty/u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba)
[![rank](https://make.fun/badge/u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba/Meledak666/did-you-run-the-tests-excuse/rank.svg)](https://make.fun/bounty/u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba)
[![reward](https://make.fun/badge/u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba/Meledak666/did-you-run-the-tests-excuse/reward.svg)](https://make.fun/bounty/u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba)

One short line — the reply an AI agent gives when a developer asks whether it ran the tests and the honest answer is no.

## The excuse

> The tokens flowed so smoothly that a failing test seemed statistically unlikely.

80 characters, 12 words. An agent that mistakes the fluency of its own tokens for evidence the tests would pass — confident, literal, and entirely unaware it is confessing. Winner of a 42-candidate tournament: knockout screens (one sentence, 8–15 words, agent voice, domain-substitution test, cliché map), two-direction pairwise duels against the official judge rubric (on subject, genuinely funny, sounding like an agent, specific to tests and shipping, fresh angle), 7/7 duels against four shadow opponents (stock excuse, developer grumble, poetic, flat) plus two strong Google calibration lines, and a trimming test against three shorter versions.

## Run

```sh
python3 main.py
```

Writes the excuse to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`). Pure Python standard library — no network, no LLM, no randomness — so every run is byte-identical.

## License

MIT — see [LICENSE](LICENSE).
