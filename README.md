# emeis · Diagnostic d'autorité

Page unique et autonome. Aucune dépendance, aucune installation, aucune étape de
build : Vercel sert les fichiers tels quels.

## Ce que contient le dossier

- `index.html` : la page entière, mesures comprises. 128 Ko.
- `vercel.json` : en têtes de sécurité et interdiction d'indexation.
- `robots.txt` : refus des moteurs de recherche et des robots d'IA.
- `README.md` : ce fichier.

## Mise en ligne, pas à pas

### 1. Créer le dépôt sur GitHub

1. Aller sur github.com, bouton vert **New** en haut à droite.
2. Nommer le dépôt, par exemple `emeis-diagnostic`.
3. Cocher **Private**. La page n'est pas publique.
4. Ne rien cocher d'autre, surtout pas « Add a README file » : il est déjà là.
5. Cliquer **Create repository**.

### 2. Déposer les fichiers

1. Sur la page du dépôt vide, cliquer **uploading an existing file**.
2. Glisser les quatre fichiers de ce dossier, pas le dossier lui même. Les
   fichiers doivent se trouver à la racine du dépôt, pas dans un sous dossier.
3. Cliquer **Commit changes**.

### 3. Déployer sur Vercel

1. Aller sur vercel.com, bouton **Add New** puis **Project**.
2. Choisir **Import Git Repository** et sélectionner `emeis-diagnostic`.
   Si le dépôt n'apparaît pas, cliquer **Adjust GitHub App Permissions** et lui
   donner accès à ce dépôt.
3. Laisser tous les réglages par défaut. Framework Preset doit rester **Other**,
   et les champs Build Command et Output Directory doivent rester vides.
4. Cliquer **Deploy**. Trente secondes plus tard l'adresse est active.

### 4. Protéger l'accès, si nécessaire

Le lien Vercel est accessible à qui le détient. Pour le restreindre : dans le
projet, **Settings**, puis **Deployment Protection**, activer **Vercel
Authentication**. Seuls les membres de l'équipe Vercel pourront alors ouvrir la
page. Cette option demande un plan Pro.

## Mettre à jour la page

Remplacer `index.html` dans le dépôt GitHub, par l'interface web ou par un
commit. Vercel redéploie tout seul en moins d'une minute. L'adresse ne change
pas.
