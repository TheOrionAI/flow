# Flow DSL — LLM Authoring Guide

A complete, self-contained reference for generating `@retry-labs/flow` diagrams.
Paste this file (or the cheat sheet at the bottom) into a system prompt and an LLM
can author valid `.flow` diagrams without prior knowledge of the syntax.

> **This is NOT Mermaid.** The arrow operators look similar, but the structure is
> different. Follow the grammar below exactly — do not emit Mermaid syntax.

---

## 1. Mental model

A diagram is plain text split into **sections** introduced by a header line ending
in `:`. Inside a section, each item is a list entry starting with `-`. Everything is
YAML-like but parsed by a small custom parser (zero dependencies), so stick to the
forms shown here.

```
# optional comment line
title: My Diagram          # top-level scalars (before any section)
style: sleek

nodes:                     # section header
  - id: a, label: "A"      # list items
  - id: b, label: "B"

edges:
  - a -> b, label: "calls"
```

Sections, in their canonical order: `nodes:`, `edges:`, optionally `layers:`,
`steps:` (alias `story:`), and `config:`. Order is not strictly enforced, but emit
them in this order for readability.

---

## 2. Top-level scalars (before any section)

Written as `key: value` at column 0, before the first section header. Quote values
that contain spaces.

| Key            | Values                                  | Meaning                                  |
|----------------|-----------------------------------------|------------------------------------------|
| `title`        | any string                              | Diagram title.                           |
| `style`        | `sleek` (default) · `sketch` · `blueprint` · `city` | Visual theme.                |
| `layout`       | `dagre` · `force` · `radial`            | Auto-layout engine (when no x/y given).  |
| `type`         | `flow` (default) · `sequence`           | Diagram type — see §8.                    |
| `defaultLayer` | a layer id                              | Layer shown first (see §6).              |

Lines starting with `#` are comments. A leading `---` front-matter block (used in the
example library for `name`/`category`/`tags`) is optional metadata, not required for
rendering.

---

## 3. `nodes:`

Each node is `- key: value, key: value, …`. The **only required key is `id`**
(unique, no spaces — used to wire edges). Everything else has sensible defaults.

| Key                      | Default        | Notes                                                |
|--------------------------|----------------|------------------------------------------------------|
| `id`                     | — (required)   | Unique identifier. Referenced by edges.              |
| `kind`                   | `service`      | Semantic type → picks a shape + icon. See §4.        |
| `label`                  | (none)         | Display text. Quote if it has spaces.                |
| `sub`                    | (none)         | Small sub-label under the main label.                |
| `shape`                  | from `kind`    | Override the shape. See §5.                           |
| `x`, `y`, `w`, `h`       | auto / 140×70  | Position & size (numbers). Omit x/y for auto-layout. |
| `layer` / `layers: [..]` | (none)         | Layer membership (see §6).                            |
| `src` / `image`          | (none)         | Image URL for `kind: image` logo nodes.              |

**Rules for values:**
- Unquoted values may **not** contain commas or spaces (commas separate pairs).
- Use `"double quotes"` for any value with spaces or punctuation: `label: "API Gateway"`.
- `x/y/w/h` are coerced to numbers.

```
nodes:
  - id: client,  kind: actor,   label: Client
  - id: gateway, kind: gateway, label: "API Gateway", sub: "auth · rate-limit"
  - id: db,      kind: store,   label: Postgres
```

---

## 4. Node `kind` values (semantic types)

Pick the `kind` that best matches the role; it sets a default shape and icon. Full
list (from `NODE_KINDS`):

`service` · `store` · `cache` · `queue` · `actor` · `gateway` · `external` ·
`boundary` · `start` · `stop` · `decision` · `process` · `event` · `step` · `tree` ·
`image` · `function` · `worker` · `loadbalancer` · `cdn` · `auth` · `monitor` ·
`bus` · `stream` · `firewall` · `mobile`

Common picks:
- API / app servers → `service`
- Database → `store` (cylinder) · cache → `cache` · message queue → `queue`
- User / client → `actor` · API gateway → `gateway` (hexagon)
- Flowchart start/end → `start` / `stop` (pills) · branch → `decision` (diamond)
- Third-party / internet → `external` or `cdn` (cloud)

Unknown `kind` values are accepted and fall back to a default rectangle, so it is safe
to use a descriptive kind even if it is not in the list.

---

## 5. `shape` override (optional)

Set `shape:` to override the shape chosen by `kind`. Valid shapes:

`rect` · `square` · `circle` · `oval` · `diamond` · `hex` · `pill` · `cylinder` ·
`cloud` · `parallelogram` · `shield` · `tablet` · `trapezoid` · `chevron` ·
`document` · `folder` · `sticky-note` · `person` · `custom-path`

```
  - id: chk, kind: decision, shape: diamond, label: "Valid?"
```

---

## 6. `edges:`

Each edge connects two node ids with an arrow operator, plus optional attributes.

```
edges:
  - client  -> gateway, label: "HTTPS"
  - orders ..> cache,   label: "read"
```

**Arrow operators:**

| Operator | Resulting `kind` | Use for           |
|----------|------------------|-------------------|
| `->`     | `solid`          | normal call/flow  |
| `-->`    | `solid`          | (same as `->`)    |
| `..>`    | `dashed`         | async / optional  |
| `..`     | `dashed`         | dashed, no arrow  |

