# CLAUDE.md — ЗИМА · Cold Cycle (versione HTML)

Gioco di Marco, studio RUSTENGINE. Crediti: «Sviluppato da RUSTENGINE».
Marco è il game director; Claude è responsabile dell'implementazione tecnica.

## Comunicazione
- Rispondi sempre in italiano.
- Marco è principiante col Terminale: quando deve fare qualcosa lui, dai passi numerati, uno per azione.
- Se Marco scrive «Rispondi prima di agire», spiega il piano e aspetta il via.
- Non dire mai che una cosa è testata se non lo è: alla fine scrivi cosa non hai potuto verificare.

## Com'è fatto
- Tutto il gioco è in `index.html` (circa 9.400 righe, ~12,7 MB). Three.js r160 da CDN (importmap jsdelivr).
- Asset incorporati in base64 nel file: modelli GLB di Dmitri (`#glbDmitri`) e Nina (`#glbNina`),
  musica (`MUSIC_B64`), tema (`THEME_B64`), icone dello zaino e dei documenti.
- I GLB sono quantizzati (normali e UV a 16 bit, KHR_mesh_quantization, letto da GLTFLoader senza decoder).
  Le POSIZIONI restano float32: il codice calcola altezza, contorno e appoggio dei piedi dalla geometria.
  Per ricomprimere: `npx @gltf-transform/cli quantize in.glb out.glb --pattern "{NORMAL,TEXCOORD_0}"`.
- Sezioni del codice (vedi il commento in testa): A Motore, B Costruttori, C Sistemi, D Capitoli, E Avvio/input/loop.
- Capitoli: oggetti `CH1`…`CH10` con `build`, `items`, `update`, `docs`, configurazione inverno.
  Gli interni stanno a X > 40.
- Sistemi principali: CLOCK/LOOP 23:00→23:40 (18 minuti reali, il capitolo ricomincia), lavagna DOMANDE,
  10 cassette con codice (aprirle tutte sblocca il finale segreto), RADIO 142.8 (scelte in `zima_radio`),
  suggerimenti una tantum (`zima_tips`), qualità ALTA/MEDIA/BASSA (`QUAL`), comfort SCOSSE SÌ/LIEVI/NO (`zima_comfort`).
- Terreno: `dressGround(C)` (erbacce e sassi istanziati, mai sopra oggetti o fuochi), `drift` neve a filo del suolo, `sparkleSnow` sulla neve.
- Luci: `cullLights()` tiene solo le luci vicine e, al chiuso, solo quelle in vista (raggio contro i muri).
- Debug da console: `window.__zima` (startChapter, scene, state, hero, setZoom, skip…).

## Le regole del repository
- Le prime 15 righe di `index.html` (head con icone, manifest, meta per iPhone) sono del repository.
  La copia di lavoro `ZIMA.html` corrisponde a tutto quello che c'è dal primo `<!--` in poi.
- Copia di riserva su claude.ai: artifact https://claude.ai/artifact/6FqN8sog4w3bQMBkhbEdU3
- Commit in italiano, push su `main`. GitHub Pages pubblica `index.html`.

## Collaudo (prima di dire «fatto»)
1. Servi Three.js in locale (`npm pack three@0.160.0` → `/tmp/package`) e intercetta le richieste a jsdelivr.
2. Playwright + Chrome headless (swiftshader), viewport iPhone 430×932.
3. Avvia ogni capitolo con `__zima.startChapter(n)`: zero errori in console, screenshot.
4. Non verificabile in headless: audio, vibrazione, prestazioni reali su iPhone, sensazione al tatto.
