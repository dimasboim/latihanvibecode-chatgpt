# Kasirly POS

A modern single-admin point of sale built with Next.js App Router, TypeScript, Tailwind CSS and Supabase.

## Included
- Admin sign-in (Supabase Auth)
- Product listing, add and deactivate product
- POS cart, discount, cash and static QRIS confirmation
- Sales history, dashboard and thermal receipt print
- Server-side API routes protected by admin JWT

## Local setup
1. Create a Supabase project.
2. Run `supabase/schema.sql` in Supabase SQL Editor.
3. In Supabase Authentication, create the one admin user. Disable public sign-ups in Auth settings so only the administrator account can be created.
4. Insert the admin user's auth UUID into `public.profiles`:

```sql
insert into public.profiles (id, full_name, role)
values ('YOUR_AUTH_USER_UUID', 'Administrator', 'admin');
```

5. Copy `.env.example` to `.env.local` and fill the Supabase Project URL, anon key and service-role key. Keep the service-role key secret and server-side only.
6. Run `npm install` then `npm run dev`.

Set `NEXT_PUBLIC_QRIS_IMAGE_URL` to a public URL for the merchant QRIS image if you want the QR to appear in checkout.

## Vercel
Import this GitHub repository into Vercel. Set the three Supabase environment variables from `.env.example` in Project Settings, then deploy. Subsequent pushes to `main` trigger deployments when Git integration is enabled.

## Payment note
Cash is fully recorded in the app. QRIS is a static/manual confirmation flow: the cashier verifies payment in their merchant app before confirming. No payment gateway or dynamic QRIS API is integrated.
