# Smart PV-Router pour Home Assistant

[Français](#français) · [English](#english)

## Français

Intégration Home Assistant du **Smart PV-Router**. Elle lit le routeur sur le réseau local, sans cloud
et sans broker MQTT : mesures, énergies du jour pour le tableau de bord Énergie, modes des Sorties 1
et 2, Boost, et une carte animée de la maison.

![Page « Smart PV-Router » dans Home Assistant : maison animée, flux d'énergie, modes des sorties, Boost et EcoMax](docs/carte_maison_fr.jpg)

*Page « Smart PV-Router » dans Home Assistant (exemple de valeurs).*

- Photo de la maison selon l'installation, flux d'énergie animés entre le routeur et le solaire, le
  réseau, le chauffe-eau, la Sortie 2, la batterie et la borne VE.
- Bilan du jour, modes des sorties, Boost et EcoMax, directement sur la carte.

**Le routeur est ouvert** : en Modulation manuelle, c'est Home Assistant qui fixe la puissance de
chaque sortie. Guide : [Piloter le Smart PV-Router avec vos automatisations](docs/automatisations.md).

## English

Home Assistant integration for the **Smart PV-Router**. It reads the router on your local network,
with no cloud and no MQTT broker: measurements, daily energy for the Energy dashboard, Output 1 and
Output 2 modes, Boost, and an animated house card.

![The "Smart PV-Router" page in Home Assistant: animated house, energy flows, output modes, Boost and EcoMax](docs/card_house_en.jpg)

*The "Smart PV-Router" page in Home Assistant (example values).*

- Picture of the house matching the installation, animated energy flows between the router and the
  solar panels, the grid, the water heater, Output 2, the battery and the EV charger.
- Today's summary, output modes, Boost and EcoMax, right on the card.

**The router is open**: in Manual dimmer mode, Home Assistant sets the power of each output. Guide:
[Drive the Smart PV-Router with your own automations](docs/automations.md).

---

Code : licence [MIT](LICENSE). Photos, captures, logo et marques : voir [NOTICE](NOTICE).

Code: [MIT](LICENSE) licence. Pictures, screenshots, logo and trademarks: see [NOTICE](NOTICE).
