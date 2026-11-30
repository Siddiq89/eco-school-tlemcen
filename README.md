# Eco School Tlemcen

Site du projet collectif Eco School (ENIV Tlemcen, groupe 03, promo 5) pour le label **Trèfle Vert**.

Après connexion, le site affiche :
- la carte des 53 écoles primaires de la commune de Tlemcen (relevé GPS du mémoire SIG 2025) ;
- une fiche technique par école : effectifs, cantine, bâtiment, besoins chiffrés par l'APC, critères de sélection ;
- la grille du label Trèfle Vert (100 points, niveaux Graine, Pousse, Arbre, Trèfle d'Or) ;
- un tableau de bord communal.

## Ouvrir le site

Ouvrez `index.html` dans un navigateur, ou activez GitHub Pages (Settings > Pages > branche `main`, dossier `/`).

## Application Android (APK)

Le dossier `android/` contient une petite application qui affiche ce site hors ligne. À chaque envoi sur la branche `main`, GitHub Actions compile l'APK (onglet **Actions**) et le publie dans la release **apk-latest** (onglet **Releases**). Sur le téléphone, téléchargez `EcoSchool-Tlemcen.apk` et autorisez l'installation d'applications de source inconnue.

L'APK est signé avec une clé de test : il s'installe sans problème mais ne peut pas être publié tel quel sur le Play Store.

## Limites

- La connexion est vérifiée dans le navigateur. Elle sert de barrière d'accès, pas de sécurité : quelqu'un qui lit le code de la page peut la contourner. Ne mettez pas de données confidentielles dans ce site.
- Hors de claude.ai, les corrections de position et la grille du label sont en lecture seule (pas de base partagée).

## Sources

Fichier de l'APC de Tlemcen (situation des écoles primaires), classement Eco School, mémoire « Gestion des écoles primaires de la commune de Tlemcen » (ENIV, 2025) et son relevé SIG.
