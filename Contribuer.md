Tu souhaites contribuer au projet ? C'est super ! 🎉

Ce guide permettra de mettre en place l'environnement de travail et proposer les
premiers changements, soumis à validation par l'équipe de mainteneurs.

# 1. 🍴 Fork le dépôt GitHub

Avant de commencer, il faut créer un espace sur lequel les modifications
pourront être faites. Sur GitHub, les dépôts publics ne sont accessibles qu'en
lecture, pour proposer des changements à ces dépôts, il est nécessaire de passer
par un fork. Un fork, c'est une copie d'un dépôt GitHub sur ton propre espace.
Toutes les modifications souhaitées peuvent y être faites, sans impacter le
dépôt original.

Pour créer un fork, clique sur le bouton "Fork" en haut à droite de la
[page du dépôt](https://github.com/MAXOUXAX/Isabelle)

<!-- prettier-ignore -->
> [!NOTE]
> Pour en savoir plus, consultez la [documentation GitHub](https://docs.github.com/fr/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo)

# 2. 🤖 Créer une application Discord

Pour développer Isabelle, une application Discord et un BOT associé à cette
application sont nécessaires. Pour créer ces deux choses:

1. Aller sur le
   [Portail des développeurs Discord](https://discord.com/developers/applications).
2. Cliquer sur "New Application" et suivre les instructions.
3. Dans l'onglet "Installation", s'assurer d'avoir coché la case "Guild
   Install", décoché la case "User Install", et dans l'encart "Default Install
   Settings", choisir comme scope "application.commands" et "bot", et dans
   permissions, activer la permission "Administrator", de façon à ce que le bot
   ait tous les droits sur le serveur (pour les besoins de développement)
4. Dans l'encart "Install Link" juste en dessous, copier le lien d'invitation
   (https://discord.com/oauth2/authorize?client_id=[votre ID])
5. Ouvrir ce lien dans un nouvel onglet, et ajouter le BOT à un serveur de
   développement privé (un serveur peut être créé pour l'occasion)
6. Dans l'onglet "Bot", activer les intents "Presence Intent", "Server Members
   Intent" et "Message Content Intent"

# 3. 🔧 Définir les variables d'environnement

Pour configurer les variables d'environnement, utiliser le fichier d'exemple
fourni dans le workspace. Copier le fichier `.env.example` en `.env` et modifier
les valeurs selon les besoins.

```sh
cp .env.example .env
```

Lire attentivement ce fichier, il contient les informations nécessaires pour
renseigner les différentes variables d'environnement.

# 4. 🚀 Lancer le bot Discord

Une fois les variables d'environnement définies et l'application Discord créée,
le bot peut être lancé grâce aux commandes suivantes :

Dans un premier temps, installer les dépendances du projet en utilisant Node
Package Manager (npm)

```sh
npm install
```

Puis, lancer le bot en mode développement

```sh
npm run dev
```

# 5. 🛠️ Utiliser ESLint et Prettier

Le projet utilise ESLint et Prettier pour assurer la qualité du code. Ces outils
sont configurés pour fonctionner avec VS Code. Si un autre IDE est utilisé, il
faudra le configurer afin qu'ESLint et Prettier soient bien fonctionnels.

# 6. ✅ Pré-commit

Un hook de pré-commit est configuré pour lancer les commandes ESLint et Prettier
avant chaque commit afin de s'assurer que le code respecte les standards de
qualité.

Merci pour ta contribution ! 🚀

# 7. 📝 Proposer des changements

Lorsque tu commences à travailler sur une fonctionnalité ou une correction de
bug, il est recommandé de créer une nouvelle branche pour isoler les
modifications. Si le travail est fait directement dans la branche main, cela
empêchera le fork de suivre les mises à jour du dépôt original, puisque les
modifications futures seront intégrées dans main, et si main diffère de celui du
dépôt original, il ne sera pas facile d'intégrer les mises à jour, notamment en
utilisant la fonctionnalité "Sync Fork" de GitHub.

Pour récapituler, voici les étapes à suivre pour proposer des changements :

1. Créer une nouvelle branche à partir de main en suivant les "semantic commits"
   (voir ci-dessous)
2. Faire les modifications, autant de commits que nécessaire, essayer de les
   découper en petites modifications cohérentes et de respecter les "semantic
   commits"
3. Ouvrir une Pull Request (PR) sur le dépôt original, en expliquant les
   modifications apportées, et en liant les issues correspondantes si besoin, de
   façon à les fermer automatiquement lors de la fusion de la PR.
4. Une fois que la Pull Request est prête à être relue, changer l'état de la
   Pull Request de draft à ready for review, et demander une revue à un
   mainteneur du projet.
5. Si des modifications sont demandées, effectuer les modifications demandées,
   et demander une nouvelle revue.
6. Une fois que la PR est approuvée, elle sera fusionnée dans le dépôt original
   lors de la future mise à jour du projet.
