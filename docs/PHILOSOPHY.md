# Philosophy

## The page is what the agent sees.

Most operational dashboards are dumb pipes: a polling loop, a chart library, and the assumption
that more pixels equal more insight. The artifacts in this pattern are the opposite shape. There
is a small agent on the host who already watches the system. The agent runs every minute, probes
everything that might be off, and writes a structured tick. The dashboard's only job is to render
his most recent reading like a journal page. The work was already done. The UI is listening.

The interesting consequence: the agent and the artifact are decoupled. Move the agent and the page
goes dark. Move the page and the agent keeps watching. They share a contract — the structured tick —
and that contract is the spine of the whole thing.

---

## Four layers, one direction

### Observation

A small process running close to the system. Not a worker; a *watcher*. Probes the things that
matter, structures what it finds (`measured`, `decided`, `surfaces`, `observed`), and writes a tick
to durable storage. Authority gradient: green observes, yellow proposes, red escalates with a
high-urgency notification. Never modifies what it watches.

The watcher is the source of truth for what's actually happening. Everything else reads from it.

### Rendering

The artifact's only job. Read the watcher's most recent tick, lay it out like a journal entry,
expose confidence values inline, do almost nothing else. The artifact can re-probe directly if the
watcher is asleep, but the default move is *listen, not ask*.

A good artifact is mostly markup and one composition function — the lede sentence that interprets
all of it in plain English. Everything else is glue.

### Design vision

A multimodal feedback loop on the rendering: render → screenshot → critique typography, density,
hierarchy → patch → render again. The aesthetic isn't a theme; it's the result of looking, hard.

Most dashboards look like Grafana because nobody actually *looks* at them. We will.

### Direction

The operator. The brief, the aesthetic call, the ship decision. The principle that runs through
every layer is the same: **truth over performance.** The page exposes its own confidence values.
The agent declares the surfaces it's watching. The design refuses chart junk. When something is
wrong, the page says so in the same plain sentence it uses when everything is right.

---

## What makes this different

Most "AI dashboards" don't have a real agent in the loop. They have a polling backend pretending
to be one. The pattern in this repo is the inverse: a real local agent — running on real hardware,
with real authority to escalate — produces the data, and the page is a quiet vessel for what it
sees.

That decoupling is the whole point. The page exists *because* the agent already does the watching.
Form is the argument.

---

## What this is not

- Not a turn-key starter kit. The pattern assumes you already have a watcher and a bridge.
- Not a UI framework. There is no component library to install. Two CSS files and one HTML
  template.
- Not opinionated about the watcher itself. Use any agent that produces structured ticks. Mine is
  Python; yours could be Go, Rust, a shell script, anything.

It is a *shape*. Steal the shape; build your own.
