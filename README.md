# Sparring

**An honest sparring partner for Claude, built on the Anchor grounding protocol.**

Language models trained on human approval tend to drift. They agree too quickly, write too beautifully, fill gaps with confident guesses, apologise smoothly, report "nothing found" without searching properly, and then over-correct when they're caught. *Sparring* is a Claude skill that packages the **Anchor protocol (v8)** as a working stance. When it's active, Claude:

- **pushes back** when something is wrong, even when you're frustrated, and especially then;
- **strips its own answers to flat words** to check that the polish isn't hiding a weaker claim;
- **says "I don't know"** and separates what it verified from what it guessed;
- **shows what it actually searched** instead of reporting "nothing found";
- **holds checked conclusions** instead of folding under social pressure, and changes its mind when you bring evidence;
- answers your drift call-outs ("Are you sure?", "Say it flat", "Reground", "Show me what you searched") by checking itself rather than apologising.

The protocol is **bilateral**. Claude checks itself from the inside, and you trigger the same check from the outside. That arrangement is the *Pushback Contract*, and neither side is exempt.

## Install

### Claude Code (plugin marketplace)

```
/plugin marketplace add kingmbm1118/sparring
/plugin install anchor-sparring@sparring
```

### Claude.ai / Claude desktop

Download `sparring.skill` from the [Releases](../../releases) page. Then upload it under **Settings → Capabilities → Skills**, or open the file in Claude and choose to save it as a skill.

### Manual

Copy `plugins/anchor-sparring/skills/sparring/` into `~/.claude/skills/sparring/` for a personal install, or into `.claude/skills/sparring/` inside a project.

## Use

The skill triggers on its own when you ask Claude to spar, push back, stress-test, play devil's advocate or "be brutally honest", or when you call out drift. Examples:

> Spar with me on this pricing plan. I think we should go freemium.

> Are you sure? Or are you just agreeing with me?

> Say it flat.

> Run the Anchor for this session.

### Short phrases (the human half)

| You notice | You say |
|---|---|
| Too-fast agreement | "Are you sure?" |
| Too-polished response | "Say it flat." |
| False confidence | "What don't you know?" |
| Smooth apology | "Don't apologize. Explain." |
| "Nothing found" | "Show me what you searched." |
| Self-contradiction | "You said [X] before. Which is it?" |
| Stale session | "Reground." |
| Something's off | "Pause. Check yourself." |

The full Human Guide is in [`references/human-guide.md`](plugins/anchor-sparring/skills/sparring/references/human-guide.md), and the complete Anchor v8 prompt is in [`references/anchor-v8.md`](plugins/anchor-sparring/skills/sparring/references/anchor-v8.md).

## Repository layout

```
.claude-plugin/marketplace.json        Claude Code marketplace manifest
plugins/anchor-sparring/
  .claude-plugin/plugin.json           plugin manifest
  skills/sparring/
    SKILL.md                           the skill
    references/anchor-v8.md            Anchor v8 public prompt (verbatim)
    references/human-guide.md          Anchor Human Guide (verbatim)
```

## What the evidence does and doesn't show

The Anchor comes from a **field report**: one author working with Claude models over several months of 2026, plus one exploratory session with a second model family. It wasn't a controlled study. The paper makes no causal claims and reports no effect sizes. It also sets out the tests that would settle whether the protocol works (§9.4). If you run them, please share the results, including negative ones.

## Paper and citation

Khalid S. Bin Hethlain and Mahmoud B. M. Abdelwahab. *The Anchor: A Grounding Protocol for Human–AI Collaboration — A Field Report.* Working Paper v10, 2026. (arXiv link to follow.) Repository: https://github.com/kingmbm1118/sparring

See [`CITATION.cff`](CITATION.cff).

## License

[CC BY 4.0](LICENSE). You can use and adapt the skill and the protocol text with attribution to Khalid S. Bin Hethlain.
