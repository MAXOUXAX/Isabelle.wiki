Isabelle est un bot Discord écrit en **TypeScript** (runtime **Node.js**) et
s'appuie sur **discord.js**. L'architecture repose sur un système de modules
isolant chaque fonctionnalité (commandes, écoute d'événements, interactions
graphiques) dans un dossier cohérent. Objectif : éviter un dépôt monolithique
ingérable et favoriser l'ajout rapide de nouvelles features.

## 1. 🎯 Vue d'ensemble

Au démarrage (`src/index.ts`) :

1. Le client Discord est créé avec les intents nécessaires
2. La liste des modules est instanciée (`MODULES`)
3. Chaque module est initialisé (`module.init()`)
4. Les commandes et handlers d'interaction sont enregistrés via les managers
5. Selon l'environnement :
   - `development` → déploiement des commandes pour UNE seule guild (serveur de
     dev) + activité personnalisée
   - production (`NODE_ENV` absent) → déploiement GLOBAL (peut prendre jusqu'à
     1h la première fois)

Le log final confirme : `Isabelle is ready to serve! 🚀`

## 2. 🧩 Modèles conceptuels

| Élément                      | Rôle                                           | Emplacement principal                              |
| ---------------------------- | ---------------------------------------------- | -------------------------------------------------- |
| Module (`IsabelleModule`)    | Conteneur logique d'une feature                | `src/modules/*`                                    |
| Commande (`IsabelleCommand`) | Slash command Discord                          | `modules/*/commands/*.ts`                          |
| Interaction handler          | Gère un composant (bouton, menu...)            | `modules/*/interactions` (ou sous-dossiers ad hoc) |
| Manager                      | Regroupe et registre (commandes, interactions) | `src/manager/*`                                    |
| Config                       | Variables d'environnement validées             | `src/config.ts`                                    |
| Base de données              | Données persistées (Drizzle + SQLite)          | `src/db/*`                                         |

## 3. 🏗️ Structure des dossiers (simplifiée)

```txt
src/
    config.ts          # Chargement/validation ENV
    index.ts           # Point d'entrée / bootstrap
    manager/
        commands/
            command.interface.ts
            command.manager.ts
        interaction.manager.ts
    modules/
        bot-module.ts    # Classe abstraite de base
        core/
            core.module.ts
            commands/ping.ts
        ...autres modules...
    utils/             # Fonctions transverses
    db/                # Schéma de la base de données + client Drizzle
```

Les noms de dossiers reflètent des domaines fonctionnels. Chaque module est
autonome : aucune dépendance circulaire entre modules.

## 4. 🔌 Cycle de vie d'un module

Un module est une classe qui étend `IsabelleModule` :

```ts
export class CoreModule extends IsabelleModule {
  readonly name = "core";
  init(): void {
    this.registerCommands([new Ping(), new Bonjour()]);
  }
}
```

Étapes :

1. Instanciation dans `MODULES`
2. Appel de `init()`
3. Enregistrement de :
   - commandes via `commandManager.registerCommandsFromModule()`
   - interactions via `interactionManager.registerInteractionHandlers()`
4. Log de performance par module (temps de chargement, alerte > 1000ms)

Si une erreur survient dans `init()`, le module est ignoré (grâce au try/catch
dans `registerModules()`).

## 5. 🧵 Commandes (Slash Commands)

Une commande implémente `IsabelleCommand` :

```ts
export class Ping implements IsabelleCommand {
  commandData = new SlashCommandBuilder()
    .setName("ping")
    .setDescription("Replies with Pong!");
  async executeCommand(interaction: CommandInteraction) {
    await interaction.reply("Pong!");
  }
}
```

Déploiement :

