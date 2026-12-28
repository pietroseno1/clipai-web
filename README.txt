CLIPAI WEB - PROTOTIPO FRONTEND

Carica index.html, style.css e script.js nella root del repository GitHub.
Vercel: importa il repository; Framework Preset = Other; Build Command vuoto; Output Directory = . (oppure lascia rilevare il sito statico). Poi Deploy.

IMPORTANTE: questo è solo il frontend. Non scarica video da link e non genera clip AI. Per quello serve un backend/worker video separato; Vercel static hosting da solo non esegue Whisper/FFmpeg. Usa solo video che hai diritto di elaborare.
