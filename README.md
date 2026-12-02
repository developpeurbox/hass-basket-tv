<p align="center">
  <img src="/doc/images/example.png" alt="Exemple d'affichage" width="400"/>
</p>

# Basket TV — Intégration HACS pour Home Assistant.
[![PayPal](https://img.shields.io/badge/paypal-me-blue.svg?style=for-the-badge&color=purple&logo=paypal&logoColor=ccc&link=https%3A%2F%2Fpaypal.me%2Fhlaissus%2F5)](https://paypal.me/hlaissus/5)
[![GitHub Release](https://img.shields.io/github/v/release/developpeurbox/hass-basket-tv?style=for-the-badge&color=blue)](https://github.com/developpeurbox/hass-basket-tv/releases)
[![hacs_badge](https://img.shields.io/badge/HACS-Default-41BDF5.svg?style=for-the-badge&color=blue)](https://github.com/hacs/integration)
[![Community Forum](https://img.shields.io/badge/community-forum-brightgreen.svg?style=for-the-badge&color=pink)](https://forum.hacf.fr/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg?style=for-the-badge)](https://github.com/developpeurbox/hass-basket-tv/blob/main/LICENSE)

![Téléchargements](https://img.shields.io/github/downloads/developpeurbox/hass-basket-tv/total?label=T%C3%A9l%C3%A9chargements)
[![HACS Action](https://github.com/developpeurbox/hass-basket-tv/actions/workflows/hacs.yml/badge.svg?style=for-the-badge)](https://github.com/developpeurbox/hass-basket-tv/actions/workflows/hacs.yml)
[![HACS Action](https://github.com/developpeurbox/hass-basket-tv/actions/workflows/hassfest.yml/badge.svg?style=for-the-badge)](https://github.com/developpeurbox/hass-basket-tv/actions/workflows/hassfest.yml)

Intégration personnalisée pour Home Assistant permettant de suivre le **prochain match télévisé** de vos clubs de basket préférés (Betclic Élite, Pro B, Euroligue, NBA, équipes de France), à partir des flux RSS de [tv-sports.fr](https://tv-sports.fr/).

<p align="center">
<a class="site-name" href="https://tv-sports.fr/">
  <img class="site-mark" src="https://tv-sports.fr/assets/images/site-mark-a61ba04520fd.webp?v=1786886556"
       alt="Logo tv-sports.fr" width="96" height="96" aria-hidden="true">
  <span></span>
</a>
</p>

> 🎴 La carte Lovelace `basket-tv-game-card` est **incluse** dans l'intégration : aucune installation séparée n'est nécessaire.

## ✨ Caractéristiques

- 📅 Suivi multi-clubs : un sensor par club, toutes compétitions confondues (championnat national **et** coupes européennes pour les clubs qui y jouent, ex. ASVEL en Euroligue).
- 📺 Infos complètes : adversaire, domicile/extérieur, compétition, date, heure, diffuseur(s) TV et leurs logos, logos des équipes.
- ⚙️ Configuration via l'interface Home Assistant (une équipe par entrée, ajoutez l'intégration autant de fois que nécessaire).
- 🎴 Carte Lovelace incluse, prête à l'emploi.
- 🔗 Lien direct vers la fiche du match sur tv-sports.fr.

## 📦 Installation

> [!TIP]
> ### Installation Rapide via HACS
> Cliquez sur le bouton ci-dessous pour ouvrir directement la fiche de l'intégration dans HACS :
>
> [![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=developpeurbox&repository=hass-basket-tv&category=integration)

### 🏗️ Méthode 1 : HACS (Recommandée)

L'intégration est disponible directement dans le catalogue HACS, aucun dépôt personnalisé n'est nécessaire.

> [!NOTE]
> Avant la version **2026.11.0** de Home Assistant Core, cette section s'appelait **HACS**. Elle s'appelle désormais **Marketplace**.

   1. Ouvrez **HACS** dans Home Assistant (**Marketplace** à partir de Home Assistant Core 2026.11.0)
   2. Cherchez "**Basket TV**"
   3. Cliquez sur **Télécharger**
   4. **Redémarrez Home Assistant**

#### Installée avant le 05/11/2026 via un dépôt personnalisé ?

Si l'intégration a été installée avant le **05/11/2026** en ajoutant `https://github.com/developpeurbox/hass-basket-tv` comme dépôt personnalisé, ce dépôt personnalisé peut maintenant être supprimé :

   1. Dans **HACS** (ou **Marketplace**), ouvrez le menu **3 points** en haut à droite → **Dépôts personnalisés**
   2. Supprimez `developpeurbox/hass-basket-tv` de la liste

L'intégration reste installée et continue de fonctionner, et les mises à jour arrivent désormais depuis le catalogue par défaut.

### 🏗️ Méthode 2 : Manuelle
   1. Téléchargez le dossier `custom_components/basket_tv/` de ce dépôt.
   2. Copiez-le dans le dossier `custom_components/` de votre instance Home Assistant.
   3. **Redémarrez Home Assistant**

## ⚙️ Configuration

> [!IMPORTANT]
> ### Configuration Rapide
> Cliquez sur le bouton ci-dessous pour démarrer la configuration automatiquement :
>
> [![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=basket_tv)

### Configuration Manuelle

1. Allez dans **Configuration** → **Appareils et Services**
2. Cliquez sur **+ Ajouter une intégration**
3. Cherchez "**Basket TV**"
4. Choisissez votre équipe : les équipes se saisissent depuis l'UI au moment de l'ajout de l'intégration.

## 🎴 Carte Lovelace

La carte est fournie avec l'intégration. Une fois l'intégration installée, ajoutez-la à votre dashboard (**Ajouter une carte** → **Basket TV Game Card**). Toutes les options sont disponibles dans l'éditeur graphique. Le sélecteur de sensor liste tous les sensors de l'intégration Basket TV, **même s'ils ont été renommés**.

```yaml
type: custom:basket-tv-game-card
entity: sensor.basket_asvel
footer_bg: "rgba(0,0,0,0.45)"
footer_color: "#f77f00"
```

| Option | Valeurs | Défaut | Description |
|---|---|---|---|
| `entity` | entity_id | — | Sensor Basket TV à afficher (obligatoire) |
| `mode` | `full` / `mini` | `full` | `mini` affiche uniquement le match, le jour et la chaîne sur une ligne |
| `mini_show_time` | `true` / `false` | `true` | Affiche l'heure en mode mini |
| `scale` | `40` à `150` | `100` | Taille de la carte en %, pratique pour réduire sur smartphone |
| `theme` | `dark` / `light` / `auto` | `dark` | `auto` suit le thème Home Assistant (clair/sombre dynamique) |
| `background` | couleur CSS ou variable | selon le thème | Remplace le fond de la carte, ex. `#ffffff` ou `var(--card-background-color)` |
| `channel_color` | couleur CSS ou variable | selon le thème | Couleur de la chaîne TV et du type de match (compétition) |
| `footer_bg` | couleur CSS | selon le thème | Fond du bandeau de date |
| `footer_color` | couleur CSS | selon le thème | Couleur du texte du bandeau de date |

> [!NOTE]
> L'éditeur graphique limite la taille à 120 % ; le YAML accepte jusqu'à 150 %.
> Un clic sur la carte (complète ou mini) ouvre la fiche du match, si elle est disponible.

Exemple : carte mini, réduite à 80 % et qui suit le thème de Home Assistant :

<p align="center">
  <img src="/doc/images/mini.jpg" alt="Exemple d'affichage" width="400"/>
</p>

```yaml
type: custom:basket-tv-game-card
entity: sensor.basket_asvel
mode: mini
scale: 80
theme: auto
```

Pour afficher tous vos matchs :

```yaml
type: custom:auto-entities
card:
  type: entities
filter:
  include:
    - options:
        type: custom:basket-tv-game-card
      entity_id: sensor.basket_*
      sort:
        method: attribute
        attribute: datetime
```

## 🔁 Rafraîchissement

Les données sont mises à jour automatiquement **toutes les 12 heures**. Un rafraîchissement manuel est possible depuis l'UI de l'intégration.

## 🏀 Clubs suivis

Le fichier [`custom_components/basket_tv/clubs.json`](https://github.com/developpeurbox/hass-basket-tv/blob/main/custom_components/basket_tv/clubs.json) liste les clubs suivis, par compétition, avec leur identifiant tv-sports.fr et leur logo.

Pour ajouter un club, récupérez son identifiant dans l'URL de son flux (`tv-sports.fr/rss/equipe/<code>/<slug>`) et ajoutez-le dans `clubs.json`.

## 📡 Chaînes référencées

Le fichier [`custom_components/basket_tv/channels.json`](https://github.com/developpeurbox/hass-basket-tv/blob/main/custom_components/basket_tv/channels.json) associe le nom de chaque diffuseur (tel qu'il apparaît sur tv-sports.fr) à son logo. Une chaîne absente de ce fichier s'affiche quand même (son nom en texte), simplement sans logo — ajoutez-la dans `channels.json` pour la compléter.

## ⚠️ Note importante sur la source des données

Cette intégration s'appuie sur les flux RSS publics par équipe de [**tv-sports.fr**](https://tv-sports.fr/) (`tv-sports.fr/rss/equipe/<code>/<slug>?direct=1`), qui listent les matchs de chaque club, toutes compétitions confondues, avec la chaîne de diffusion. Elle n'effectue aucun scraping de page HTML. Si le format du flux venait à changer, c'est `parser.py` qu'il faut corriger — activez les logs `debug` du composant `basket_tv` en cas de sensor vide ou d'erreur :

```yaml
logger:
  default: warning
  logs:
    custom_components.basket_tv: debug
```

---

*Toutes les données de match et de diffusion proviennent de [tv-sports.fr](https://tv-sports.fr/). Merci de garder un usage personnel et un intervalle de rafraîchissement raisonnable.*

## 💬 **Communauté & Support**
🗣️ **Forum Home Assistant** : [Discuter ici](https://forum.hacf.fr/t/carte-lovelace-integration-basket-tv-le-programme-tv/85107)

## 🔧 Attributs disponibles par sensor

**Attributs**

| Attribut                        | Description                                                        |
| -------------------------------- | ------------------------------------------------------------------- |
| `state`                          | Nom du diffuseur TV principal (ex: beIN SPORTS 1), ou "Aucun match" |
| `team`                            | Nom complet du club suivi                                           |
| `logoTeam`                        | URL du logo du club suivi                                           |
| `competition`                     | Compétition du prochain match (ex: Betclic Élite, Euroligue)        |
| `domicile`                        | Équipe à domicile                                                    |
| `logoDomicile`                    | Logo de l'équipe à domicile                                          |
| `exterieur`                       | Équipe à l'extérieur                                                 |
| `logoExterieur`                   | Logo de l'équipe à l'extérieur                                       |
| `situation`                       | `dom` ou `ext` selon le rôle du club suivi                          |
| `date` / `date_fr`                | Date brute (JJ/MM/AAAA) / date en français                          |
| `datetime` / `datetime_fin`       | Horodatage ISO du coup d'envoi / fin estimée                        |
| `display`                         | `true` si le match est dans le futur                                |
| `heure`                           | Heure du coup d'envoi (HH:MM)                                       |
| `diffuseur1` / `logoDiffuseur1`   | Nom / logo du 1er diffuseur TV                                      |
| `diffuseur2` / `logoDiffuseur2`   | Nom / logo du 2e diffuseur TV (s'il y en a un)                      |
| `chaines`                         | Liste de tous les diffuseurs du match                               |
| `game`                            | Texte "Domicile - Extérieur"                                        |
| `lien_match`                      | URL de la fiche du match sur tv-sports.fr                           |
| `scraped_at`                      | Date/heure du dernier scraping (ex: 2026-10-04 17:02:15)            |

