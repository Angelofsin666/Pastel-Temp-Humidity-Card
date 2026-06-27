# Pastel Temperature & Humidity Card

Custom Lovelace card per Home Assistant per visualizzare temperatura e
umidità di più stanze in una griglia compatta, pensata per l'uso da mobile
(niente scroll infinito), in stile pastello coerente con le altre card
Pastel della stessa dashboard.

## Funzionalità

- Header con titolo e **media temperatura calcolata automaticamente** sulle
  stanze con un dato valido.
- Griglia 2 colonne di mini-card stanza, molto più basse delle card HA
  standard: nome stanza, temperatura grande, badge umidità compatto.
- Tap su una stanza → apre il popup "more-info" nativo di Home Assistant.
- Se il sensore di una stanza non ha un valore valido (assente, `unknown`,
  `unavailable` o non numerico), la mini-card mostra "dato non disponibile"
  invece di un fastidioso `NaN`.
- Colore di base della card personalizzabile (8 tonalità pastello) tramite
  editor visuale — utile per dare un colore diverso a ogni zona/piano.

## Installazione

### Tramite HACS
1. HACS → Frontend → menu (⋮) → **Repository personalizzati**
2. Aggiungi l'URL del repository GitHub, categoria "Lovelace"
3. Cerca "Pastel Temperature & Humidity Card" e installala

### Manuale
1. Copia `pastel-temp-humidity-card.js` in `config/www/`
2. Aggiungi la risorsa in **Impostazioni → Dashboard → Risorse**:
   - URL: `/local/pastel-temp-humidity-card.js`
   - Tipo: **JavaScript Module** (obbligatorio: il file usa `import`
     dinamici a livello principale)

## Configurazione (YAML)

Ogni stanza è rappresentata da **un'unica entità sensore** che espone
temperatura e umidità come attributi (non come stato principale).

```yaml
type: custom:pastel-temp-humidity-card
title: Piano Terra
icon: mdi:home
color: orange
temperature_attribute: temperature
humidity_attribute: humidity
rooms:
  - entity: sensor.ingresso_clima
    name: Ingresso
    subtitle: Piano Terra
  - entity: sensor.salotto_clima
    name: Salotto
    subtitle: Piano Terra
  - entity: sensor.area_giochi_clima
    name: Area Giochi
  - entity: sensor.bagno_pt_clima
    name: Bagno Pt.
```

Puoi anche configurarla interamente dall'editor visuale dalla dashboard:
aggiungi/rimuovi stanze con il pulsante "+ Aggiungi stanza", scegli
l'entità con il selettore nativo, e personalizza nome/sottotitolo.

### Colori disponibili
`amber` · `blue` · `green` · `pink` · `purple` · `red` · `teal` · `orange`

## Note tecniche

- `temperature_attribute` e `humidity_attribute` sono configurabili nel caso
  le tue entità usino nomi di attributo diversi da `temperature`/`humidity`
  (default).
- La rilevazione di "dato non disponibile" copre tutti i casi comuni:
  attributo assente, `null`, le stringhe `"unknown"`/`"unavailable"`, o un
  valore che non si converte in numero.
- Carica `lit-element` da CDN per stabilità nel tempo (stesso approccio
  delle altre card Pastel).
- L'editor usa i componenti nativi `ha-entity-picker`/`ha-textfield` di Home
  Assistant per la gestione della lista stanze (a differenza delle altre
  card Pastel, che usano solo `ha-form`): questo dà un'esperienza identica
  all'editor standard di HA, con il piccolo trade-off che questi componenti
  interni sono leggermente meno garantiti nel tempo rispetto a `ha-form`
  (comunque l'approccio standard usato da molte community card).
