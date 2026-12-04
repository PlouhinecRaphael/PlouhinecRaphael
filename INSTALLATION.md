# Installer et personnaliser le profil GitHub

Ce guide accompagne le profil de Raphaël. Les commandes et les liens utilisent le pseudo `PlouhinecRaphael` fourni pour ce projet.

## 1. Vérifier le nom du compte et du dépôt

Le README de profil n'apparaît sur GitHub que si le dépôt est **public**, que son nom correspond au nom d'utilisateur GitHub et qu'un fichier `README.md` se trouve à la racine.

- Profil : <https://github.com/PlouhinecRaphael>
- Dépôt à utiliser : `PlouhinecRaphael`

Utilise exactement `PlouhinecRaphael` comme nom du dépôt. Pour afficher le README sur ton profil, le dépôt doit porter le même nom que ton compte GitHub et être public.

Avant d'en créer un, vérifie dans l'onglet **Repositories** si un dépôt de profil portant déjà ce nom existe. S'il existe, utilise-le et remplace ou complète ses fichiers au lieu d'en créer un deuxième.

Documentation officielle : <https://docs.github.com/en/account-and-profile/how-tos/profile-customization/managing-your-profile-readme>

## 2. Décompresser le projet

1. Télécharge l'archive ZIP fournie avec ce projet.
2. Décompresse-la dans un dossier facile à retrouver, par exemple `Documents/PlouhinecRaphael`.
3. Vérifie que tu vois `README.md`, `INSTALLATION.md`, `assets/` et `.github/`.

La structure doit ressembler à ceci :

```text
PlouhinecRaphael/
├── README.md
├── INSTALLATION.md
├── assets/
│   └── banner.png
└── .github/
    └── workflows/
        └── snake.yml
```

## 3. Créer le dépôt de profil

Si le dépôt n'existe pas déjà :

