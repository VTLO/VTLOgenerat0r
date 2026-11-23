<p align="center">
  <img src="assets/banner.svg" alt="VTLOgenerat0r" width="100%">
</p>

<p align="center">
  <img alt="Licence" src="https://img.shields.io/badge/LICENCE-MIT-3dff8f?style=for-the-badge&labelColor=444">
  <img alt="Moteur" src="https://img.shields.io/badge/MOTEUR-KOTLIN%20%2B%20JS-2fd6ff?style=for-the-badge&labelColor=444">
  <br>
  <img alt="Plateformes" src="https://img.shields.io/badge/ANDROID%20%C2%B7%20WEB%20(PC)%20%C2%B7%20LINUX%20%C2%B7%20WINDOWS%20%C2%B7%20MACOS-8b5cf6?style=for-the-badge">
</p>

# ∇TLO · VTLOgenerat0r

> Générez des dorks Google ciblés, vérifiez lesquels répondent vraiment,
> et enchaînez les pistes. Sur mobile comme sur PC.

**VTLOgenerat0r** est un assistant de reconnaissance par *Google dorking* pour le
**bug bounty et les pentests autorisés**. Il part d'un domaine dans le périmètre,
construit des requêtes de recherche, signale celles qui renvoient des résultats,
puis propose des pistes de suite — le tout sans scraping de google.com.

<p align="center">
  <img src="assets/screenshot.png" alt="Interface web de VTLOgenerat0r" width="420">
</p>

## Fonctionnalités

| | |
|---|---|
| **98 dorks de base** | 10 catégories : `credentials`, `pii`, `admin`, `errors`, `cloud`, `subdomains`, `params`, `leaks`, `github`, `juicy` |
| **Auto-check** | Vérifie quels dorks renvoient des résultats via l'API officielle *Google Programmable Search* (votre propre clé) |
| **Chaînage** | À partir d'un résultat, génère des dorks de suivi limités à la cible (sous-domaine, bucket, paramètres) |
| **Moteur génératif** | Crée de nouveaux dorks inédits, dédoublonnés et stockés en base ; pondérés par le taux de réussite observé (bandit en ligne — pas un réseau de neurones) |
| **Guide animé en français** | Présenté au premier lancement, rejouable (appui long sur le titre / bouton *Guide*) |
| **Export** | Rapport cliquable et export `.txt` |

## Téléchargements

| Version | Fichier |
|---|---|
| Android 7+ | [`dist/VTLOgenerat0r.apk`](dist/VTLOgenerat0r.apk) |
| PC / Web | [`dist/web/index.html`](dist/web/index.html) — aucune installation |

```bash
# Android
adb install -r dist/VTLOgenerat0r.apk

# Web (PC)
cd dist/web && python3 -m http.server 8080   # puis http://localhost:8080
```

Détails : [`dist/README.md`](dist/README.md) · Code Android : [`android/README.md`](android/README.md)

## Auto-check : configuration

1. Créez une clé API et un moteur de recherche sur
   <https://developers.google.com/custom-search/v1/overview> (gratuit : 100 requêtes/jour).
2. Saisissez-les dans **Settings** — ils restent stockés localement.
3. Sans clé, l'application fonctionne comme générateur de liens cliquables.

## Structure

```
VTLOgenerat0r/
├── assets/               # bannière et capture
├── dist/                 # builds téléchargeables (APK + web)
├── android/              # source Kotlin
└── scripts/dork_runner.py  # générateur Python d'origine
```

## Usage responsable

À utiliser **uniquement** sur des cibles pour lesquelles vous avez une autorisation
explicite (programmes de bug bounty, pentests mandatés). Lisez toujours le périmètre
avant de tester.

---

<p align="center"><sub>MIT · VTLO</sub></p>
