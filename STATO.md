# STATO — ЗИМА · Cold Cycle
Aggiornato: 26 dicembre 2026

## Fatto
- 10 capitoli giocabili, Dmitri e Nina con modelli GLB animati.
- Ciclo del tempo 23:00→23:40 con fantasma che ripete il giro precedente, 10 cassette, radio, finale segreto.
- Primi minuti / tutorial (punto 2 del piano «gioco dell'anno»).
- Capitolo II: scena forte del filobus con Nina.
- Luci che uscivano dalle stanze: cullLights con linea di vista, ombre sulle facciate, torcia fermata dal muro,
  luccichii degli oggetti non più tagliati dai muri. In attesa di conferma da Marco sull'iPhone.
- Kit RUSTENGINE (17 dic): modelli Dmitri e Nina alleggeriti (-1,5 MB, file 14,7 → 12,7 MB);
  scosse della camera più morbide; opzione SCOSSE SÌ/LIEVI/NO nel menu (NO toglie anche le vibrazioni
  e attenua i lampi); CLAUDE.md, STATO.md, CREDITI.txt.

- Grafica (26 dic): scintillii sulla neve illuminata, erbacce secche e sassi che spuntano dalla neve
  (`dressGround`, quantità per qualità), neve sollevata dal vento a filo del suolo (`updateDrift`),
  nitidezza nel post-processing (`uSharp`), memoria: texture e materiali liberati a ogni cambio capitolo.
- Tolta la scorciatoia dei 5 tocchi sul titolo che apriva tutti i capitoli (26 dic).
- Titoli di coda (26 dic): dopo il capitolo X (pulsante TITOLI DI CODA) e dal pulsante CREDITI del menu, con il tema musicale.
- Muri (26 dic): i muri tra camera e Dmitri sfumano fino a 14 unità (prima 8-10: nel cap. X il muro alto 7 restava pieno); la neve esterna non spunta più intorno agli interni.
- Luci (26 dic): la nebbia ora parte dal punto in cui si gioca (prima velava il 25-55% della scena vicino a Dmitri),
  luce di contorno fredda su Dmitri e Nina (`rimLight`), un po' più di luce ambiente nei capitoli VIII e X.
- Suggerimenti che non coprono più i dialoghi.

## In corso / prossimi passi
1. Una scena forte per ogni capitolo (I e III–X) con l'arco di Nina.
2. Finale del capitolo X che lega tutto (ciclo, cassette, radio, Nina).
3. Playtest con Marco sull'iPhone.

## Problemi aperti (da confermare su iPhone)
- La luce esce ancora dalle stanze? (ultima correzione: luccichii degli oggetti)
- Rumore del filobus, scena del capitolo II visibile, musica del tema, durata del ciclo (18 min).
