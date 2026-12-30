# Éolienne Moulins Biwaire Card

Une ferme en pierre au coucher du soleil, avec **trois décors au choix** : une **éolienne vintage**, un **moulin à eau** ou un **moulin à vent**. Dans tous les cas, ça bouge avec ta production solaire : plus ça produit, plus ça tourne (et l'eau coule) vite ; sans soleil, tout s'arrête. La nuit, la photo s'assombrit toute seule.

**Décor éolienne** (par défaut)

![Éolienne : coucher de soleil](images/apercu.jpg)

![Éolienne : la nuit](images/apercu-nuit.jpg)

**Décor moulin à eau** (`decor: moulin`)

![Moulin à eau : coucher de soleil](images/apercu-moulin.jpg)

![Moulin à eau : la nuit](images/apercu-moulin-nuit.jpg)

**Décor moulin à vent** (`decor: moulin_vent`)

![Moulin à vent : coucher de soleil](images/apercu-moulin-vent.jpg)

![Moulin à vent : la nuit](images/apercu-moulin-vent-nuit.jpg)

La carte reprend tout le fonctionnement de la **Biwaire Maison Card** : mêmes tuiles en haut (Solaire, Maison, Batteries, Extérieur, Réseau, jusqu'à 3 voitures, ECS, chauffage, piscine, caméras), mêmes panneaux au toucher, même détection automatique, même éditeur visuel. Seules les couleurs changent : des tuiles ambre qui vont avec le coucher de soleil.

✍️ Carte créée par Damien (Biwaire).

## Installation

**Home Assistant 2026.11 ou plus récent** : Paramètres → Marketplace → Ajouter depuis un lien → `https://github.com/Biwaire/eolienne-moulins-biwaire-card`.

**Home Assistant 2026.10 ou plus ancien** : HACS → Dépôts personnalisés → même lien (type *Dashboard*) → Télécharger.

🔄 Après la mise à jour, vide le cache du navigateur (Ctrl + F5) ou de l'application Home Assistant.

## Utilisation

```yaml
type: custom:eolienne-moulins-biwaire-card
decor: moulin     # eolienne (par défaut), moulin (à eau) ou moulin_vent ; aussi dans l'éditeur visuel, champ « Décor »
```

Laisse la détection automatique faire, puis corrige dans l'éditeur visuel ou en YAML les capteurs qui ne sont pas bons.

C'est le même moteur que la **Biwaire Système Solaire Card** : pour reprendre ta carte Système Solaire ou Maison, copie sa configuration et remplace seulement la ligne `type:` (enlève aussi la ligne `decor: cosmos` si tu l'as).

## Changer de décor avec la flèche

![La flèche pour changer de décor](images/changer-decor.jpg)

Une petite flèche sur le côté droit de la photo passe d'un décor au suivant : éolienne, moulin à eau, moulin à vent. Elle **s'efface après 5 secondes** et revient dès que tu touches la carte (ou bouges la souris dessus).

Le décor choisi avec la flèche est gardé **sur cet appareil** : ton téléphone et ta tablette peuvent afficher deux décors différents. Si tu changes le décor dans l'éditeur, c'est lui qui reprend la main partout.

```yaml
decor_button: true   # false : pas de flèche
```

## Ce qui s'anime

- **Décor éolienne** : l'éolienne tourne de plus en plus vite quand ta production solaire monte, et s'arrête quand il n'y a plus de soleil. La queue reste fixe, comme sur une vraie éolienne.
- **Décor éolienne** : la fumée des cheminées est plus épaisse quand la consommation de la maison est élevée.
- **Décor moulin à eau** : la roue en bois tourne, l'eau retombe des godets avec des éclaboussures, la chute d'eau et la rivière coulent de plus en plus vite quand ta production monte, et tout s'arrête sans soleil.
- **Décor moulin à vent** : les grandes ailes tournent selon ta production solaire et s'arrêtent sans soleil, leur ombre passe sur la tour, la fumée de la cheminée suit la consommation et la petite cascade du bassin coule en permanence.
- **Flux d'énergie** : solaire, réseau et batteries vers la maison, avec la puissance sur chaque flux. Le sens et la couleur changent selon la situation (achat / vente, charge / décharge). Voir « Placer les flux ».
- **Le décor** suit la position du soleil (`sun.sun`) : photo du coucher de soleil le jour, plus sombre la nuit, avec un fondu doux.

Toutes les animations se mettent en pause quand la carte n'est pas visible à l'écran.

```yaml
mill: true        # false : éolienne, roue ou ailes masquées
smoke: true       # false : pas de fumée (éolienne et moulin à vent)
show_flows: true  # false : pas de flux d'énergie sur la photo
flow_labels: true # false : flux sans la puissance écrite
scene: auto       # ou coucher, nuit pour forcer jour ou nuit
pv_max: 5000      # puissance maxi des panneaux (W) : ça tourne à pleine vitesse à ce niveau
```

Tu peux aussi remplacer une photo du décor par la tienne :

```yaml
images:
  coucher: /local/ferme/coucher.jpg     # éolienne
  moulin: /local/ferme/moulin.jpg       # moulin (la roue et l'eau restent calées sur la photo d'origine)
  moulin_vent: /local/ferme/moulin-vent.jpg
  coucher_portrait: /local/ferme/coucher-portrait.jpg   # les mêmes pour l'écran debout
  moulin_portrait: /local/ferme/moulin-portrait.jpg
  moulin_vent_portrait: /local/ferme/moulin-vent-portrait.jpg
```

## Placer les flux 📍

Les flux sont déjà placés sur les trois décors. Pour faire tes propres tracés :

![Placer les flux en touchant la photo](images/placer-flux.jpg)

1. **Appui long (un peu plus d'une seconde) sur la photo**, sur ton tableau de bord (administrateurs), ou bouton **📍 Placer les flux sur la photo** dans l'éditeur visuel.
2. Choisis un flux, puis touche la photo : le 1er appui pose le **départ**, les suivants ajoutent des **coudes** vers la maison.
3. **🏠 Maison** : touche l'endroit où les flux arrivent.
4. **✓ Terminer** : c'est enregistré tout seul depuis le tableau de bord ; depuis l'éditeur, enregistre la carte.

**↺** refait le flux choisi, **⟲** remet les tracés d'origine, **⇅** déplace la barre si elle te gêne. Chaque décor garde ses propres tracés, et le **mode portrait** a les siens : place-les une fois avec le téléphone debout. Si ton tableau de bord est en YAML, la carte ne peut pas les enregistrer : recopie l'option `flows`.

```yaml
flows:
  moulin:                       # ou eolienne, moulin_vent ; ajouter _portrait pour l'écran debout ; positions en % de la photo : [x, y]
    solar: [45, 57]
    grid: [99, 65]
    battery: [41, 83]
    house: [78, 49]
    routes:                     # coudes entre le départ et la maison
      solar: [[78, 57]]
      grid: [[78, 65]]
      battery: [[78, 83]]
```

## Les tuiles du haut

Elles restent sur **une seule ligne** : de petites flèches ‹ › apparaissent quand il y en a plus que la place disponible, et tu peux les faire glisser au doigt ou à la souris. Appui long sur une tuile puis glisser pour changer son ordre (gardé sur l'appareil). Dans l'éditeur, tu peux cacher celles dont tu n'as pas besoin (`hide_tiles`).

### Les voitures (jusqu'à 3)

```yaml
entities:
  ev: sensor.xxx_puissance_borne
  ev_soc: sensor.xxx_voiture_batterie
  ev_range: sensor.xxx_voiture_autonomie
car2:
  name: Voiture 2
  soc: sensor.xxx_voiture2_batterie
  range: sensor.xxx_voiture2_autonomie
car3:
  name: Voiture 3
  soc: sensor.xxx_voiture3_batterie
```

### Lumières et prises

![Lumières et prises](images/apercu-lumieres.jpg)

Un bouton menu (icône liste) apparaît à droite, sous les tuiles, dès que tu choisis des lumières ou des prises dans l'éditeur visuel (rubrique « Lumières et prises »). Il ouvre une fenêtre avec un onglet par pièce, un interrupteur par lumière, « Tout allumer / Tout éteindre », et les réglages de luminosité et de couleur.

**Par pièce** : dans l'éditeur, rubrique « Lumières et prises », bouton « Ajouter » sous « Pièces » : un nom + les lumières de la pièce, autant de pièces que tu veux. La fenêtre affiche alors un onglet par pièce (Extérieur, Chambre…), plus « Autres » pour les lumières sans pièce et « Toutes ». « Tout allumer / Tout éteindre » agit sur la pièce affichée.

```yaml
light_rooms:
  - name: Extérieur
    entities:
      - switch.xxx_guirlandes
      - light.xxx_terrasse
  - name: Chambre
    entities:
      - light.xxx_chambre_1
```

Sans pièce, tout reste dans une seule liste :

```yaml
lights:
  - light.xxx_salon
  - switch.xxx_sapin_noel
  - entity: light.xxx_bureau
    name: Bureau
```

### Cartes liées

Une tuile peut ouvrir une autre carte de ton tableau de bord (par exemple celle de ta borne) dans une fenêtre, sans quitter la page. Éditeur visuel, rubrique « Cartes liées », ou :

```yaml
linked_cards:
  - name: Ma borne
    card:
      type: custom:autre-carte
```

## Les cartes du bas

**Batteries**, **Météo** (avec les prévisions Solcast), **Réseau**, **Maison** et **Voitures**. Un clic ouvre le même panneau que la tuile du haut, un appui long permet de les déplacer.

```yaml
hide_cards: [ext, ev]   # cartes à cacher : bat, ext (météo), grd (réseau), hou (maison), ev (voitures)
bottom_cards: false     # pour les cacher toutes
opacity_top: 100        # transparence des tuiles du haut en % (moins = plus transparent)
opacity_bottom: 55      # transparence des cartes du bas en %
```

## Téléphone et tablette en portrait

<p>
  <img src="images/apercu-portrait.jpg" width="320" alt="Moulin à eau en portrait">
  <img src="images/apercu-portrait-eolienne.jpg" width="320" alt="Éolienne en portrait">
  <img src="images/apercu-portrait-moulin-vent.jpg" width="320" alt="Moulin à vent en portrait">
</p>

Sur un écran tenu debout, la carte change de disposition toute seule : une **photo verticale dédiée** à chaque décor remplit l'écran, avec 4 tuiles en haut (les autres défilent) et les cartes du bas rangées par deux. L'éolienne, la roue, les ailes, l'eau et les flux s'animent comme en paysage. En plein écran, elle remplit toute la hauteur. Pour la forcer : `layout: portrait` ou `layout: landscape`.

## Mode léger

Si la carte rame sur une vieille tablette, choisis « Mode léger » dans l'éditeur (Faible, Moyen ou Max), ou en YAML. Les animations sont moins rapides à dessiner et les effets les plus lourds sont coupés.

```yaml
light: moyen   # faible, moyen ou max
```

## Licence

[CC BY-NC-SA 4.0](LICENSE) : partage et modification autorisés, sans usage commercial, en citant l'auteur et sous la même licence.

## Assistance

Le support est donné uniquement pour la version officielle, non modifiée, de ce dépôt.

## 💬 Communauté

Une question, une idée, besoin d'aide ? Rejoins le groupe Facebook **Cartes Home Assistant et entraide Biwaire & Tazzdel** : https://www.facebook.com/share/g/1CZotd3ZxV/
