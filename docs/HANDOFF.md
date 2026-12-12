# BCB Grounds — handoff to a new Claude account

_Last updated: 10 December 2026._

This file has everything needed to carry on the BCB Grounds work in another Claude account. The full technical guide is in **`CLAUDE.md`** at the top of the repo; this file covers what that guide doesn't: the services, how to connect them, and where things stand.

---

## 1. What exists today

| Thing | Where | Notes |
|---|---|---|
| Live app | https://bcbgrounds.com | Domain and hosting are on Hostinger |
| Code | GitHub, private repo `shahinlance/bcb-app` | Branch `dev` for work, `main` is live (Hostinger auto-deploys `main`) |
| Database, sign-ins | Supabase project **bcb-app** (`wwugezaqtlkhunpbxakg`, Tokyo), free plan | Holds users, roles and all venue records |
| Invite function | Supabase Edge Function `invite-user` | Source in `supabase/functions/invite-user/` |
| Email for invites | Hostinger mailbox `shahin@bcbgrounds.com` | Set up as custom SMTP in Supabase |
| Venue data | Google Drive folder **BCB Grounds data** (ID `1z8snfRuAzhqOYhSvwsncAVd913cTGZYQ`) | One folder per venue: one Sheet + photo folders |
| Venue photos | `app/media/<venue code>/` in the repo | Served by Hostinger, not Supabase |
| Data entry form | `docs/forms/BCB-Grounds-Venue-Data-Form.xlsx` | Sent to venue representatives |

Nothing lives only in the old Claude account. All the code, the database changes and the notes are in the repo and in Supabase.

---

## 2. Set up the new Claude account (one time)

Do these in the new account, one at a time:

1. **GitHub:** connect GitHub and allow access to the private repo `shahinlance/bcb-app`.
2. **Supabase connector:** add it, and sign in with the Supabase account that owns project **bcb-app**.
3. **Google Drive connector:** add it, and sign in with the Google account that can open the **BCB Grounds data** folder.
4. **First message**: paste the starter message from section 5.

Claude Code works too: clone the repo on your computer and open the folder. It reads `CLAUDE.md` automatically.

---

## 3. Where things stand

**Done and live**
- Sign-in by invitation only, with these roles:
  - Super Admin (Shahin)
  - Visitor (Chairman and central members)
  - Admin (per venue)
  - Venue viewer (one login per venue, sees only that venue)
- Editing is limited to Shahin during the test phase.
- **Home:**
  - "Hello," and the full name.
  - Venues and Total issues counts.
  - Assets and Staff tiles.
  - All Venues cards with a small "View venue" button.
- **Venue page:** Overview, Assets, Staff and Pitch tabs. The overview shows Ground issues (repair items) → Pitch Clay → Assets → Staff.
- **Assets:** search box, a Needs repair group, then groups in sheet order. Each item has a photo carousel and all of its sheet fields.
- **Pitch Clay:** shown in CFT, with a stock bar coloured by how much is left. A national card waits for central data.
- **Staff:** Office Team and Grounds Team groups, and profiles. Experience is calculated from the joining date.
- **Issues tab:** one card per venue, each opening that venue's repair items.
- **Users & access** (Super Admin), with Invite a person:
  - Set a password (a ready-to-send welcome message appears), or email them a link.
  - Name, phone, designation, photo and venues are saved in advance.
- **Profile:** the minimal profile for non-Super-Admin users.
- **Look and sharing:** favicon, phone home-screen icon and a social share preview. The site is hidden from search engines.

**Data imported:** Chattogram only (venue 2): 36 assets, 1 Pitch Clay record, 34 staff, 92 photos.

**Users in the database:** 1 (Shahin). No one else has been invited yet.

---

## 4. Open items and decisions

1. **More venues:** import each one when Shahin says it's ready in Drive (process in `CLAUDE.md` → "Venue data import").
2. **Pitch Clay "January 2026 Quantity":** does it mean stock on 1 January, or clay received in 2026? Not decided.
3. **National Pitch Clay figures:** they come from central data, not from adding up the venues. The source is still to be provided.
4. **Issues tab:** rework it after the Chairman's feedback.
5. **Invite the Chairman and central members:** use Users & access → Invite a person.
6. **Supabase pauses** after about a week with no use (free plan); this happened on 6 December. **Done 12 Dec:** a GitHub Action (`.github/workflows/keep-supabase-awake.yml`) reads one row every 3 days. Other options if needed:
   - Upgrade to Pro (about $25/month; it never pauses, and adds daily backups and leaked-password protection).
   - Have Claude set a scheduled task that runs a tiny check every 3 days.

   If the project is paused, it can be restored from the Supabase dashboard, or by Claude with the Supabase connector. It takes a few minutes, and nothing is lost.
7. **Asset photo for item #24 (Chattogram):** to be added later.

---

## 5. Starter message for the new account

Copy and paste this as your first message:

> I'm Md. Shaheen Hossen (BCB). We're building **BCB Grounds**, live at bcbgrounds.com. The code is in my private GitHub repo `shahinlance/bcb-app`. Please attach it, then read `CLAUDE.md` and `docs/HANDOFF.md` fully before doing anything. Supabase project `wwugezaqtlkhunpbxakg` and the Google Drive folder "BCB Grounds data" are connected. Work on the `dev` branch and publish to `main` as described there. Keep replies short, and give me one step at a time when I need to do something myself. Tell me in 5 lines what you understood, then wait for my next request.

---

## 6. Safety rules

- Never paste passwords, the database password or the Supabase secret/service_role key into a chat.
- Only the Supabase **publishable** key may be in the app (`app/config.js`).
- Imports: show a summary first and wait for a yes. Update existing rows, never duplicate them, and never delete rows that are missing from a newer sheet.
