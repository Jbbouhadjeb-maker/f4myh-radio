# f4myh-radio

## Ajouter des QSO

Le site utilise deux journaux ADIF indépendants :

- `logbook.adi` pour `9A/F4MYH` en Croatie ;
- `logbook-f4myh.adi` pour `F4MYH` en France.

Ajoute les nouveaux enregistrements ADIF dans le fichier correspondant, en conservant la balise `<eor>` à la fin de chaque QSO, puis recharge le site. Les compteurs, la carte, les distances et les fenêtres détaillées sont recalculés automatiquement.
