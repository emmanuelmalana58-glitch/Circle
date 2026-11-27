# Circle (Next.js + Supabase + Tailwind v4)

Private friends-only site: members share memories (photos/videos), chat, and see birthdays.
Backend is **Supabase** (Auth + Postgres + Storage). Payload CMS has been removed.

- `supabase/migrations/*.sql` - schema (profiles, memories, messages, reactions, albums + album_memories, events, polls + poll_options + poll_votes), RLS lockdown, private `media` bucket.
- Calendar events live in `events` (`status`: pending / approved / rejected). Members insert as `pending`; only the admin can approve/reject (`circle-api` actions `create_event`, `review_event`, `delete_event`; `admin-api` `reviewEvent`, `removeEvent`). Birthdays are derived from `profiles`, not stored.
- `src/lib/supabase/` - `admin.ts` (service role, server only), `server.ts` (cookie auth client), `env.ts`.
- `src/lib/session.ts` - `getProfile / getMember / getAdmin`. Every API route authorises through these.
- `src/app/(frontend)/login` - landing page (member + admin portals, join request).
- `src/app/(frontend)/page.tsx` + `circle.tsx` - member app (guests are redirected to /login).
- `src/app/(frontend)/admin` - admin dashboard (approve/decline/remove members, moderate content).
- API routes: `auth-api`, `circle-api`, `admin-api`, `chat-api`, `circle-media/[...path]`.
- Group chat: `chat-api` (GET = messages/reactions/polls/pins/presence snapshot, `?before=` pages older; POST actions `send`, `create_poll`, `edit`,
  `unsend`, `react`, `pin`, `vote`, `close_poll`, `typing`). Messages have `kind` (text/image/voice/poll), `unsent_at` tombstones, `mentions` (derived server-side by
  `parseMentions` in `src/lib/chat-shared.ts`), `client_id` (idempotent retries). Reactions are one row per (author, message, emoji). Schema: `20260105000000_group_chat.sql`.
  UI lives in `src/app/(frontend)/_chat/` (`use-chat.ts` state + polling, `group-chat.tsx`, `message-row.tsx`, `composer.tsx`, `voice.tsx`, `poll.tsx`, `mention-textarea.tsx`, `chat-preview.tsx`);
  shared UI primitives (Icon, Avatar, Modal, Lightbox) are in `ui.tsx`, shared types in `circle-types.ts`.
- Tables have RLS enabled with no policies: all data access is server-side with the service-role key.
  Never expose `SUPABASE_SERVICE_ROLE_KEY` to the browser.
- Admin accounts are created with `npm run create-admin -- <email> <password> [name]`.