1. Connecte-toi à GitHub.
2. Clique sur le bouton **+** en haut à droite, puis **New repository**.
3. Dans **Repository name**, entre le nom de ton compte (voir la remarque de casse à l'étape 1).
4. Choisis **Public**.
5. Tu peux initialiser le dépôt avec un README, puis le remplacer par celui de ce projet.
6. Clique sur **Create repository**.

Ne rends pas ce dépôt privé : GitHub n'afficherait alors plus le README sur ton profil.

## 4. Envoyer les fichiers avec GitHub Desktop

C'est la méthode graphique recommandée si tu débutes avec Git. Elle permet aussi de conserver le dossier caché `.github`, qui contient le workflow.

1. Installe [GitHub Desktop](https://desktop.github.com/), puis connecte-le à ton compte GitHub.
2. Dans GitHub Desktop, choisis **File → Clone Repository…**.
3. Sélectionne le dépôt de profil que tu viens de créer et choisis un emplacement local facile à retrouver.
4. Décompresse l'archive du projet, puis copie **tout le contenu** du dossier `PlouhinecRaphael` dans le dossier que GitHub Desktop vient de cloner. Accepte le remplacement du README s'il te le demande.
5. Vérifie que le dossier caché `.github` a bien été copié. Sous Windows, active au besoin **Affichage → Afficher → Éléments masqués** dans l'Explorateur de fichiers.
6. Retourne dans GitHub Desktop : les fichiers ajoutés ou modifiés doivent apparaître dans la liste des changements.
7. Dans le champ de résumé, écris `Créer le profil GitHub`, puis clique sur **Commit to main**.
8. Clique sur **Push origin** pour envoyer les fichiers sur GitHub.

Tu peux également suivre la méthode en ligne de commande de Git, mais GitHub Desktop évite d'avoir à saisir des commandes pour cette première mise en place.

## 5. Vérifier le README et la bannière

Ouvre le dépôt sur GitHub. La bannière doit se charger depuis `assets/banner.png` et le contenu du profil doit apparaître dans l'aperçu du `README.md`.

Si la bannière ne s'affiche pas :

- vérifie que le fichier s'appelle exactement `banner.png` ;
- vérifie qu'il se trouve dans le dossier `assets` à la racine ;
- vérifie que le chemin dans le README est `assets/banner.png`.

Pour remplacer la bannière plus tard, conserve ce nom et cet emplacement, puis envoie la nouvelle image au dépôt.

## 6. Activer GitHub Actions et les permissions

Le workflow se trouve à l'emplacement exact : `.github/workflows/snake.yml`.

1. Dans le dépôt, ouvre **Settings → Actions → General**.
2. Descends jusqu'à **Workflow permissions**.
3. Autorise **Read and write permissions**, puis clique sur **Save**.
4. Ouvre l'onglet **Actions** et vérifie que les workflows ne sont pas désactivés.

Le fichier YAML contient déjà `permissions: contents: write`. Le réglage du dépôt doit néanmoins autoriser le jeton `GITHUB_TOKEN` à écrire dans le dépôt. GitHub peut appliquer une politique plus restrictive au niveau d'une organisation.

Documentation : <https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository>

## 7. Lancer l'animation Snake

Lors du premier envoi du fichier `snake.yml` sur la branche `main`, le workflow doit se lancer automatiquement. Tu peux aussi le lancer manuellement :

1. Ouvre **Actions**.
2. Sélectionne **Generate contribution snake** dans la liste des workflows.
3. Clique sur **Run workflow**, puis confirme avec le bouton vert.
4. Ouvre l'exécution la plus récente et attends qu'elle affiche une coche verte.

Le workflow utilise `Platane/snk@v3.5.0`, récupère la grille de contributions du compte `PlouhinecRaphael`, génère deux SVG bleus et les publie sur une branche distincte nommée `output`.

Après la première exécution réussie, les fichiers suivants sont disponibles sur cette branche :

- `github-snake.svg` pour l'affichage clair ;
- `github-snake-dark.svg` pour l'affichage sombre.

Le README sélectionne automatiquement le bon SVG selon le thème de GitHub. Aucune configuration GitHub Pages n'est nécessaire : les images sont servies directement depuis la branche `output` par `raw.githubusercontent.com`.

Le workflow est planifié chaque jour à 00:17 UTC et peut aussi être lancé manuellement. GitHub peut décaler légèrement les exécutions planifiées en période de forte charge.

### Si l'animation ne s'affiche pas

- vérifie que le workflow a terminé avec une coche verte ;
- vérifie que la branche `output` existe et contient les deux SVG ;
- vérifie que le dépôt est public et que `contents: write` est autorisé ;
- ouvre les journaux du workflow pour lire l'étape en erreur.

Tant que le workflow n'a pas terminé une première fois, le README peut afficher le texte alternatif à la place du serpent : c'est normal.

Documentation du projet Snake : <https://github.com/Platane/snk>

## 8. Comprendre les statistiques et le graphique d'activité

- **GitHub Stats Extended** génère les cartes de statistiques et de langages. C'est le successeur maintenu du dépôt historique `github-readme-stats` ; les cartes utilisent le pseudo indiqué dans leurs URL.
- **GitHub Readme Activity Graph** affiche une période récente d'activité avec une palette bleue. L'instance publique peut être limitée par le quota d'API ; si elle devient indisponible, retire simplement l'image du bloc `Activité récente` ou déploie ta propre instance.
- Les cartes externes ne sont pas indispensables au profil. Si un service ne répond plus, supprime son élément `<img>` dans le README ou remplace son URL par une instance que tu as vérifiée. Les données ne sont pas stockées dans ce projet et aucun chiffre n'est inventé localement.

Services et documentation :

- <https://stats.esing.dev/frontend/docs/>
- <https://github.com/ashutosh00710/github-readme-activity-graph>
- <https://github.com/Platane/snk>

## 9. Faire évoluer le profil

- **Présentation :** modifie les deux paragraphes d'introduction dans `README.md` pour qu'ils correspondent à ce que tu apprends réellement.
- **Technologies :** ajoute un badge seulement lorsque tu commences vraiment à utiliser ou étudier une technologie.
- **Apprentissage :** remplace le texte de la section correspondante par les sujets que tu travailles en ce moment.
- **Projets :** copie le modèle conservé en commentaire dans la section `Projets`, puis indique le vrai dépôt, une description, les technologies réellement utilisées et l'état du projet.
- **Outils :** tu peux ajouter une section `Mon environnement` lorsque tu souhaites partager ton éditeur, ton environnement de développement ou tes outils de versionnement.
- **Contact :** ajoute LinkedIn, un portfolio ou une adresse e-mail uniquement lorsque tu souhaites les rendre publics.
- **Bannière :** remplace `assets/banner.png` par une nouvelle image en conservant le même chemin.

Après chaque modification, enregistre les fichiers, crée un commit et pousse-le sur GitHub. Le README sera mis à jour à partir de la branche principale.
