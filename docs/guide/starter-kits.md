# Starter Kits

FlowForm provides official starter kits for popular frontend frameworks. All kits share the same rendering contract: fetch the schema, render fields, submit values.

## React + Vite

**Package:** `@flowformhq/starter-kit-react` · **Source:** [`starter-kits/react`](https://github.com/Flowformhq/starter-kits/tree/main/react)

```bash
npx degit Flowformhq/starter-kits/react my-flowform-app
cd my-flowform-app && npm install
cp .env.example .env   # set VITE_FLOWFORM_URL
npm run dev
```

Exports `FlowFormClient`, `useFlowForm`, `FieldRenderer` and a router-free `FlowFormForm` component for use in your own app. [Details](./react-starter-kit.md)

## Vue 3 + Vite

**Package:** `@flowformhq/vue-starter` · **Source:** [`starter-kits/vue`](https://github.com/Flowformhq/starter-kits/tree/main/vue)

```bash
npx degit Flowformhq/starter-kits/vue my-flowform-app
cd my-flowform-app && npm install
cp .env.example .env   # set VITE_FLOWFORM_URL
npm run dev
```

Same client and rendering contract as the React kit, with a `useFlowForm` composable and a `FlowFormForm` component. [Details](./vue-starter-kit.md)

## Laravel Livewire

**Package:** `flowformhq/livewire-starter` · **Source:** [`starter-kits/livewire`](https://github.com/Flowformhq/starter-kits/tree/main/livewire)

```bash
composer require flowformhq/livewire-starter
```

```ini
FLOWFORM_URL=https://forms.example.com
FLOWFORM_TOKEN=   # optional, server-side only
```

```blade
<livewire:flowform-form form-uuid="your-form-uuid" />
```

Server-rendered with no JavaScript build step. Works with Livewire 3 and 4. [Details](./livewire-starter-kit.md)

::: info Publishing
The npm and Packagist packages are not published yet. Until they are, use the kits from the repository (`degit`, plus a Composer `path` repository for Livewire; see [Livewire](./livewire-starter-kit.md)).
:::

## Tokens

The browser kits (React, Vue) use **no API token**. Anything in a `VITE_` variable ships to the browser. Without a token, the kits use the guest routes `/api/v1/public/submissions/*`, which only reach unowned draft submissions. Server-side code (Livewire, or the TypeScript client running in Node) can pass a token. The kits then use `/api/v1/submissions/*`, which needs the `submissions:read` and `submissions:write` abilities.

## Shared rendering contract

| Aspect | Without a token (browser) | With a token (server) |
|---|---|---|
| Schema fetch | `GET /forms/{uuid}/schema` | same |
| Endpoint mode | `POST /f/{slug}` | same |
| Create submission | `POST /public/submissions` | `POST /submissions` |
| Store values | `POST /public/submissions/{uuid}/values` | `POST /submissions/{uuid}/values` |
| Step navigation | `POST /public/submissions/{uuid}/advance` · `/retreat` | `/submissions/{uuid}/advance` · `/retreat` |
| Conditions | `GET /public/submissions/{uuid}/conditions` | `GET /submissions/{uuid}/conditions` |
| Completion | `PATCH /public/submissions/{uuid}` `{ "status": "completed" }` | `PATCH /submissions/{uuid}` |

All paths are under `/api/v1`.

### Supported field types

All kits render these `field_type.component` values:

| Component | Element |
|---|---|
| `text-input` | `<input type="text">` |
| `email-input` | `<input type="email">` |
| `number-input` | `<input type="number">` |
| `textarea-input` | `<textarea>` |
| `select-input` | `<select>` with options |
| `checkbox-input` | `<input type="checkbox">` |
| `radio-input` | Radio group |
| `date-input` | `<input type="date">` |
| `file-input` | `<input type="file">` |
| `heading-display` | `<h3>` (display only) |
| `paragraph-display` | `<p>` (display only) |

Unknown components fall through to a plain text input.

## Coming soon

- **Inertia.js** starter kit (weeks 10–14)
- **Angular** starter kit (weeks 10–14)
