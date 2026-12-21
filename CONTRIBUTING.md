# Come aggiungere o correggere un template

1. Crea `templates/<slug>.yml`, dove `<slug>` è il nome in minuscolo con i trattini (`drake`, `distracted-boyfriend`).
2. Compila i campi qui sotto. Scrivi descrizione, uso e ruoli in italiano.
3. Apri una pull request con un template per PR, così è facile da controllare.

## Formato

```yaml
name: Drake Hotline Bling            # nome più conosciuto, in inglese se è quello originale
aliases:                             # altri nomi con cui la gente lo cerca, anche in italiano
  - drakeposting
  - drake no drake sì
description: >                       # cosa si vede nell'immagine
  Drake in due riquadri: sopra fa il gesto di rifiuto, sotto approva sorridendo.
usage: >                             # quando si usa, con parole semplici
  Per dire che preferisci una cosa rispetto a un'altra.
image:
  url: https://i.imgflip.com/30b1gx.jpg   # URL pubblico dell'immagine originale
  width: 1200                              # dimensioni in pixel
  height: 1200
imgflip_id: "181913649"              # facoltativo, ID del template su Imgflip
boxes:                               # un elemento per box di testo, dall'alto in basso
  - role: la cosa rifiutata          # cosa ci va scritto, in parole semplici
    x: 0.5                           # angolo in alto a sinistra e dimensioni,
    y: 0.0                           # in frazioni dell'immagine (da 0 a 1)
    w: 0.5
    h: 0.5
  - role: la cosa preferita
    x: 0.5
    y: 0.5
    w: 0.5
    h: 0.5
source: https://knowyourmeme.com/memes/drakeposting   # facoltativo, pagina che spiega il meme
```

`name`, `description`, `usage`, `image` e `boxes` sono obbligatori, il resto è facoltativo.

## Cosa non mettere

- Immagini: solo l'URL dell'originale.
- Testo copiato da altri siti. Descrizione e uso vanno scritti con parole tue.
