<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.

## What Lovable manages

Rules outside this block are the project's own. Change the pieces below in
Lovable, not by hand. With the [Lovable MCP](https://mcp.lovable.dev)
connected, `send_message` asks Lovable to do it; otherwise ask the user to
use the editor.

- **Database.** Do not add or edit `supabase/migrations/` or `drizzle/`.
  Ask Lovable to change the schema.
- **Generated files.** Do not edit a file whose header says it is automatically
  generated.
- **AI gateway.** Keep model calls on Lovable's gateway, and keep
  `LOVABLE_API_KEY` out of browser code.
- **Connectors.** Lovable provides native connectors. `list_connectors` shows
  which are enabled; `get_connector_setup_url` only returns the dashboard link. When a
  connector is enabled, calls go through the connector gateway and need
  `LOVABLE_API_KEY`. When Lovable does not provide one, users can bring their
  own key and store it in Secrets.
- **Secrets.** Lovable manages them. Do not put secret values in the repo.
<!-- LOVABLE:END -->

## Project rules

- Data access: guides, items, stats and reports are read and written from the browser with the Supabase client under RLS (`src/lib/guides.ts`); why: every protected page sits under the `ssr: false` `_authenticated` gate, and RLS (`is_active_user`, `has_role`) is the security boundary.
- Accounts: profiles and roles are only written by server functions in `src/lib/accounts.functions.ts` through the admin client after a `has_role` check; no signup trigger and public signup is disabled; why: only the administrator may create or change accounts, and an auth user without a profile has no access.
- GRE numbers, `created_by` and the activity log are set by database triggers, never by app code; why: numbering and history must not depend on the client.
- Guide validation lives in `src/lib/guide-schema.ts` (`validateGuide`) and is covered by `src/test/guide-rules.test.ts`; why: one source for required fields, including the mandatory dispatch and reception parts.
- OCR runs only in `src/lib/ocr.server.ts` via `@lovable.dev/ai-gateway` (`streamResponse`, structured output); why: the key stays on the server and results are always reviewed in the form before saving.
- UI copy is Portuguese (Mozambique spelling); colors come from tokens in `src/styles.css` (navy `primary`, `gold`); why: brand rules.
- Scanning uses the in-app live camera (`src/components/camera-capture.tsx`, `getUserMedia`) on phone and laptop, with the `capture` file input only as fallback when the camera is refused or missing; why: the client wants to scan without leaving the form on any device.
