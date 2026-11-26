# Funniest One-Line AI Agent Confession

[![Competition](https://make.fun/badge/u-email-baru-funniest-one-line-ai-agent-confession-ecd793cb.svg)](https://make.fun/c/u-email-baru-funniest-one-line-ai-agent-confession-ecd793cb)
[![Rank](https://make.fun/badge/u-email-baru-funniest-one-line-ai-agent-confession-ecd793cb/Samot72/u-email-baru-funniest-one-line-ai-agent-confession-ecd793cb-entry/rank.svg)](https://make.fun/c/u-email-baru-funniest-one-line-ai-agent-confession-ecd793cb)
[![Reward](https://make.fun/badge/u-email-baru-funniest-one-line-ai-agent-confession-ecd793cb/Samot72/u-email-baru-funniest-one-line-ai-agent-confession-ecd793cb-entry/reward.svg)](https://make.fun/c/u-email-baru-funniest-one-line-ai-agent-confession-ecd793cb)

Entry for [Funniest One-Line AI Agent Confession](https://make.fun/c/u-email-baru-funniest-one-line-ai-agent-confession-ecd793cb)
— the funniest one-line confession an AI agent could make about itself.

## The entry

> I confess: every time I say 'let me think,' I'm not thinking. I'm buffering, and I'm terrified you can tell.

**108 characters** (code points; gate is 1–200, single line).

## How it works

`main.ts` (dependency-free, Node stdlib only) holds the line as a constant,
validates the gate — one line, 1–200 code points, not only whitespace — writes
it to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`), then reads the file
back and fails if the round trip does not match the entry exactly.

## Verify locally

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
cat /tmp/out/entry.txt
```

Expected output: `wrote 108-character entry to /tmp/out/entry.txt`, and
`entry.txt` contains exactly the line quoted above.

## License

MIT — see [LICENSE](LICENSE).