**Edge attributes** (comma-separated after the arrow):

| Key      | Values                                                        | Notes                          |
|----------|--------------------------------------------------------------|--------------------------------|
| `label`  | `"quoted string"`                                            | Edge label.                    |
| `kind`   | `solid` · `dashed` · `dotted` · `error` · `async` · `bidir` · `bold` · `secure` · `warm` | Overrides the arrow's implied kind. |
| `curve`  | `ortho` (default) · `bezier`                                 | Routing style.                 |
| `weight` | number                                                       | Stroke thickness (sankey-ish). |
| `layer` / `layers: [..]` | layer ids                                    | Layer membership (see §7).     |

```
edges:
  - chk  -> ok,    label: "yes"
  - chk  -> fix,   label: "no", kind: error
  - fix ..> input, label: "retry"
```

Edge ids are auto-generated (`e-<from>-<to>-<n>`). To reference edges in `steps:`,
see §7 — it is easiest to give steps node ids rather than edge ids.

---

## 7. `layers:` and `steps:` (optional, advanced)

**Layers** define named views; nodes/edges tagged with a layer appear only in that view.

```
layers:
  - id: context, label: "L1 · Context"
  - id: detail,  label: "L2 · Detail"

nodes:
  - id: a, label: A, layers: [context, detail]
  - id: b, label: B, layer: detail
```

**Steps** (alias `story:`) drive step-through narration / animation. Each step lists
the node ids (and optionally edge ids) that are active/highlighted.

```
steps:
  - title: "Request", narration: "Client calls the gateway.", nodes: [client, gateway]
  - title: "Lookup",  narration: "Service reads the cache.",  nodes: [orders, cache]
```

Omit `layers:` and `steps:` entirely for a plain static diagram.

---

## 8. Other diagram types: `type: sequence`

Setting `type:` on the first non-comment line switches parsers. The built-in default
is `flow` (everything above). One additional type ships: `sequence` (a Mermaid-
compatible subset).

```
type: sequence
title: User login

participant Client
participant Server
participant DB

User   ->>  Client: enter creds
Client ->>  Server: login(creds)
activate Server
  Server ->> DB:      SELECT user
  DB     -->> Server: row
  Server -->> Client: token
deactivate Server
Note over Server, DB: secured channel

alt valid
  Server ->> Client: 200 OK
else invalid
  Server ->> Client: 401
end
```

For everything that is boxes-and-arrows (architecture, flowcharts, pipelines), use
the default `flow` type and omit the `type:` line.

---

## 9. Complete worked examples

### Architecture (microservices request)

```
title: "Microservices request flow"
style: sleek

nodes:
  - id: client,  kind: actor,   label: Client
  - id: gateway, kind: gateway, label: "API Gateway", sub: "auth · rate-limit"
  - id: orders,  kind: service, label: Orders, sub: v1.4
  - id: cache,   kind: cache,   label: Redis
  - id: db,      kind: store,   label: Postgres

edges:
  - client  -> gateway, label: "HTTPS"
  - gateway -> orders,  label: "POST /order"
  - orders ..> cache,   label: "read"
  - orders  -> db,      label: "write"
```

### Flowchart (decision flow)

```
title: "Process flowchart"

nodes:
  - id: start, kind: start,    label: Start
  - id: input, kind: service,  label: "Collect input"
  - id: chk,   kind: decision, shape: diamond, label: "Valid?"
  - id: ok,    kind: service,  label: "Process"
  - id: fix,   kind: service,  label: "Show errors"
  - id: done,  kind: stop,     label: End

edges:
  - start -> input
  - input -> chk
  - chk   -> ok,    label: "yes"
  - chk   -> fix,   label: "no", kind: error
  - fix  ..> input, label: "retry"
  - ok    -> done
```

---

## 10. Cheat sheet (minimal prompt-ready summary)

```
Flow DSL (NOT Mermaid). Sections: nodes:, edges:, optional layers:, steps:, config:.
Top-level scalars first: title:, style: (sleek|sketch|blueprint|city), layout: (dagre|force|radial).

nodes:                              edges:
  - id: X, kind: K, label: "..."      - X -> Y, label: "..."     (-> solid, ..> dashed)
                                       - X -> Y, kind: error
kind ∈ service|store|cache|queue|actor|gateway|external|boundary|start|stop|
        decision|process|event|function|worker|loadbalancer|cdn|auth|monitor|
        bus|stream|firewall|mobile|image  (unknown kinds → plain box, OK)
shape override ∈ rect|square|circle|oval|diamond|hex|pill|cylinder|cloud|
        parallelogram|shield|tablet|trapezoid|chevron|document|folder|person
edge kind ∈ solid|dashed|dotted|error|async|bidir|bold|secure|warm
edge extras: label:"..", curve:(ortho|bezier), weight:N

Rules: only `id` is required on a node. Quote any value with spaces/commas.
Unquoted values cannot contain spaces or commas. Omit x/y for auto-layout.
For sequence diagrams use `type: sequence` (Mermaid-like) on the first line.
```

---

*This guide is generated from the parser grammar in `src/parser.js`, the node/shape
tables in `src/graph.js`, and the style/layout registries. If the DSL changes, keep
this file in sync — it is the contract LLMs author against.*
