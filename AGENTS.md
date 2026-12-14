# AGENTS.md — Fertility Tracker (Metodo Sintotermico CAMEN / Roetzer)

## Panoramica Progetto
PWA React/TypeScript per il monitoraggio della fertilità secondo il **Metodo Sintotermico CAMEN / Roetzer**, con grafico BBT interattivo, matrice sintotermica, export PDF vettoriale A4 e analisi AI tramite Google Gemini.

- **Stack Frontend**: React 18, TypeScript, Vite 6, Tailwind CSS, Chart.js, jsPDF, Lucide React.
- **Backend / Database**: Supabase (`eastdfvddeawufnpxxbs.supabase.co`, condiviso con `gravidanza-ceci`) con tabelle `cycles`, `daily_entries`, `keep_alive` e RLS per utente (`auth.uid() = user_id`).
- **CI / Keep-Alive**:
  - `.github/workflows/keep-alive.yml`: ping ogni 2 giorni a Supabase (`keep_alive`) per evitare la sospensione automatica del Free Tier dopo 7 giorni di inattività.
  - `.github/workflows/keep-repo-active.yml`: commit vuoto mensile con `[skip ci]` per evitare che GitHub disabiliti i workflow schedulati dopo 60 giorni di inattività del repository.
- **Deploy**: Vercel (`vercel.json` con `ignoreCommand` che salta i build sui commit `[skip ci]`).

## Regole Operative
- **Aggiornamento obbligatorio**: dopo ogni modifica rilevante, aggiornare `Stato Corrente & Passaggio di Consegne` qui sotto e registrare la sessione in `WORKLOG.md`.
- **Database condiviso**: l'istanza Supabase `eastdfvddeawufnpxxbs` serve anche `gravidanza-ceci`; verificare sempre che `keep_alive` e le policy RLS restino integre.
- **Grant espliciti**: qualsiasi nuova tabella creata in `public` (post 30/10/2026) deve includere esplicitamente `GRANT ... TO anon/authenticated/service_role` in `supabase-schema.sql`.

## Stato Corrente & Passaggio di Consegne (Ultimo Aggiornamento: 14/12/2026)
- **Completato:**
  - Verificato stato Supabase (`eastdfvddeawufnpxxbs`): progetto attivo (non in pausa), `keep_alive`, `cycles`, `daily_entries` e `pregnancy_checklist` rispondono `HTTP 200`.
  - Aggiunto `.github/workflows/keep-repo-active.yml` (commit vuoto mensile `[skip ci]`) per azzerare il timer di inattività GitHub di 60 giorni.
  - Configurato `ignoreCommand` in `vercel.json` per ignorare i build Vercel sui commit `[skip ci]`.
  - Aggiornato `supabase-schema.sql` con `GRANT` espliciti Data API (policy Supabase post 30/10/2026) e `SET search_path = public` su `handle_updated_at()`.
- **In Sospeso / Bug Noti:**
  - `Fertility tracker V21.html` presente localmente come file non tracciato (legacy).
- **Prossimo Passo Immediato:** Verificare l'esito su GitHub Actions della prima esecuzione di `Keep Repository Active` e del prossimo ping programmato di `Keep Supabase Alive`.
