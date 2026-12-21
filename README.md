# Il mercatino di Mauro

Sito vetrina per vendere tra privati oggetti personali usati: informatica, domotica,
sigarette elettroniche (solo dispositivi, niente liquidi) e varie. Solo ritiro a mano.

Sito statico di una pagina (`index.html`), pubblicato con GitHub Pages.

## Come aggiornare gli oggetti

In fondo a `index.html`, nella sezione `Oggetti`, c'è un elenco con una riga per oggetto:

```js
{cat:'Informatica', nome:'…', desc:'…', cond:'Usato, ottimo', prezzo:70, stato:'disponibile'},
```

- `cat`: Informatica, Domotica, Sigarette elettroniche, Varie
- `prezzo`: numero in euro, oppure `null` per "offerta libera"
- `stato`: `disponibile`, `riservato` o `venduto`

In cima allo script: `WHATSAPP` (numero con prefisso, solo cifre) e `AGGIORNATO` (data).
