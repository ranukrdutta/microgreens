# NanoERa Microgreens — Phase 2 marketplace
React + Vite + TypeScript + Supabase (database, auth, storage). Deploys to Netlify.

## What it does
Customers: browse approved products, search/filter by variety, city or pincode, build an enquiry basket and send it (stored in the database, visible to the sellers involved and to admins). No payments are taken.
Sellers: register, add FSSAI number, set delivery areas, add products with photos, submit for approval, see enquiries.
Admins: verify/reject sellers, approve/reject products, verify lab reports, manage enquiry status.
Public pages: Home, Shop, Growers (verified only), Nutrition Lab. Netlify Forms are not used.

## Setup (about 20 minutes, free tiers are enough to start)
1. Create a free project at supabase.com.
2. SQL Editor → paste `supabase/migrations/001_schema.sql` → Run. (Creates tables, row-level security, triggers, the `product-photos` storage bucket.)
3. Authentication → Providers → Email enabled. Authentication → URL Configuration: set Site URL to your Netlify address and add it under Redirect URLs. Optional: turn off "Confirm email" while testing.
4. Project Settings → API: copy the Project URL and the **anon public** key. Never use or share the service_role key.
5. Copy `.env.example` to `.env` and fill both values. Run `npm install` then `npm run dev`.
6. Sign up on the site, then in SQL Editor run: `update public.profiles set role='admin' where id='<your user id from Authentication → Users>';` Admin is never assignable from the website.
7. Add contact details in `src/data.ts` (CONTACT). The footer shows them only when filled in.

## Photographs
Put .jpg files in `public/images/` using the names in `public/images/PHOTOS-NEEDED.txt` (hero, ten varieties, five farm-to-table steps). If a file is missing the site shows a plain text tile, not an illustration; only `hero` and `grow` have a Pexels fallback (photo IDs 31113012 and 9822752: check their licence at pexels.com/photo/ID). Seller product photos are uploaded to Supabase Storage.

## Deploy (GitHub + Netlify)
1. Upload this folder to a GitHub repository (do not upload `.env` or `node_modules`).
2. Netlify → Add new site → Import from GitHub. Build settings come from `netlify.toml`.
3. Site configuration → Environment variables: add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`, then redeploy.
4. Custom domain: Domain management → Add a domain, then follow Netlify's DNS steps.

## Post-deploy checklist (needs your Supabase project)
Sign up as customer, seller and (promoted) admin → seller registers with a 14-digit FSSAI number → admin verifies → seller adds delivery area and a product → submits → admin approves → product appears in Shop → customer sends enquiry → seller and admin see it → seller edits an approved product and it returns to "pending".

## Tests
`npm run build` (type-check + build). `pip install pgserver && python tests/rls_test.py` applies the migration on a local Postgres with Supabase stubs and checks the security rules.
