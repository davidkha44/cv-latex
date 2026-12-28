# CLAUDE.md

CV de David Kha en LaTeX, en français. Objectif : un poste 100 % DevOps à Paris.

## Règle principale : garder les deux CV synchronisés

- `cv.tex` : version graphique, deux colonnes
- `cv-ats.tex` : version ATS, une colonne

**Tout changement de contenu dans l'un doit être fait dans l'autre, dans la même intervention**, même si la demande ne cite qu'un seul fichier : accroche, dates, expériences, compétences, formation, langues, métadonnées PDF (`\hypersetup`).

Les changements de mise en page ne concernent que le fichier visé.

Différences voulues, à ne pas « corriger » :

| `cv.tex` | `cv-ats.tex` |
|---|---|
| Accroche sans titre | Section « Profil » |
| Expériences, Éducation, Langue | Expérience professionnelle, Formation, Langues |
| « IaC » | « Infrastructure as Code (IaC) » |
| « –64 % de temps d'exécution » | « Réduction de 64 % du temps d'exécution » |

## Données privées : ne jamais les lire

- Ne jamais lire, afficher ni modifier `coordonnees.tex`, `cv.pdf` et `cv-ats.pdf`, par aucun outil (Read, `cat`, `grep`, `pdftotext`, `pdftoppm`, script...). Ils contiennent les vraies coordonnées de David.
- Ne jamais les commiter, ni écrire de vraies coordonnées dans un autre fichier.
- Pour changer la structure des coordonnées, modifier `coordonnees.example.tex` et demander à David de reporter le changement dans `coordonnees.tex`.

## Contenu

- Ne rien inventer : ni compétence, ni chiffre, ni date. Demander si une information manque.
- Ne pas ajouter Kubernetes : David ne le connaît pas.
- Ne pas présenter David comme spécialiste Azure ou Terraform : son usage de Terraform est basique (gestion de l'état de l'infra), et l'objectif est d'évoluer vers le multicloud.
- Projet PokeBinder : ne citer comme fait que ce qui l'est vraiment. Vérifier l'état dans `../pokebinder/CLAUDE.md`. Au 28 décembre 2026 : socle AWS en place (budget, état Terraform sur S3, OIDC GitHub Actions), appli non déployée, scan Gemini non commencé.
- L'expérience fullstack tient volontairement en une ligne, car la recherche est 100 % DevOps.
- Éviter le jargon interne et les sigles obscurs (MBR, PITR, SC ont été retirés).
- Écrire « euros » et non « € » : le symbole est mal lu à l'extraction du texte.

## Mise en page

- Chaque CV doit tenir sur une page.
- `cv-ats.tex` : pas de colonnes, tableaux, icônes, images ni lettres espacées.
- `cv.tex` : l'en-tête est placé en coordonnées absolues (cm depuis le coin haut gauche de la page). La marge haute de `geometry` lui réserve la place.

## Compilation et vérification

Toujours vérifier sur une copie sans `coordonnees.tex` : les CV utilisent alors les valeurs fictives.

```bash
T=<dossier temporaire neuf>
cp cv.tex cv-ats.tex coordonnees.example.tex "$T/"
cd "$T" && latexmk -pdf -interaction=nonstopmode cv.tex cv-ats.tex
```

- Sur ces copies, contrôler le nombre de pages et le rendu visuel des deux PDF, et le texte extrait de `cv-ats.pdf` (`pdftotext -enc UTF-8`).
- Les PDF du projet sont régénérés par LaTeX Workshop quand David sauvegarde, ou par `latexmk -pdf cv.tex cv-ats.tex` à la racine. Ne pas lancer deux compilations à la fois : le PDF serait corrompu.

## Git

- Ne jamais ajouter de ligne `Co-Authored-By` ni de mention de Claude dans les commits et les pull requests.
