- Si aprono, si modificano e si salvano come gli MP3, con le stesse garanzie.
- I loro tag si chiamano "commenti Vorbis". Quelli che Tag-liatelle non conosce compaiono fra i campi personalizzati e restano identici.
- **Spazio libero**: molti FLAC contengono un po' di spazio vuoto per i tag.
  - Se le modifiche ci stanno, l'audio non si sposta di un byte ("sul posto").
  - Se non ci stanno, il file viene riscritto per intero, con l'audio identico, e Tag-liatelle lascia 8 KB di spazio libero per le volte successive.

  L'anteprima dice quale dei due casi si verifica.
- Se un FLAC ha davanti un tag ID3, messo per errore da un altro programma, Tag-liatelle lo lascia dov'è e lavora sui commenti Vorbis.

---

Prima: [[La copertina]] · Dopo: [[Modifica a gruppi]] · [[Torna all'indice|Home]]