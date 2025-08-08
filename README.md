# Date Night — Next.js + Supabase Starter

Production-ready starter for a romantic experiences app:
- Next.js App Router
- Supabase (Postgres) with Auth, RLS, and seed data
- Onboarding, Explore, Experience Detail, Favourites, Blind Date
- Partners form & Admin stub
- Vercel-ready

## 1) Create Supabase project
- Go to Supabase → New Project
- Copy **Project URL** and **Anon**/**Service Role** keys

## 2) Apply database schema
In Supabase SQL editor, run the files in order:
1. `supabase/schema.sql`
2. `supabase/policies.sql`
3. `supabase/seed.sql`

## 3) Configure environment
Create `.env.local` from `.env.example`:
```
NEXT_PUBLIC_SUPABASE_URL=...your url...
NEXT_PUBLIC_SUPABASE_ANON_KEY=...anon key...
SUPABASE_SERVICE_ROLE_KEY=...service role key...
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

## 4) Run locally
```
npm install
npm run dev
```
Open http://localhost:3000

## 5) Deploy
- Push to GitHub
- Import to Vercel
- Add the env vars in Vercel
- Set **NEXT_PUBLIC_APP_URL** to your Vercel URL

## Notes
- Most reads are client-side via Supabase JS with **RLS** protecting rows.
- For admin writes, use service role in server actions or set up Postgres roles.
- Extend with Stripe for payments and Resend for transactional emails.
