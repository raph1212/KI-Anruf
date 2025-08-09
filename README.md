# KI-Anrufservice PRO

## Was ist neu?
- **Admin-Dashboard** (Bestellungen, Anrufe, Refund, Auflegen)
- **Tier-Preise**: 5/10/20 Minuten (Stripe Price IDs)
- **Dauerbegrenzung**: Auto-Auflegen via Vercel Cron (`/api/admin/cron`)
- **Postgres (Prisma)** – ideal mit **Supabase**
- **Blocklist** & Einwilligungsnachweis-Upload

## Schnellstart (lokal)
1. `cp .env.example .env` und Variablen setzen.
2. Postgres bereitstellen (z. B. Supabase) und `DATABASE_URL` setzen.
3. `npm i`
4. `npx prisma migrate dev --name init`
5. `npm run dev` (`http://localhost:3000`)

## Deploy (Vercel)
- Repo importieren → ENV Variablen in Vercel setzen.
- Stripe Webhook: `https://DEINE-DOMAIN/api/webhook` (Event: `checkout.session.completed`).
- **Vercel Cron** (Settings → Cron Jobs): `*/1 * * * *` → GET `https://DEINE-DOMAIN/api/admin/cron`
- Admin Passwort: `ADMIN_PASSWORD` setzen.
- Fertig.

## Benötigte Accounts
- **Stripe**: Produkte/Prices für 5m/10m/20m anlegen → `STRIPE_PRICE_ID_*` in ENV setzen.
- **Twilio**: Programmable Voice + Rufnummer kaufen → `TWILIO_*` in ENV setzen.
- **Supabase** (oder eigener Postgres): Connection string → `DATABASE_URL`
- **S3/R2**: Bucket + Keys → Uploads

## Rechtliches (sehr wichtig)
- Ausschließlich mit **ausdrücklicher Einwilligung** der betroffenen Stimme.
- Upload eines **Einwilligungsnachweises** wird unterstützt (optional, aber empfohlen).
- Melde-/Takedown-Mechanismus in AGB dokumentieren.
- Missbrauch (Stalking/Täuschung) ist verboten – konsequent sperren (Blocklist).

## Admin Login
- `/admin/login` mit `ADMIN_PASSWORD`.
- Übersicht unter `/admin`.

## Wie wird die Gesprächsdauer begrenzt?
- Beim Start wird `endAt` berechnet.
- **Vercel Cron** ruft minütlich `/api/admin/cron` auf → überfällige Calls werden per Twilio beendet.

## Realtime-Dialog (Roadmap)
- Twilio Media Streams + Realtime ASR/LLM/TTS (separater WS-Server). Dieses Repo liefert Platzhalter (TwiML Demo).
