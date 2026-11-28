# סידור עבודה – צוות האבטחה, מוזיאון ארץ ישראל

Weekly roster web app for the museum security team. Single static page (`index.html`, Hebrew RTL) backed by Supabase.

## Roles (5-digit login code, or personal link `?k=<token>`)
- **Worker** – submits weekly availability and sees only their own approved shifts.
- **Requester (Ruti)** – enters the week's staffing requests only.
- **Manager (Marina)** – everything: requests, availability, auto-schedule, manual edits, split shifts, approval, team settings, scheduling rules, A4 print sheet, personal links.

## Backend
Supabase project `magen-demo` (`sncswnpgknjxfdngbntw`), schema `roster` (not exposed to the API).
All access goes through `public.roster_*` SECURITY DEFINER functions that check the caller's token.
Schema is in the Supabase migrations `roster_schema` and `roster_config`.

## Deploy
Static – no build step. Works on Vercel or Netlify from the repo root.

## Scheduling rules (editable in the app: צוות והגדרות → כללי שיבוץ)
Weekly cap 60h, daily cap 12h, 12h rest, 5 work days default, night shift = start ≥ 20:00 (lobby closed at night),
Friday lobby until 14:00 then אחמ״שית slot, 4th consecutive Saturday free (except exempt staff),
08:00–21:00 request becomes 09:00–21:00 when another guard opens, publish Thursday 15:00.
