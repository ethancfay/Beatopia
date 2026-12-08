# Beatopia 🎛️

Sample discovery for new music producers. Search a Creative Commons library in plain words ("warm soul keys, sparse, around 90 BPM"), preview beat-snapped 4–16 bar windows, pull out stems, chop them in a browser editor, and export a WAV.

Built at **HackUMass XIV** (Nov 2026).

**Live demo:** https://beatopia-liart.vercel.app
**Original team repo:** https://github.com/codeArjya/Beatopia

## Team
- **Ethan Au-Yeung** ([@ethancfay](https://github.com/ethancfay)): web app and search UI (WS3), browser sample editor and audio engine (WS4)
- **Arjya Misra** ([@codeArjya](https://github.com/codeArjya)): search API, Gemini orchestration and deployment (WS2)
- **Santiago Rojas** ([@Santirv17](https://github.com/Santirv17)): audio data pipeline and stem separation (WS1)
- **Zaki Ghidihi**: pitch, presentation and marketing

## What I built
- **Search UI:** chip filters, drag-and-drop search bar, keyboard shortcuts, instant preview, stems drawer and audio import flow
- **Sample editor:** non-destructive chop, trim, reverse, pitch-shift, time-stretch and fades with full undo/redo; edits re-render in 16–55 ms with a cache
- **WAV export:** custom 44.1 kHz 16-bit stereo encoder, checked sample by sample against decoded audio
- **Gemini editing assistant (frontend):** turns text requests into batches of edits that apply as one undo step
- 43 of the 44 frontend test files

## Tech stack
Next.js · TypeScript · Tailwind · Tone.js · wavesurfer.js · Zustand · FastAPI · Supabase (pgvector) · CLAP · Demucs · Gemini API · Docker · Vultr · Vercel

## Run it locally
Start with `AGENTS.md`, then `docs/CONTRACT.md` and `docs/SETUP.md`.

```bash
cp .env.example .env    # fill in
make install            # uv sync x4 + pnpm install
make dev-api            # :8000, answers from fixtures at bootstrap
make dev-web            # :3000
```
