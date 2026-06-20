# CodeC — Apprends le C & le Bash 🎓

Une application web d'apprentissage du code, à la manière de **Mimo** : leçons interactives, exercices, gamification et défis — pour le langage **C** et le **Bash**. Tout tient dans **un seul fichier HTML**, sans installation ni connexion.

![C](https://img.shields.io/badge/Langage-C-blue) ![Bash](https://img.shields.io/badge/Langage-Bash-green) ![Single file](https://img.shields.io/badge/100%25-HTML%2FJS-orange)

## ✨ Fonctionnalités

- **Deux parcours complets** (sélecteur C / Bash en haut de l'écran) :
  - **C** : 20 chapitres / 33 leçons (des bases jusqu'aux pointeurs, structures, récursivité, bits, mémoire dynamique, algorithmes…).
  - **Bash** : 6 chapitres / 10 leçons (echo & variables, arithmétique, conditions, boucles, fonctions, mini-projet).
- **Leçons en mode « tuteur »** : le contenu arrive en bulles de chat, façon Mimo.
- **Exercices interactifs** : QCM, compléter du code, remettre des lignes dans l'ordre, et écrire du vrai code.
- **Éditeurs de code live** : de vrais interpréteurs **C** et **Bash** écrits en JavaScript exécutent ton code dans le navigateur.
- **Mode Défis 🎮** : 14 problèmes en C + 8 en Bash, validés automatiquement sur plusieurs cas de test.
- **Gamification** : XP, niveaux, série quotidienne 🔥, 17 succès, confettis, et progression sauvegardée localement (par langage).

## 🚀 Lancer l'application

Aucune dépendance. Au choix :

1. **Double-clique** sur `index.html` — il s'ouvre dans ton navigateur.
2. Ou sers le dossier localement :
   ```bash
   python3 -m http.server 8000
   # puis ouvre http://localhost:8000
   ```

Ta progression est enregistrée dans le navigateur (localStorage) : tu retrouves tout à la prochaine ouverture.

## 🌐 Héberger en ligne (GitHub Pages)

Dans les **Settings → Pages** du dépôt, choisis la branche `main` et le dossier racine `/`. L'app sera accessible à une URL publique, jouable depuis n'importe quel navigateur.

## 🛠️ Sous le capot

Tout est en **HTML + CSS + JavaScript vanilla**, dans un seul fichier :

- Un mini-interpréteur **C** (printf, variables, types, opérateurs, conditions, boucles, fonctions, tableaux, chaînes, récursivité, enum, macros…).
- Un mini-interpréteur **Bash** (echo, variables, `$(())`, `$()`, `read`, `if`/`[ ]`/`(( ))`, `for`, `while`, fonctions, `seq`…).
- Un moteur de leçons et de défis commun aux deux langages.

## 📄 Licence

Projet personnel à but pédagogique. Inspiré de l'expérience d'apprentissage de Mimo (non affilié).
