# Come aggiungere o modificare un meme

## Con il modulo

1. Scarica `index.html` e aprilo nel browser.
2. Incolla un [token GitHub](https://github.com/settings/personal-access-tokens/new) limitato a questa repo, con permessi **Contents** e **Pull requests** in lettura e scrittura. Resta salvato solo nel tuo browser.
3. Scegli "Aggiungi un meme nuovo" oppure un meme da modificare, compila i campi e disegna i box sull'immagine.
4. Premi il pulsante: si apre una pull request, da controllare e unire.

Il modulo richiede il permesso di scrittura sulla repo. Se non ce l'hai, fai un fork, modifica i file a mano e apri una pull request.

## A mano

Ogni meme ha due file con lo stesso nome, in minuscolo con i trattini: `templates/<nome>.json` e `images/<nome>.<estensione>`.

```json
{
  "name": "Drake Hotline Bling",
  "aliases": ["drakeposting", "drake no drake sì"],
  "description": "Cosa si vede nell'immagine.",
  "usage": "Quando si usa, con parole semplici.",
  "image": { "file": "images/drake.png", "width": 446, "height": 698 },
  "boxes": [
    { "role": "la cosa rifiutata", "x": 0, "y": 0, "w": 1, "h": 0.2 },
    { "role": "la cosa preferita", "x": 0, "y": 0.8, "w": 1, "h": 0.2 }
  ]
}
```

- `boxes` va in ordine di lettura. `x`, `y` sono l'angolo in alto a sinistra, `w`, `h` le dimensioni, tutti in frazioni dell'immagine (da 0 a 1).
- `role` dice cosa ci va scritto.
- `aliases` è facoltativo, gli altri campi sono obbligatori.

## Cosa non mettere

Testo copiato da altri siti: descrizione e uso vanno scritti con parole tue.
