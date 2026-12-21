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
  "name": "Drake Yes No",
  "aliases": ["drake", "drakeposting"],
  "description": "What the picture shows.",
  "usage": "When to use it, in plain words.",
  "image": { "file": "images/drake-yes-no.png", "width": 446, "height": 698 },
  "boxes": [
    { "role": "the rejected option", "x": 0, "y": 0, "w": 1, "h": 0.2 },
    { "role": "the preferred option", "x": 0, "y": 0.8, "w": 1, "h": 0.2 }
  ]
}
```

- `boxes` va in ordine di lettura. `x`, `y` sono l'angolo in alto a sinistra, `w`, `h` le dimensioni, tutti in frazioni dell'immagine (da 0 a 1).
- `role` dice cosa ci va scritto.
- Nome, altri nomi, descrizione, uso e ruoli vanno scritti **in inglese**, così il dataset è utilizzabile da chiunque.
- `aliases` è facoltativo, gli altri campi sono obbligatori.

## Cosa non mettere

Testo copiato da altri siti: descrizione e uso vanno scritti con parole tue.
