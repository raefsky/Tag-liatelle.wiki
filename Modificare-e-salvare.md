## I campi modificati

- Un campo modificato si sottolinea in giallo e porta la scritta "modificato". Nella pila, la traccia ha un pallino giallo.
- "Annulla le modifiche" riporta la scheda com'è nel file.
- Se chiudi la pagina con modifiche non salvate, il browser ti avvisa.

## I controlli

Sotto un campo può comparire un messaggio:

- **✗ in rosso**: il valore non va bene, e **il file non si salva** finché non lo correggi. Premendo "Salva…" il cursore va direttamente sul campo.
- **⚠ in grigio**: il valore è sospetto ma si può salvare, per esempio un codice a barre con l'ultima cifra sbagliata. L'avviso compare anche nell'anteprima.

## L'anteprima

**Salva…** (oppure ⌘ Cmd + S sul Mac, Ctrl + S su Windows e Linux) apre l'anteprima. Per ogni campo mostra il valore **prima** e **dopo**, e spiega cosa succederà. Si scrive solo dopo aver premuto **Scrivi nel file**.

## Il salvataggio

Il salvataggio fa quattro passi, che vedi spuntare uno alla volta:

1. **Controllo**: il file non deve essere stato cambiato da un altro programma dopo l'apertura. Se i suoi tag sono cambiati, Tag-liatelle si ferma e non sovrascrive il lavoro dell'altro programma.
2. **Copia di sicurezza** del file, controllata byte per byte.
3. **Scrittura** dei nuovi tag. Il browser scrive in un file temporaneo e lo sostituisce all'originale solo alla fine: se qualcosa si interrompe, l'originale resta intatto.
4. **Verifica**: si rileggono i tag, e l'audio deve essere identico. Se la verifica non passa, il file viene rimesso com'era in automatico.

## Cosa resta com'era

- **Tutti i dati che non modifichi**, anche quelli che Tag-liatelle non conosce: la scheda dice quali sono ("verranno conservati").
- **La versione dei tag**: negli MP3 un file ID3v2.3 resta ID3v2.3 e un ID3v2.4 resta ID3v2.4. I file senza tag, con ID3v2.2 o con il solo ID3v1 ricevono un tag ID3v2.3, con testo UTF-16, il più compatibile con Windows e con i lettori meno recenti.
- Se l'MP3 ha anche il vecchio tag **ID3v1**, viene aggiornato insieme. ID3v1 conosce pochi caratteri: quelli che non conosce diventano "?", e "—" diventa "-".

I file con i **dati rovinati** non si possono salvare: per non perdere niente, Tag-liatelle non ci scrive, e la scheda spiega perché.

## Safari e Firefox

Al posto di "Salva" c'è **Scarica la copia modificata**. La copia viene controllata prima di consegnarla, e l'originale non viene toccato.

---

Prima: [[Aprire i file]] · Dopo: [[Copie di sicurezza e ripristino]] · [[Torna all'indice|Home]]