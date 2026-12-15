<p align="center">
  <img src="docs/banner.png" alt="STRUCTIVA ARMA" width="100%">
</p>

# STRUCTIVA ARMA 1.0.2

**Vérification et ferraillage des éléments en béton armé selon le RPA 2024 et le BAEL** — voiles, linteaux, poteaux et poutres, avec note de calcul Word.

> Première version publique. Application Windows gratuite (le code source n'est pas publié ici).

## Télécharger

➡️ **[STRUCTIVA_ARMA_Setup_v1.0.2.exe](https://github.com/hammoumorsli/STRUCTIVA-ARMA/releases/latest)** (page des *Releases*)

1. Téléchargez l'installateur et lancez-le.
2. Si Windows SmartScreen affiche un avertissement : **« Plus d'infos »** puis **« Exécuter quand même »**.
3. Lancez *STRUCTIVA ARMA* depuis le menu Démarrer ou le raccourci du bureau.

Prérequis : Windows 64 bits. L'export PDF de la note de calcul utilise Microsoft Word ou LibreOffice, s'il est installé ; la note Word (.docx) est toujours générée.

## Ce que fait l'application

| Élément | Contenu |
|---|---|
| **Voiles** | Enveloppe des efforts, zone critique, éléments de rive, âme (aciers verticaux et horizontaux), contraintes, ductilité locale, zone supérieure avec proposition du choix des armatures de rive (ex. 8HA12) |
| **Linteaux** | Vérification et ferraillage |
| **Poteaux** | Vérification et ferraillage |
| **Poutres** | Aciers transversaux et vérification de la torsion |

Et aussi :

- Choix de la convention de signe de N (ETABS / Robot).
- **Note de calcul** au format Word (.docx), avec tableaux et graphiques, et export PDF.
- **Projets enregistrés** (.rpa), avec confirmation avant de perdre des modifications non enregistrées.
- **Aide intégrée** (menu *Aide*, touche F1) : guide d'utilisation et exemple de calcul d'un voile, détaillé pas à pas.

<p align="center">
  <img src="docs/voiles_donnees.png" width="48%" alt="Voiles — Données">
  <img src="docs/voiles_zone_superieure.png" width="48%" alt="Voiles — Zone supérieure">
</p>

## Comment elle a été vérifiée

Pour la partie voiles, les résultats ont été comparés à la feuille Excel *Ferraillage des voiles complet RPA 2024* (version 1.5.3) et à un calcul manuel détaillé (exemple de calcul fourni dans l'application) : mêmes résultats.

## ⚠️ Avertissement

Les résultats doivent toujours être vérifiés par l'ingénieur avant toute utilisation sur un projet réel. L'auteur ne peut être tenu responsable de l'usage qui en est fait.

## Retours et suggestions

Vos remarques, signalements de bugs et cas de test sont les bienvenus :

- 💬 [Issues](https://github.com/hammoumorsli/STRUCTIVA-ARMA/issues) de ce dépôt
- ✉️ hammoutota@gmail.com
- ✈️ Telegram : [@MorsliHammou](https://t.me/MorsliHammou)

## Auteur

**Morsli Hammou** — ingénieur, développeur de STRUCTIVA ARMA et [STRUCTIVA SEISMO](https://github.com/hammoumorsli/STRUCTIVA-SEISMO).
Développé en Python / PyQt5.
