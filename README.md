# Mon poste de Data Analyst

Dépôt de vérification de mon environnement de travail.


## Outils installés

- Terminal : CMD et Git Bash
- Git : version 2.52


■
## Terminal (Guide 0)
□ J'ouvre CMD et Git Bash.
□ Le dossier %USERPROFILE%\projets\mon-poste-data existe avec ses 6 sous-dossiers.
□ type donnees\ventes_cafe.csv (CMD) et cat donnees/ventes_cafe.csv (Git Bash) affichent les données.
## Git et GitHub (Guide 1)
□ git --version répond.
□ git config --global --list affiche mon nom et mon e-mail GitHub.
□ Mon dépôt public mon-poste-data existe sur GitHub.
□ git log --oneline montre au moins 3 commits avec des messages clairs.
## VS Code et Python (Guide 2)
□ code --version, python --version et pip --version répondent.
□ python scripts/hello.py affiche le message de bienvenue.
□ Le venv .venv s'active (je vois (.venv) dans l'invite).
□ requirements.txt contient pandas, matplotlib et ipykernel.
□ .gitignore existe et .venv n'apparaît pas sur GitHub.
□ python scripts/ventes.py affiche un CA total de 849 euros.
## Notebook (Guide 3)
□ notebooks/ventes.ipynb s'exécute de haut en bas sans erreur.
□ Le graphique en barres est enregistré.
## MySQL (Guide 4)
□ Le service MySQL84 tourne et je me connecte avec Workbench.
□ SELECT VERSION(); répond 8.4.x.
□ cafe.ventes_cafe contient 50 lignes.
□ Ma requête GROUP BY donne les mêmes chiffres qu'en Python.
## Power BI (Guide 5)
□ Power BI Desktop s'ouvre.
□ Le graphique en barres affiche le CA par produit, identique à Python et SQL.
□ powerbi/ventes_cafe.pbix est enregistré.
## Livrable
□ Les 8 captures sont dans captures/.
□ Le README est complété (modèle en section 5).
□ git status affiche nothing to commit, working tree clean.
□ Le dernier git push est fait et je vois tout sur GitHub.
□ Le lien du dépôt est déposé sur la plateforme.
□ Ma ligne est à jour dans le fichier commun, et j'ai ajouté au moins un problème ou une astuce.