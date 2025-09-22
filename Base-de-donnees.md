# Base de données

La base de données d'Isabelle repose sur **SQLite** et l'ORM **Drizzle**.

Elle sert aujourd'hui principalement à stocker des configurations par serveur
(guild) et des fonctionnalités dynamiques (ex: réponses automatiques). D'autres
modules peuvent l'étendre.

## 1. 🎯 Philosophie

Objectifs :

- Simplicité : un fichier `.db` posé à côté du code, pas de conteneur à lancer
- Rapidité de prototypage : schéma défini dans le code (approche _code‑first_)
- Traçabilité : chaque évolution du schéma génère une migration SQL versionnée
- Portabilité : développement et production partagent la même techno (SQLite)

Pourquoi Drizzle ?

- API TypeScript fortement typée → autocomplétion et sécurité
- Migrations générées automatiquement à partir du schéma
- Pas de magie : les requêtes restent explicites et proches du SQL

📚 Documentation officielle :
[https://orm.drizzle.team/](https://orm.drizzle.team/)

## 2. 🧪 Développement vs 🏭 Production

Le fichier utilisé est défini par la variable d'environnement `DB_FILE_NAME`
(ex: `file:local.db`).

En développement :

1. Tu définies `DB_FILE_NAME=file:local.db` dans ton `.env`
2. Tu lances `npm run dev`
3. Le script exécute d'abord `db:migrate` (application des migrations
   manquantes). La base de données est créée si absente.
4. Puis le bot démarre avec `tsx watch`

👉 Donc si tu modifies le schéma sans générer de migration, le démarrage
échouera ou la BDD ne reflètera pas ton code.

Pour repartir de zéro en local :

```sh
rm local.db
npm run dev
```

Les migrations seront rejouées proprement.

## 3. 🛠️ Ouvrir Drizzle Studio

Drizzle Studio permet d'explorer et éditer la base locale (pratique pour
tester). Tu peux lancer Drizzle Studio avec la commande :

```sh
npx drizzle-kit studio
```

Cela ouvre une interface web locale.

⚠️ En production on ne modifie pas manuellement le schéma de la BDD : seuls les
scripts de migration la font évoluer.

## 4. 🧱 Schéma & migrations (approche code-first)

Le schéma central est dans `src/db/schema.ts`. Exemple actuel :

```ts
export const automaticResponses = sqliteTable("automatic_responses", {
  id: int("id").primaryKey({ autoIncrement: true }),
  guildId: text("guild_id"),
  configuration: text("configuration", { mode: "json" })
    .$type<{ triggers: string[]; responses: string[] }>()
    .notNull(),
  probability: int("probability").default(100).notNull(),
  createdAt: int("created_at", { mode: "timestamp" }).default(
    sql`(current_timestamp)`
  ),
  updatedAt: int("updated_at", { mode: "timestamp" }).$onUpdate(
    () => sql`(current_timestamp)`
  ),
});
```

Étapes pour ajouter/modifier une table :

1. Modifier `schema.ts`

2. Générer la migration :

   ```sh
   npm run db:generate
   ```

   → Produit un fichier `.sql` dans le dossier `drizzle/`

3. Vérifier le SQL généré

4. Appliquer (ou réappliquer après reset local) :

   ```sh
   npm run db:migrate
   ```

5. Lancer le bot (`npm run dev`) si nécessaire

> Référence : <https://orm.drizzle.team/docs/sql-schema-declaration>

Bonnes pratiques :

- Toujours générer une migration une fois le schéma modifié
- Nommer les colonnes de façon explicite (`guild_id`, `created_at`)
- Utiliser des valeurs par défaut côté DB quand cohérent (timestamps,
  probabilité…)
- Supprimer les migrations créées lors du développement, puis en créer une
  nouvelle avant d'ouvrir la PR (inutile de conserver toute l'historique des
  migrations intermédiaires dans le repo)

## 5. 🔍 Connexion & accès au client

Le client Drizzle est créé dans `src/db/index.ts` :

```ts
import { drizzle } from "drizzle-orm/libsql";
import * as schema from "./schema.js";
export const db = drizzle(process.env.DB_FILE_NAME, { schema });
```

Tu peux importer `db` partout où nécessaire :

```ts
import { db } from "@/db";
import { automaticResponses } from "@/db/schema";
```

Si `DB_FILE_NAME` n'est pas défini, une erreur est levée au démarrage → vérifier
ton `.env`.

## 6. 📥 Insérer des données

```ts
await db.insert(automaticResponses).values({
  guildId: "1234567890",
  configuration: { triggers: ["salut"], responses: ["Yo !"] },
  probability: 80,
});
```

Insertion multiple :

```ts
await db.insert(automaticResponses).values([
  {
    guildId: null,
    configuration: { triggers: ["ping"], responses: ["pong"] },
    probability: 100,
  },
  {
    guildId: "123",
    configuration: { triggers: ["hey"], responses: ["hey 👋"] },
    probability: 50,
  },
]);
```

> Référence : <https://orm.drizzle.team/docs/queries/insert>

## 7. 📤 Requêter / sélectionner

Vous pouvez utiliser la syntaxe proche de Prisma, utilisant l'objet "query" de
la base de données :

```ts
import { eq, and } from "drizzle-orm";

const rows = await db.query.automaticResponses.findMany({
  where: (table, { eq }) => eq(table.guildId, "123"),
  limit: 10,
});
```

> Référence : <https://orm.drizzle.team/docs/rqb>

Vous pouvez aussi utiliser la syntaxe plus proche du SQL.

```ts
const rows = await db
  .select()
  .from(automaticResponses)
  .where(eq(automaticResponses.guildId, "123"));
```

> Référence : <https://orm.drizzle.team/docs/select>

## 8. 📝 Mettre à jour

```ts
import { eq } from "drizzle-orm";
await db
  .update(automaticResponses)
  .set({ probability: 60 })
  .where(eq(automaticResponses.id, 42));
```

> Référence : <https://orm.drizzle.team/docs/queries/update>

## 9. 🗑️ Supprimer

```ts
import { eq } from "drizzle-orm";
await db.delete(automaticResponses).where(eq(automaticResponses.id, 42));
```

> Référence : <https://orm.drizzle.team/docs/queries/delete>

## 10. ❓ Dépannage rapide

| Problème                    | Cause probable                          | Solution                                    |
| --------------------------- | --------------------------------------- | ------------------------------------------- |
| "DB_FILE_NAME is not set"   | `.env` manquant                         | Copier `.env.example` → `.env`              |
| Table absente               | Migration non générée/appliquée         | `npm run db:generate && npm run db:migrate` |
| "no such table" après reset | Fichier supprimé mais pas de migrations | Re-générer puis migrer                      |
| Types TS incorrects         | Import manquant ou schéma non à jour    | Vérifier export dans `schema.ts`            |

## 11. 🔗 Pour aller plus loin

- Déclarations schema : <https://orm.drizzle.team/docs/sql-schema-declaration>
- Migrations : <https://orm.drizzle.team/docs/migrations>
- Requêtes : <https://orm.drizzle.team/docs/category/queries>
- Studio : <https://orm.drizzle.team/docs/studio>

→ Retour : [[Home]] | Contribution : [[Contribuer]]
