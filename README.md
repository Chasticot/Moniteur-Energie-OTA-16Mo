# Moniteur Énergie · compatible Deye — mises à jour 16 Mo

Ce dépôt distribue les mises à jour signées de l’écran **Moniteur Énergie 4 pouces en 16 Mo** (version 6). L’écran affiche en direct la production solaire, la batterie, la maison et le réseau d’un onduleur hybride Deye.

<p align="center"><img src="https://raw.githubusercontent.com/Chasticot/DEYE_LVGL_GUITION/main/docs/images/presentation/maison-solaire-4-pouces.png" alt="Vue Maison solaire" width="270"> <img src="https://raw.githubusercontent.com/Chasticot/DEYE_LVGL_GUITION/main/docs/images/presentation/flux-4-pouces.png" alt="Vue Flux en direct" width="270"> <img src="https://raw.githubusercontent.com/Chasticot/DEYE_LVGL_GUITION/main/docs/images/presentation/journee-solaire-4-pouces.png" alt="Vue Journée solaire" width="270"></p>

**[Dernière version](https://github.com/Chasticot/Moniteur-Energie-OTA-16Mo/releases/latest)** · **[Présentation et guides](https://github.com/Chasticot/DEYE_LVGL_GUITION)** · **[Nouveautés](https://github.com/Chasticot/DEYE_LVGL_GUITION/blob/main/docs/NOUVEAUTES.md)** · **[Questions fréquentes](https://github.com/Chasticot/DEYE_LVGL_GUITION/blob/main/docs/FAQ_ECRAN.md)**

## Mettre l’écran à jour

1. Sur l’écran, ouvrir **Réglages → Système → Mise à jour → Vérifier la mise à jour**.
2. Toucher **INSTALLER**, confirmer, puis laisser l’écran redémarrer.
3. À partir de la 6.1.10, l’écran demande s’il fonctionne correctement : toucher **OK, GARDER CETTE VERSION**. Ne pas couper le courant avant.

L’écran télécharge lui-même le fichier **`MoniteurEnergie-16Mo.em16`** et vérifie sa signature. Il n’y a rien à télécharger à la main. L’activation et les réglages sont conservés.

## Est-ce le bon dépôt ?

| Écran | Mise à jour |
| --- | --- |
| 4 pouces, version **6.x** | Ici, par Wi-Fi. |
| 4 pouces, version **4.x** | [Passer en version 6](https://github.com/Chasticot/DEYE_LVGL_GUITION/blob/main/docs/MISE_A_JOUR_ECRAN_GITHUB.md#passer-de-la-version-4-à-la-version-6), par USB. Ne pas installer les fichiers de ce dépôt directement. |
| 10,1 pouces | Par USB, avec l’assistance. Ne pas installer les fichiers de ce dépôt. |

La version 4 ne reçoit plus de nouvelles fonctions. Le passage en version 6 se fait une seule fois, par USB, avec une configuration neuve. Ce nouveau partitionnement de la mémoire augmente les capacités de l’écran et permet d’ajouter plus de fonctions.

## Conditions

Le code source n’est pas publié. [Conditions d’utilisation](https://github.com/Chasticot/DEYE_LVGL_GUITION/blob/main/NOTICE.md) et [licences des composants tiers](https://github.com/Chasticot/DEYE_LVGL_GUITION/blob/main/docs/LICENCES_TIERCES.md).

Projet indépendant, sans lien avec le fabricant Deye. Les marques citées appartiennent à leurs propriétaires.
