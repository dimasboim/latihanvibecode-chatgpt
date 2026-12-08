# Kasirly POS

Modern single-admin point of sale built with Next.js, TypeScript, Tailwind CSS and Supabase.

## Features
- Admin sign-in with Supabase Auth
- Product and category management
- Sales cart and checkout
- Cash payments and manually confirmed static QRIS payments
- Thermal receipt printing (58mm / 80mm)
- Sales history and dashboard

## Setup
1. Copy `.env.example` to `.env.local` and configure Supabase URL, anon key and service role key.
2. Run the SQL in `supabase/schema.sql` in the Supabase SQL Editor.
3. Create one admin user in Supabase Authentication, then insert their UUID into `public.profiles` with role `admin` (see README deployment guide).
4. Run `npm install && npm run dev`.

## Deployment
Import this repository into Vercel and configure the environment variables from `.env.example`.
