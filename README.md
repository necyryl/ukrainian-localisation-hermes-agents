# Ukrainian Localisation Hermes Agents

Ukrainian localisation for Hermes / Multitasker agent interfaces.

This repository contains the Ukrainian static-message catalog for the Hermes
CLI / gateway layer and the Ukrainian translation module for the Hermes web UI.
Use it to add or restore Ukrainian-language messages in an existing Hermes or
Multitasker checkout.

## Contents

- `locales/uk.yaml` - Ukrainian YAML catalog for static Hermes messages:
  approvals, slash-command replies, gateway status, sessions, voice, topics,
  usage, and related agent messages.
- `web/src/i18n/uk.ts` - Ukrainian TypeScript translation module for the web UI:
  navigation, sessions, analytics, models, logs, cron, profiles, plugins,
  skills, config, OAuth, achievements, and Kanban text.

## Install

Clone this repository next to, or inside, your Hermes / Multitasker checkout:

```bash
git clone https://github.com/necyryl/ukrainian-localisation-hermes-agents.git
```

From the root of your Hermes / Multitasker checkout, copy the files:

```bash
cp ../ukrainian-localisation-hermes-agents/locales/uk.yaml locales/uk.yaml
cp ../ukrainian-localisation-hermes-agents/web/src/i18n/uk.ts web/src/i18n/uk.ts
```

If you cloned this repository inside the checkout, use:

```bash
cp ukrainian-localisation-hermes-agents/locales/uk.yaml locales/uk.yaml
cp ukrainian-localisation-hermes-agents/web/src/i18n/uk.ts web/src/i18n/uk.ts
```

## Register Ukrainian

Recent Multitasker builds already register Ukrainian. If your checkout does not,
add:

- `uk` to the Python i18n supported-language list.
- `uk` to the web UI `Locale` union.
- `import { uk } from "./uk";` in the web UI i18n context.
- `uk` to the web UI translation map.
- `uk: { name: "Українська" }` to the web UI locale metadata.

## Enable Ukrainian

For CLI / gateway messages, set:

```bash
HERMES_LANGUAGE=uk
```

or add this to `config.yaml`:

```yaml
display:
  language: uk
```

For the web UI, rebuild the frontend and choose `Українська` in the language
switcher.

## Verify

From your Hermes / Multitasker checkout:

```bash
python - <<'PY'
from agent.i18n import t
print(t("gateway.no_active_goal", lang="uk"))
PY
```

For the web UI, run the project's TypeScript or frontend build command and
confirm that `Українська` appears in the language switcher.

## Name

Canonical name: **Ukrainian Localisation Hermes Agents**.

Repository slug: `ukrainian-localisation-hermes-agents`.

## Source

The localisation files were taken from the Ukrainian localisation in
`necyryl/multitasker`.
