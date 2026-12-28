# CV personnel

Ce dépôt contient mon curriculum vitae au format LaTeX, en deux versions.

| Version | Source | PDF | Usage |
|---|---|---|---|
| Graphique, deux colonnes | `cv.tex` | `cv.pdf` | Envoi direct : recruteurs, LinkedIn, cooptation, entretiens |
| ATS, une colonne | `cv-ats.tex` | `cv-ats.pdf` | Formulaires de candidature en ligne |

> **Important : les deux versions doivent rester synchronisées.**
> Tout changement de contenu dans un fichier (dates, expériences, compétences, formation, langues) doit être reporté dans l'autre. Seule la mise en page est propre à chaque version.

## Coordonnées personnelles

Le téléphone, l'email, LinkedIn et GitHub sont dans `coordonnees.tex`, utilisé par les deux CV. Ce fichier est privé, comme un `.env` : il est ignoré par git, ainsi que les PDF qui contiennent ces informations.

Après un clone, copier `coordonnees.example.tex` vers `coordonnees.tex`, puis remplir les valeurs. Sans ce fichier, les CV compilent avec les valeurs fictives du modèle.

## Prérequis

- Une distribution LaTeX : MiKTeX (avec Strawberry Perl, nécessaire à `latexmk` sous Windows) ou TeX Live
- Les polices Inter et Montserrat, fournies par les packages `inter` et `montserrat`

## Compilation

```bash
latexmk -pdf cv.tex cv-ats.tex
```

Dans VS Code, l'extension LaTeX Workshop recompile le fichier ouvert à chaque sauvegarde (`Ctrl+S`) et affiche le PDF avec `Ctrl+Alt+V`.

`cv.tex` a besoin de plusieurs passes pour placer la frise : utiliser `latexmk` plutôt qu'un seul appel à `pdflatex`.

## Modifier le CV

1. Modifier le contenu dans `cv.tex` **et** dans `cv-ats.tex`.
2. Recompiler les deux fichiers.
3. Vérifier que chaque PDF tient sur une page.

## Structure du projet

```text
cv-latex/
├── cv.tex                   # Version graphique
├── cv.pdf                   # Généré, ignoré par git
├── cv-ats.tex               # Version ATS
├── cv-ats.pdf               # Généré, ignoré par git
├── coordonnees.tex          # Privé, ignoré par git
├── coordonnees.example.tex  # Modèle avec des valeurs fictives
├── .claude/settings.json    # Interdit à Claude Code de lire les fichiers privés
├── CLAUDE.md                # Consignes pour Claude Code
└── README.md
```

## Licence

Ce modèle est fourni à des fins personnelles. Vous êtes libre de l'adapter à vos besoins.
