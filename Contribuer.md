Tu souhaites contribuer au projet ? C'est super ! 🎉

Ce guide te permettra de mettre en place ton environnement de travail et
proposer tes premiers changements, soumis à validation par l'équipe de
mainteneurs.

# 1. 🍴 Fork le dépôt GitHub

Avant de commencer, vous devez créer une espace sur lequel vous allez pouvoir
faire des modifications. Sur GitHub, les dépôts publics ne sont accessibles
qu'en lecture, pour proposer des changements à ces dépôts, il est nécessaire de
passer par un fork. Un fork, c'est une copie d'un dépôt GitHub sur ton propre
espace. Tu pourras y faire toutes les modifications que tu souhaites, sans
impacter le dépôt original.

Pour créer un fork, clique sur le bouton "Fork" en haut à droite de la
[page du dépôt](https://github.com/MAXOUXAX/Isabelle)

<!-- prettier-ignore -->
> [!NOTE]
> Pour en savoir plus, consultez la [documentation GitHub](https://docs.github.com/fr/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo)

# 2. 🤖 Créer une application Discord

Pour développer Isabelle, vous allez avoir besoin d'une application Discord, et
d'un BOT associé à cette application. Pour créer ces deux choses:

1. Allez sur le
   [Portail des développeurs Discord](https://discord.com/developers/applications).
2. Cliquez sur "New Application" et suivez les instructions.
3. Dans l'onglet "Installation", assurez vous d'avoir coché la case "Guild
   Install", décoché la case "User Install", et dans l'encart "Default Install
   Settings", assurez vous de choisir comme scope "application.commands" et
   "bot", et dans permissions, activez la permission "Administrator", de façon à
   ce que le bot ait tous les droits sur le serveur (pour les besoins de
   développement)
4. Dans l'encart "Install Link" juste en dessous, copiez le lien d'invitation
   (https://discord.com/oauth2/authorize?client_id=[votre ID])
5. Ouvrez ce lien dans un nouvel onglet, et ajoutez le BOT à votre serveur de
   développement privé (vous pouvez créer un serveur pour l'occasion)
6. Dans l'onglet "Bot", activez les intents "Presence Intent", "Server Members
   Intent" et "Message Content Intent"

# 3. 🔧 Définir les variables d'environnement

Pour configurer les variables d'environnement, utilisez le fichier d'exemple
fourni dans le workspace. Copiez le fichier `.env.example` en `.env` et modifiez
les valeurs selon vos besoins.

```sh
cp .env.example .env
```

Lisez bien ce fichier, il contient les informations nécessaires pour renseigner
les différentes variables d'environnement.

# 4. 🚀 Lancer le bot Discord

Une fois les variables d'environnement définies et l'application Discord créée,
vous pouvez lancer le bot grâce aux commandes suivantes :

Dans un premier temps, installez les dépendances du projet en utilisant Node
Package Manager (npm)

```sh
npm install
```

Puis, lancez le bot en mode développement

```sh
npm run dev
```

# 5. 🛠️ Utiliser ESLint et Prettier

Le projet utilise ESLint et Prettier pour assurer la qualité du code. Ces outils
sont configurés pour fonctionner avec VS Code. Si vous utilisez un autre IDE,
vous devrez configurer celui-ci afin qu'ESLint et Prettier soient bien
fonctionnels.

# 6. ✅ Pré-commit

Un hook de pré-commit est configuré pour lancer les commandes ESLint et Prettier
avant chaque commit afin de s'assurer que le code respecte les standards de
qualité.

Merci pour ta contribution ! 🚀
