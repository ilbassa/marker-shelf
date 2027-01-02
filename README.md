# I miei Promarker

**Italiano** | [English](README.en.md)

Webapp per tenere traccia dei pennarelli Winsor & Newton Promarker che hai, sfogliarli per famiglia di colore, luminosità e saturazione, e capire quali acquisti coprono un buco nella tua raccolta.

È una sola pagina HTML: niente installazione, niente account, niente server. È in italiano e in inglese: all'apertura segue la lingua del browser, e la cambi con il pulsante in alto.

## Cosa fa

- **Catalogo** di 189 colori: tocca € se ce l'hai, il cuore se lo vuoi in wishlist.
- **Mappa** luminosità × saturazione, con filtro per famiglia, oppure famiglie × luminosità o famiglie × saturazione: mostra cosa hai, cosa è in wishlist e quali caselle sono scoperte.
- **Filtri** per famiglia, luminosità, saturazione, nome e codice.
- **Wishlist**: ti dice se un colore copre un buco o se ne hai già di simili. Tocca un cuore nella mappa per toglierlo: nel catalogo resta la nota «Di recente in wishlist», che puoi eliminare.
- **Scheda del colore**: nota, «sta finendo», famiglia e luminosità modificabili.
- **Coppie**: affianca due dei tuoi colori e salva quelli che stanno bene insieme, con una nota.
- **Incolla elenco** e **Copia elenco**: per aggiungere colori in blocco da codici o nomi.
- **Esporta e importa** tutta la raccolta in un file `.json`, dalla pagina Info.

## Come si usa

Apri la pagina pubblicata con GitHub Pages, oppure scarica `index.html` e aprilo nel browser.

## Dove vengono salvati i dati

Solo nel tuo browser (`localStorage`). Non vengono inviati a nessuno e i dispositivi non si sincronizzano tra loro. Se cancelli i dati del browser perdi la raccolta, e alcuni browser, come Safari, possono eliminarla se non apri la pagina per qualche giorno. Esporta il file `.json` ogni tanto.

Per passare a un altro dispositivo: **Info → Esporta file .json**, trasferisci il file, poi **Info → Importa file .json** sull'altro. Se lì ci sono già dei dati, scegli se unirli o sostituirli.

## Da dove arrivano i colori

- Famiglie e tinte sono quelle del sito Winsor & Newton. I 16 colori che il sito segna solo come «New» sono messi nella famiglia del colore più simile.
- La luminosità viene dall'ultima cifra del codice del pennarello: 7 in `B137`. La saturazione è misurata sulla tinta ufficiale e ha tre livelli: morbidi, normali e vivi. Per grigi, neri, Storm Cloud e pochi colori molto pallidi la luminosità viene dalla tinta. I livelli di luminosità sono tre: chiari (8 e 9), medi (6 e 7) e scuri (fino a 5).
- Le tinte a schermo sono indicative: fa fede il pennarello sulla carta.

## Licenza

[MIT](LICENSE). Progetto amatoriale, non affiliato a Winsor & Newton. Winsor & Newton e Promarker sono marchi dei rispettivi proprietari.
