# KD Traffic CRM

Agency CRM built with Next.js 15, React 19, TypeScript, Tailwind CSS and Supabase.

## Source upload

The repository is initialized. Upload the extracted contents of the prepared `KD Traffic CRM v1.2` archive to the repository root (keep the `app`, `lib`, and `supabase` folders). Do not upload `.env` or `.env.local` files.

## Environment variables

Configure these in Vercel for Development, Preview and Production:

- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`

Use the Supabase publishable/anon key only. Never commit a service-role key.

## Local development

```bash
npm install
npm run dev
```

## Current scope

Email/password authentication, workspace creation and cloud record persistence are included. Team invitations, fine-grained role permissions, file uploads, audit history and advertising platform API integrations remain future implementation work.

The project is intended for free tiers of GitHub, Vercel and Supabase, subject to their quotas.