| Mode | Méthode                           | Détails                                |
| ---- | --------------------------------- | -------------------------------------- |
| Dev  | `deployCommandsForGuild(guildId)` | Instantané pour une seule guild        |
| Prod | `deployCommandsGlobally()`        | Propagation lente Discord (jusqu'à 1h) |

Les commandes sont collectées module par module puis envoyées via l'API REST
Discord (classe `REST`, route `Routes.applicationCommands`).

Le déploiement choisi est automatiquement déterminé à partir de `NODE_ENV` et
`DISCORD_GUILD_ID`.

## 6. 🎛️ Interactions (boutons, menus...)

Un handler implémente :

```ts
export interface InteractionHandler {
  customId: string;
  handle(interaction: Interaction): Promise<void>;
}
```

Le manager (`interaction.manager.ts`) :

1. Stocke chaque handler par son `customId`
2. Intercepte `InteractionCreate`
3. Exécute `handler.handle()` si match, sinon log d'avertissement

Les interactions non « message component » sont ignorées (ex : commandes déjà
gérées ailleurs).

## 7. ⚙️ Gestion de la configuration

`config.ts` charge les variables d'environnement et stoppe l'exécution si une
variable requise manque (`DISCORD_TOKEN`, `DISCORD_CLIENT_ID`, `SCHEDULE_URL`).
Ce fail-fast empêche des erreurs silencieuses plus loin dans le cycle.

## 8. 🗄️ Persistance & Drizzle

Voir [[Base-de-données]] pour le détail. Rôle ici : certains modules (ex :
réponses automatiques) s'appuient sur le schéma SQLite pour stocker des
configurations dynamiques. Le client Drizzle est partagé (`db`).

## 9. 🚨 Gestion des erreurs

Pattern récurrent :

- `try/catch` global lors du bootstrap
- gestion des erreurs par interaction (réponse éphémère si possible)
- logs structurés avec préfixes `[DEVELOPMENT]`, `[Modules]`,
  `[AutomaticResponses]`…

Objectif : isoler une erreur sans faire tomber tout le bot.

## 10. ➕ Ajouter un nouveau module

1. Créer un dossier `src/modules/ma-feature/`
2. Créer `ma-feature.module.ts` :

   ```ts
   export class MaFeatureModule extends IsabelleModule {
     readonly name = "ma-feature";
     init(): void {
       this.registerCommands([new MaCommande()]);
       this.registerInteractionHandlers([monHandler]);
       // event listeners Discord éventuels (client.on(...))
     }
   }
   ```

3. Ajouter une ou plusieurs commandes dans `commands/`
4. (Optionnel) Ajouter des listeners dans `events/`
5. (Optionnel) Ajouter interactions (boutons…) → définir des `customId` uniques
6. Importer et instancier le module dans `src/index.ts` (tableau `MODULES`)
7. Lancer en dev : vérifier le log d'initialisation

Conseils :

- Préfixer les `customId` (`mafeature:action`) pour éviter collisions
- Faire une réponse rapide (ack) pour les interactions longues
- Découper la logique métier dans des fichiers utilitaires si elle grossit

## 11. 🔍 Résumé du flux d'exécution

```mermaid
flowchart TD
  %% =========================
  %% Sous-graphes (phases)
  %% =========================
  subgraph BOOT[Phase 1 · Bootstrap]
    A([Process start]) --> B[Chargement env & config]
    B --> C[Création Client Discord]
    C --> D[Instanciation MODULES]
    D --> E[init() de chaque module]
    E --> F[Enregistrement commandes & interactions]
    F --> G{Mode d'exécution}
    G -->|Dev| H[Déploiement guild]
    G -->|Prod| I[Déploiement global]
    H --> J[(Bot prêt)]
    I --> J[(Bot prêt)]
  end

  subgraph RUNTIME[Phase 2 · Runtime]
    J --> K[Événements Discord]
    K --> L{Type ?}
    L -->|Slash command| M[CommandManager → findByName()]
    L -->|Component (bouton, menu)| N[InteractionManager → handler]
    M --> O[Exécution logique commande]
    N --> O[Exécution logique interaction]
    O --> P{Succès ?}
    P -->|Oui| Q[[Réponse utilisateur]]
    P -->|Non| R[[Reply / FollowUp erreur éphémère]]
  end

  %% =========================
  %% Styles & classes
  %% =========================
  classDef phase fill:#0d6efd22,stroke:#0d6efd,stroke-width:1px,color:#0b2e4e;
  classDef action fill:#6f42c122,stroke:#6f42c1,stroke-width:1px;
  classDef decision fill:#ffc10722,stroke:#ffc107,stroke-width:1px;
  classDef terminal fill:#19875422,stroke:#198754,stroke-width:2px,font-weight:bold;
  classDef error fill:#dc354522,stroke:#dc3545,stroke-width:1px,color:#58151c;

  class A,J,Q terminal;
  class G,L,P decision;
  class B,C,D,E,F,H,I,K,M,N,O action;
  class R error;
  class BOOT,RUNTIME phase;
```
