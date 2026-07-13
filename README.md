# metafactory-cortex-renderer-pagerduty

The **cortex PagerDuty renderer**, delivered as an installable plugin bundle. The **first renderer-class bundle** in the metafactory ecosystem (the four surface adapters — web/slack/mattermost/discord — extracted first; this proves the *renderer* deletion path).

Extracted from `the-metafactory/cortex` `src/renderers/pagerduty.ts` per [ADR-0024](https://github.com/the-metafactory/cortex/blob/main/docs/adr/0024-pluggable-surface-adapters.md) (cortex#1894, epic #1784 S12b). cortex declares this bundle as an `arc-manifest.yaml` dependency; `arc upgrade cortex` installs it and the plugin loader loads it as a **first-party renderer** — even with `system.plugins.external` off — because cortex's own PR-reviewed `arc-manifest.yaml` declares this exact repo name (matching the `metafactory-cortex-renderer-<name>` naming standard), an un-spoofable property no bundle can self-grant.

Naming: [component repo-naming standard](https://github.com/the-metafactory/compass/blob/main/standards/component-repo-naming.md).

## What it does

Forwards bus envelopes matching its `subscribe` patterns to PagerDuty's [events-v2 API](https://developer.pagerduty.com/docs/ZG9jOjExMDI5NTg0-events-api-v2-overview). Per the G-1111 §4.6 fail-safe rule, PagerDuty is one of the two distinct renderer platform classes covering `local.{principal}.system.>` so an operational alert reliably pages even if the dashboard is the thing that broke.

Zero npm dependencies — it uses the platform `fetch`. Its one config secret is `routingKey` (the PagerDuty integration key), which is used in the outgoing payload but never echoed into any log or thrown error.

### Config

```yaml
renderers:
  - kind: pagerduty
    routingKey: ${PAGERDUTY_ROUTING_KEY}
    subscribe:
      - "local.{principal}.system.adapter.degraded"
      - "local.{principal}.system.process.crashed"
      - "local.{principal}.system.subscription.dropped"
```

## Trust model (ADR-0024 D4)

A renderer bundle runs **in-process with full daemon authority** and its config holds a live secret. There is **no carve-out** — all four D4 mitigations apply (org-trust gate, first-party allowlist, SDK-version gate, entry-path containment). `routingKey` MUST never print in logs/errors.

## Development

```bash
bun install          # runs sync:sdk on postinstall
bun run sync:sdk     # fetch the pinned surface-sdk .d.ts (.cortex-sdk-ref)
bunx tsc --noEmit
bun test
```

The plugin SDK contract (`@the-metafactory/cortex/surface-sdk`) is machine-synced from a pinned cortex ref (`.cortex-sdk-ref`) into a gitignored `sdk/` dir — never hand-vendored. See `scripts/sync-surface-sdk.ts`.
