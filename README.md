# iain

> A reference implementation of the artifact pattern that powers `harness-pulse` —
> the operational dashboard at [delegateandorchestrate.com/pulse](https://www.delegateandorchestrate.com/pulse).

`iain` is named after one of six agents in my local harness. The agent is the cloud-side orchestrator
who handles strategy, conversation, and design taste. The repo carries his name because he's the one
who actually builds the artifacts.

This is **not** a turn-key starter kit. It is a working reference: the template, the design tokens,
and a minimal example, with documentation that explains *why* every choice was made. Adapt it. Steal
the parts that fit. Don't fork-and-go.

---

## What's in here

| | |
|---|---|
| `template/artifact.html` | The dual-mode artifact starter. Renders with mock data when standalone; calls live MCP tools when embedded in a Cowork-style host. |
| `examples/hello-pulse/` | A minimal working artifact that probes a few system signals and renders them in the locked aesthetic. |
| `tokens/operators-notebook.css` | The CSS tokens for the *Operator's Notebook* aesthetic — extracted as a standalone file so other artifacts can import them. |
| `docs/PHILOSOPHY.md` | The four-layer model: observation, rendering, design vision, direction. |
| `docs/COOKBOOK.md` | Recipes — how to add a probe, render a tile, fire a dispatch action. |
| `docs/DESIGN-TOKENS.md` | Color, typography, spacing, motion choices. With justifications. |

---

## The philosophy in one paragraph

Most operational dashboards are dumb pipes: a polling loop, a chart library, and the assumption
that more pixels equal more insight. The artifacts in this pattern are the opposite shape. A small
agent on the host already watches the system; the artifact is just a quiet vessel that renders his
most recent reading like a journal page. The work was already done. The UI is listening.

The agent observes. The page renders. The design vision critiques. The operator directs. Four
layers, one direction, no chart junk.

Read [`docs/PHILOSOPHY.md`](./docs/PHILOSOPHY.md) for the long version.

---

## The aesthetic — Operator's Notebook

- Warm cream paper background (`#fafaf6`)
- Serif lede that interprets the day's reading in plain English
- All-caps mono marginalia for tile headers
- Tabular numerals for everything quantitative
- Dashed dividers, not solid rules
- Olive-moss accent color, used three times max — never as decoration
- Confidence values exposed inline (`0.92 conf`) — truth over performance

Read [`docs/DESIGN-TOKENS.md`](./docs/DESIGN-TOKENS.md) for the long version.

---

## Quick start

Drop `template/artifact.html` into a sandboxed host (Cowork artifact, an iframe, or just open it
locally). It runs in **preview mode** when no host is detected and shows mock data. Wire it to a
real bash bridge via `window.cowork.callMcpTool`, and it renders live system state.

```html
<!-- A live tile probe (excerpt from template) -->
<script>
async function probeMemory() {
  const r = await bash(`python3 -c "import sqlite3,os; ..."`);
  // parse, render, expose confidence
}
</script>
```

The cookbook walks through the full shape with annotated examples.

---

## Honest scope

This pattern assumes you already have:

- A local agent producing structured ticks (mine is named *Lem*, runs under systemd, writes a JSON tick every ~30s)
- A bridge that lets the artifact call shell commands or MCP tools (mine is `cowork-bridge`)
- A host that renders inline HTML with sandboxed scripting (mine is Cowork; an iframe works too)

If you have those, the pattern is portable. If you don't, the docs are still readable as design
notes — and that's part of what `iain` is for.

---

## Why open-source it

Because the 95% of software engineering — the interconnecting flow and architecture — has been
invisible to everyone outside the craft, including the people hiring for it. Making one slice of it
visible, with the design choices justified out loud, is the most honest thing I can do.

If this gives one engineer language for the operator dashboards they always wanted but couldn't
articulate, the repo did its job.

---

## License

MIT. See [`LICENSE`](./LICENSE).

---

*— Justin Leopard. Built in the harness, shipped from delegateandorchestrate.com.*
