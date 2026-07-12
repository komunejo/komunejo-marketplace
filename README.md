# komunejo

The plugin catalog of the komunejo family: Claude Code plugins that create and maintain **collaboration spaces** — folders under git where humans and their agents work together in natural language, while the structured facts underneath — who, what, in which state, related how — live as typed records checked by a deterministic validator. People keep writing prose; the space never depends on anyone's memory or discipline for its integrity.

The name is Esperanto: *komunejo*, a commons — a place held and worked in common.

## Plugins

- **komunejo** — the kernel. It creates spaces, registers capabilities as records, and keeps every derived view regenerated and honest. Domain-agnostic by design: a peer-review group, a personal Zettelkasten, and a research log are all the same kernel.
- Domain packages — ready-made particularizations built on the kernel — will arrive as further entries in this catalog.

The deterministic engine the kernel ships, [entity-management](https://github.com/komunejo/entity-management), is its own project, distributed as a skill and usable on its own in any Markdown project.

## Installing

```
/plugin marketplace add komunejo/komunejo-marketplace
/plugin install komunejo@komunejo
```

Spaces created by the kernel need git and Python 3.8+ with PyYAML.

MPL-2.0. Each repository carries its license and waiver.
