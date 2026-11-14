La scheda ha quattro gruppi. **Base** è sempre aperto; gli altri si aprono con un clic, e si aprono da soli se contengono modifiche non salvate.

| Campo | MP3 (ID3) | FLAC (Vorbis) | Nei FLAC si legge anche |
|---|---|---|---|
| **Base** | | | |
| Titolo | TIT2 | TITLE | |
| Artista | TPE1 | ARTIST | |
| Album | TALB | ALBUM | |
| Anno | TYER (v2.3), TDRC (v2.4) | DATE | YEAR |
| Genere | TCON | GENRE | |
| Traccia (numero di totale) | TRCK | TRACKNUMBER e TRACKTOTAL | TOTALTRACKS, "3/12" |
| Disco (numero di totale) | TPOS | DISCNUMBER e DISCTOTAL | TOTALDISCS, "1/2" |
| **Crediti** | | | |
| Artista dell'album | TPE2 | ALBUMARTIST | ALBUM ARTIST |
| Compositore | TCOM | COMPOSER | |
| Paroliere | TEXT | LYRICIST | |
| Direttore | TPE3 | CONDUCTOR | |
| Remixer | TPE4 | REMIXER | |
| Sottotitolo | TIT3 | SUBTITLE | |
| Raggruppamento | TIT1 | GROUPING | |
| Lingua | TLAN | LANGUAGE | |
| Testo del brano | USLT | LYRICS | UNSYNCEDLYRICS |
| **Edizione e diritti** | | | |
| Copyright © | TCOP | COPYRIGHT | |
| Copyright della registrazione ℗ | TPRO (v2.4), TXXX:PRODUCTION_COPYRIGHT (v2.3) | PRODUCTION_COPYRIGHT | |
| Editore o etichetta | TPUB | ORGANIZATION | LABEL, PUBLISHER |
| Numero di catalogo | TXXX:CATALOGNUMBER | CATALOGNUMBER | |
| Codice a barre (UPC/EAN) | TXXX:BARCODE | BARCODE | UPC, EAN |
| Codice ISRC | TSRC | ISRC | |
| Licenza (il nome) | TXXX:LICENSE | LICENSE | |
| Pagina della licenza | WCOP | LICENSE | |
| Sito dell'artista | WOAR | WEBSITE | URL, WWWARTIST |
| Sito dell'etichetta | WPUB | WWWPUBLISHER | |
| **Extra** | | | |
| BPM | TBPM | BPM | |
| Tonalità | TKEY | INITIALKEY | KEY |
| Compilation | TCMP | COMPILATION | |
| Codificato da | TENC | ENCODEDBY | ENCODED-BY |
| Commenti | COMM | COMMENT | DESCRIPTION |
| Copertina | APIC (tipo 3) | PICTURE (tipo 3) | |
| Campi personalizzati | TXXX | nome libero | |

## Dove il formato non ha un campo ufficiale

- **Copyright della registrazione (℗)**:
  - negli MP3 ID3v2.4 c'è il campo ufficiale TPRO;
  - ID3v2.3 non ne ha uno, quindi si usa un campo personalizzato `PRODUCTION_COPYRIGHT`;
  - nei FLAC si usa lo stesso nome, `PRODUCTION_COPYRIGHT`, preso dal formato Matroska.
- **Sito dell'artista** nei FLAC: `WEBSITE`, come il programma MusicBrainz Picard.
- **Sito dell'etichetta** nei FLAC: `WWWPUBLISHER`, come il programma Mp3tag.
- **Licenza** nei FLAC: il nome e l'indirizzo della licenza stanno tutti e due in `LICENSE`, come due valori distinti. Si distinguono perché l'indirizzo inizia con http.

## Regole utili

- **Più valori** (più artisti, compositori, generi…): separali con punto e virgola e spazio, "Uno; Due". Negli MP3 ID3v2.4 e nei FLAC diventano valori distinti, come vogliono i formati.
- **Codice ISRC**: 12 caratteri, cioè 2 lettere del paese, 3 lettere o cifre, 2 cifre dell'anno e 5 cifre. Si può scrivere con o senza trattini (IT-A1B-26-00001); nel file viene scritto senza trattini e in maiuscolo, come vuole lo standard. Tag-liatelle controlla solo la forma: il codice va chiesto all'ente che lo assegna.
- **Indirizzi web**: devono iniziare con https:// o http://. Accanto al campo c'è "apri la pagina ↗" per controllarli.
- **Licenza**: sotto il campo c'è la **scelta rapida** fra le sette licenze Creative Commons, che compila insieme il nome e la pagina della licenza. Nel campo "Licenza" va il nome, non l'indirizzo.
- **Lingua**: negli MP3 si scrive con il codice di 3 lettere (ita, eng, fra, deu, spa…), e il campo ne suggerisce alcuni. Nei FLAC è testo libero.
- **Compilation**: si sceglie fra "sì", "no" e "—" (campo vuoto).
- **Campi personalizzati**, in fondo al gruppo Extra: si aggiungono con "+ Aggiungi un campo" e si tolgono con la ×. Il nome non può essere quello di un campo che esiste già, e nei FLAC si scrive senza accenti e senza "=". I campi che non tocchi restano identici nel file.

---

Prima: [[Copie di sicurezza e ripristino]] · Dopo: [[La copertina]] · [[Torna all'indice|Home]]