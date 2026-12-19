# Apro la finestra? — card umidità per Home Assistant 🪟

Card che ti dice se aprire la finestra per togliere l'umidità da casa o se è meglio tenere chiuso.

Fuori c'è il 75% di umidità e dentro il 50%: verrebbe da tenere chiuso, ma spesso è sbagliato. L'aria fredda contiene poca acqua, quindi a 8 °C con il 75% fuori ci sono circa **6 grammi d'acqua per metro cubo**, mentre in casa a 20 °C con il 50% ce ne sono circa **8,5**. Aprendo entra aria più secca e l'umidità scende.

La card fa proprio questo calcolo: confronta i **grammi d'acqua per m³** (umidità assoluta) dentro e fuori, partendo da temperatura e umidità di ogni sensore.

- **Apri 10 minuti** (azzurro): almeno una stanza è sopra il 55% e fuori l'aria è più secca. Sulla finestra disegnata scendono gocce di condensa ed escono le frecce dell'aria.
- **Tieni chiuso** (ambra): fuori l'aria è più umida, aprire non aiuta. Meglio il deumidificatore.
- **Aria a posto** (verde): tutte le stanze sono sotto il 55%.

Per ogni stanza mostra temperatura, umidità, grammi d'acqua e una barra colorata: verde sotto il 55%, ambra tra 55% e 65%, rossa sopra il 65%.

## Cosa serve
- [button-card](https://github.com/custom-cards/button-card) installata da HACS
- Un sensore di **temperatura** e uno di **umidità** all'esterno (stazione meteo o termometro da esterno)
- Un sensore di temperatura e uno di umidità in ogni stanza che vuoi controllare

Non servono script, helper né integrazioni aggiuntive.

## Installazione
1. Apri `finestra-umidita.yaml` e copia tutto.
2. In Home Assistant: **Modifica dashboard → Aggiungi card → Manuale**, poi incolla.
3. Sostituisci gli ID dei sensori con i tuoi. Ogni ID compare **due volte**: nelle `variables` e in `triggers_update`.

| Nel file | Cosa mettere |
|---|---|
| `sensor.esterno_temperature` | temperatura esterna |
| `sensor.esterno_humidity` | umidità esterna |
| `sensor.camera_temperature` / `sensor.camera_humidity` | sensori della prima stanza |
| `sensor.cameretta_temperature` / `sensor.cameretta_humidity` | sensori della seconda stanza |
| `sensor.bagno_temperature` / `sensor.bagno_humidity` | sensori della terza stanza |

Trovi gli ID in **Impostazioni → Dispositivi e servizi → Entità**, cercando "umidità" o "temperatura".

## Aggiungere o togliere stanze
Nella lista `stanze` ogni stanza ha tre righe: il nome mostrato (`nome`), la temperatura (`t`) e l'umidità (`u`). Copia un blocco per aggiungerne una, cancellalo per toglierla. Ricordati di aggiungere o togliere i due ID anche in `triggers_update`, altrimenti la card non si aggiorna quando cambiano.

```yaml
    - nome: Soggiorno
      t: sensor.soggiorno_temperature
      u: sensor.soggiorno_humidity
```

## Come si usa
- La card si aggiorna da sola quando cambia un sensore.
- **Tocco sulla card:** apre lo storico dell'umidità esterna.
- Il consiglio guarda la stanza **più umida**: se è sotto il 55% la card dice che va tutto bene, anche se le altre sono più secche.

## Problemi comuni
- **"Dati non disponibili":** manca il sensore esterno oppure nessuna stanza ha un valore valido. Controlla gli ID nelle `variables`.
- **Una stanza non compare:** il suo sensore di umidità è "non disponibile". Le stanze senza dati vengono nascoste.
- **La card non si aggiorna:** gli ID in `triggers_update` non sono gli stessi delle `variables`.
- **Il sensore esterno sta in veranda o sotto un portico:** può segnare valori molto diversi da quelli reali, per esempio 98% di umidità. Usa un sensore all'aperto, all'ombra e lontano dai muri.

## Le soglie
Le trovi nel codice della card e puoi cambiarle:
- `55`: sopra questo valore la stanza è considerata umida
- `65`: sopra questo valore la barra diventa rossa
- `- 1`: la card consiglia di aprire solo se fuori ci sono almeno 1 g/m³ d'acqua in meno, così non cambia idea di continuo per pochi decimi
