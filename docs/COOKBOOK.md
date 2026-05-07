# Cookbook

Recipes for building artifacts in the `iain` pattern. Read alongside
[`PHILOSOPHY.md`](./PHILOSOPHY.md) and the working example at
[`examples/hello-pulse/`](../examples/hello-pulse/).

---

## Probe a service

Two paths: read your watcher's tick log, or probe the service directly.

**Reading the watcher's tick (preferred):** the watcher already did the work. Just parse.

```js
async function probeService() {
  const r = await bash(`tail -1 ~/.your-agent/log/tick.log | jq -r '.observed.your_service'`);
  return parseServiceLine(r.stdout.trim());
}
```

**Direct probe (when the watcher hasn't ticked recently):**

```js
async function probeService() {
  const r = await bash(`curl -s -m 3 http://localhost:PORT/health`);
  return r.exit_code === 0 ? JSON.parse(r.stdout) : { error: r.stderr };
}
```

Cache aggressively. The artifact reloads on user action; nothing should re-probe more than once
per page load.

---

## Render a tile

Every tile has the same shape: status dot, label, confidence, kv body, optional note, optional
actions.

```js
setTile("tile-id", statusClass /* "green"|"amber"|"red" */, `
  <div class="on-kv">
    <span class="k">label</span><span class="v">value</span>
  </div>
  <div class="on-note">optional context</div>
`, confidenceFloat /* 0.0–1.0 */);
```

The `setTile` helper from the template handles the dot color, body innerHTML, and confidence
display. Replace it if you want different rendering, but keep the contract.

---

## Compose the lede

The lede is the single most important element. It's the difference between a dashboard and a
document. Write it as if narrating the day's reading to yourself in two sentences.

```js
function composeLede(facts) {
  const parts = [];
  parts.push(`${weekday} ${tod}.`);                    // anchor in time
  parts.push(`Lem is on his ${cycle}th cycle.`);       // anchor in agent
  if (everyService === ok) parts.push(`Steady.`);      // describe state
  else parts.push(`<em>${unhealthyName}</em> is sour.`);
  if (firstMove) parts.push(`<strong>First move:</strong> ${firstMove}.`);  // prescribe
  return parts.join(" ");
}
```

Three rules for the lede:

1. **Always anchor in time and agent.** "Wednesday afternoon. Lem is on his 17th cycle." Without
   anchors the sentence floats.
2. **Describe state honestly.** If the system is mostly healthy, say so. Don't manufacture urgency
   for engagement.
3. **Prescribe when there's a clear first move.** "First move: rotate the expired anthropic key."
   Drop the prescription when everything's green; don't leave a hollow phrase.

---

## Fire a dispatch action

For amber/red conditions where there's a clear remedy, render an inline button.

```js
const actions = status === "amber"
  ? `<div class="on-actions">
       <button class="on-action-btn"
               data-cmd="$HOME/bin/your-fix-command"
               data-label="running…"
               onclick="dispatchAction(this)">Fix it ↗</button>
     </div>`
  : "";
```

The `dispatchAction` helper handles state (idle → running → success/fail → reset). Sync commands
under a few seconds work cleanly. For longer-running dispatches, queue the command async and poll
status separately — see the `harness-pulse` v0.5 spec when it lands.

**Don't auto-fire anything.** User intent is the only trigger that matters.

**Don't expose credentials in `data-cmd`.** Source them from `~/.your_env` or a config file inside
the command itself: `data-cmd=". ~/.your_env; the-actual-command"`.

---

## Detect preview vs live

Single line, top of the script:

```js
const PREVIEW = !(window.cowork && typeof window.cowork.callMcpTool === "function");
```

In PREVIEW mode every probe falls through to mock data. This lets you iterate on layout, copy,
and aesthetic without running the watcher. You can also share the artifact as a static demo by
serving it from any HTTP server.

In LIVE mode probes call real MCP tools. The host (Cowork, an iframe, or your own embedding) must
expose `window.cowork.callMcpTool(name, args)`.

Adjust the right-hand side of the detection if your host uses a different global.

---

## Add a confidence value

Every consequential reading should expose its own confidence. Computing it is more art than
science, but two heuristics work most of the time:

- **Probe certainty.** If the probe succeeded cleanly: 0.90+. If it timed out or returned partial
  data: 0.65–0.80. If it errored but recovered with a fallback: 0.40–0.60.
- **Domain heuristic.** Apply your own knowledge. *"Memory at 5MB, 553 entries, write rate normal:
  0.92."* *"Memory at 105MB, 4 tombstones, write rate spiked: 0.74."*

Expose it inline: `<b>${conf.toFixed(2)}</b> conf`. Two decimal places, no percent sign. Tabular
numerals.

---

## What to skip

- **Charts.** Almost always wrong for operational artifacts. A sparkline can be useful occasionally;
  bar charts and line charts are usually noise.
- **Realtime updates.** The page reloads on user action. The watcher writes its tick on its own
  schedule. Don't add WebSocket subscriptions for "live" data — that's overengineering an artifact
  that should be quiet.
- **Dependency injection frameworks.** This is a single-file HTML artifact. Two CSS files and one
  HTML template. If you reach for npm, you're in the wrong shape.
