Ce guide décrit comment nous structurons les gros front-ends : un workspace, de nombreuses applications, de nombreuses équipes, et une règle pour chaque fichier. Nous le construisons avec **Nx** et **Angular**, nous gardons l'état partagé dans **NgRx**, et nous plaçons une **facade optionnelle** devant le store. Ensuite, nous montrons la même architecture, règle par règle, en **React avec Next.js** et en **Vue avec Nuxt**.

Les exemples sont écrits pour **Angular 22** avec NgRx 22, **React 19** avec Next.js 16, **TanStack Query** et **Zustand**, et **Vue 3.5** avec Nuxt 4.7 et **Pinia 4**.

Cette architecture n'est pas la nôtre. Son cœur a été élaboré et publié par **Manfred Steyer**, formateur et consultant Angular, Google Developer Expert pour Angular et la personne derrière [ANGULARarchitects](https://www.angulararchitects.io/). Son idée : découper un front-end **verticalement par domaine** et **horizontalement par type de bibliothèque**, ne laisser les domaines communiquer qu'à travers une API explicite, et confier ces frontières à un outil, pas à un wiki. La section 2 dit précisément ce qui vient de lui, ce qui vient de Nx et ce que nous avons ajouté.

Un petit exemple ne peut pas montrer pourquoi tout cela compte. Un domaine avec un seul store tient dans la tête de n'importe qui. Tous les exemples de cette page viennent donc d'un seul workspace réaliste : **Fleetline**, une plateforme de maintenance de flottes avec trois applications, neuf domaines, environ soixante-dix bibliothèques et cinq équipes. Il est présenté en section 5 et utilisé dans toutes les sections suivantes.

> Écrit pour les équipes qui ont déjà, ou auront bientôt, plus d'une application front-end, plus d'une équipe, ou plus d'environ 50 000 lignes de code front-end. En dessous de cette taille, lisez d'abord la section 16.4.

## 1. Pourquoi un front-end a besoin d'une architecture

Un front-end grandit toujours de la même façon. La première année, il y a une application et un dossier `src/app` avec `components`, `services` et `store`. La troisième année, le même projet ressemble en général à ceci :

- `shared/` contient trois cents fichiers, dont la moitié sont utilisés par une seule fonctionnalité ;
- un composant de billing importe un selector de maintenance parce qu'il était là ;
- le store racine a quarante clés de feature, et personne ne sait lesquelles une page utilise ;
- une deuxième application naît d'une copie de la première, parce qu'extraire du code est trop difficile ;
- une modification d'un helper de dates reconstruit et reteste tout le dépôt ;
- une nouvelle personne dans l'équipe, ou un agent de code, a besoin de plusieurs jours pour savoir où vit une fonctionnalité et ce qu'elle a le droit d'utiliser.

Rien de tout cela ne vient de mauvais développeurs. Cela vient de l'absence d'une réponse commune à deux questions : **où va ce fichier**, et **qui peut importer qui**. Sans réponse, c'est le dossier le plus proche qui gagne, et le dossier le plus proche est toujours `shared/`.

L'architecture de ce guide répond aux deux questions une fois pour toutes, pour chaque type de code front-end, et rend la réponse **mécanique** : une règle de lint refuse un import qui franchit une frontière, dans l'éditeur et en CI.

### 1.1. Objectifs

1. **Retrouvabilité.** Connaître le nom d'une fonctionnalité, c'est connaître son dossier, dans chaque application.
2. **Des changements locaux.** Une modification dans un domaine ne peut pas casser un autre domaine, car l'autre domaine ne voit pas ses détails internes.
3. **Un retour rapide à grande échelle.** La CI ne construit et ne teste que les bibliothèques touchées par une modification.
4. **Des équipes en parallèle.** Une équipe possède des domaines, pas des fichiers éparpillés dans `shared/`.
5. **Un état remplaçable.** Une fonctionnalité ne sait pas si ses données viennent de NgRx, d'un Signal Store, d'un cache ou du serveur.
6. **Un seul règlement pour trois frameworks.** Les applications Angular, React et Vue d'une même entreprise suivent la même structure, et le code sans framework est partagé entre elles.

### 1.2. Non-objectifs

- Elle ne choisit ni votre backend, ni votre design system, ni votre CSS.
- Elle n'exige pas de micro front-ends. Tout ici fonctionne dans une seule application déployable ; les micro front-ends sont une décision ultérieure et séparée.
- Elle ne remplace pas vos règles produit. Elle dit où vit le code et ce qu'il peut utiliser ; votre projet dit ce que le code doit faire.

## 2. D'où vient l'idée

L'architecture combine trois sources. Nous les citons parce que chacune mérite d'être lue dans l'original.

| Source | Ce qu'elle apporte |
|---|---|
| **Nx** (l'équipe Nrwl, *Enterprise Angular Monorepo Patterns*) | Le monorepo lui-même, des bibliothèques avec un `index.ts` public, et les types de bibliothèques classiques : `feature`, `ui`, `data-access`, `util`. Les tags sur les projets et la règle de lint `@nx/enforce-module-boundaries`. |
| **Manfred Steyer** (ANGULARarchitects, l'e-book *Enterprise Angular*, ses articles sur le design stratégique avec Nx) | L'application du Domain-Driven Design aux front-ends : **les domaines comme tranches verticales**, **les types de bibliothèques comme couches horizontales**, deux dimensions de tags (`domain:*` et `type:*`) vérifiées par un linter, une **bibliothèque API** comme seule porte entre domaines, et une **facade** entre l'UI et la gestion d'état. Plus tard aussi **Sheriff**, un vérificateur de frontières pour les projets sans Nx. |
| **NgRx** (et Redux avant lui) | Un store pour l'état partagé, des changements par actions et reducers purs, des effets de bord dans les effects, des lectures par selectors mémoïsés. |

Ce que nous avons décidé en plus, dans ce guide :

- un type `model` séparé pour les types sans framework et les fonctions de domaine pures, afin que les bibliothèques `ui` ne dépendent jamais de la gestion d'état ;
- un type `shell` à part entière (le `feature-shell` de Nx), qui possède les routes et les providers d'un domaine ;
- une troisième dimension de tags, `framework:*`, pour que des applications Angular, React et Vue vivent dans un même workspace et partagent le code `model` et `util` ;
- une quatrième dimension pour Next.js, `platform:server` et `platform:client` ;
- la règle de la section 10, qui dit quand une facade est rentable et quand s'en passer ;
- les transpositions React/Next et Vue/Nuxt des sections 12 et 13.

Quand un point de cette page contredit les articles d'origine, l'original fait référence pour l'idée ; cette page fait référence pour la manière dont nous l'appliquons.

## 3. L'architecture en une page

:::diagram fe-grid

```tree
apps/<app>/                         thin: bootstrap, root routes, root providers
libs/<domain>/feature-<use-case>/   smart components for one use case (a page or a flow)
libs/<domain>/ui-<name>/            presentational components: inputs in, events out
libs/<domain>/data-access/          state, effects, HTTP, facade
libs/<domain>/model/                types and pure domain functions, no framework
libs/<domain>/util-<name>/          technical helpers for this domain
libs/<domain>/api/                  the only thing other domains may import
libs/<domain>/feature-shell/        the domain's routes and providers
libs/shared/<type>-<name>/          used by every domain, knows none of them
```

Six phrases à retenir :

1. **Chaque bibliothèque a un domaine et un type**, écrits sous forme de tags, et ces tags décident de ce qu'elle peut importer.
2. **Les imports descendent l'échelle des types** : feature → ui, data-access → model → util. Jamais vers le haut, jamais de côté entre features.
3. **Un domaine ne voit un autre domaine qu'à travers sa bibliothèque `api`.** Tout le reste d'un domaine est privé.
4. **`shared` ne connaît aucun domaine.** Si un fichier « partagé » parle d'ordres de travail, il appartient à maintenance.
5. **Les composants ne parlent jamais à HTTP.** Les données passent par `data-access` ; la feature voit une facade ou des selectors, jamais une URL.
6. **Les applications sont fines.** Une app branche des routes et des providers ; les features vivent dans des bibliothèques, si bien qu'une deuxième app ne coûte rien.

## 4. Vocabulaire

| Terme | Signification |
|---|---|
| **Workspace** | Un dépôt Nx avec toutes les applications et bibliothèques. |
| **Application** | Un front-end déployable dans `apps/`. Ne contient presque pas de code. |
| **Bibliothèque** | Un dossier dans `libs/` avec son propre `project.json`, ses tags et un `index.ts` public. Importée uniquement par son alias de chemin, par exemple `@fleetline/maintenance/data-access`. |
| **Domaine** | Une partie du métier avec son propre langage et ses propres données : maintenance, flotte, facturation. On dit aussi bounded context. Un dossier dans `libs/`. |
| **Type** | Le rôle technique d'une bibliothèque : `feature`, `ui`, `data-access`, `model`, `util`, `api`, `shell`. |
| **API publique** | L'`index.ts` d'une bibliothèque. Ce qu'il n'exporte pas n'existe pas pour les autres bibliothèques. |
| **Facade** | Une petite classe, un hook ou un composable qu'une feature utilise à la place du store : l'état sous forme de signals ou de refs, les intentions sous forme de méthodes. |
| **Règle de frontière** | Une règle de lint qui lit les tags de deux bibliothèques et refuse un import que les tags n'autorisent pas. |

## 5. L'exemple : Fleetline

Fleetline gère la maintenance pour des entreprises qui exploitent des camions, des utilitaires et des bus. Les mécaniciens travaillent dans des dépôts ; les planificateurs répartissent le travail ; les clients réservent des interventions et paient des factures ; la finance et le support font tourner un back-office.

### 5.1. Applications

| Application | Utilisateurs | Framework dans ce guide |
|---|---|---|
| `ops-portal` | Planificateurs et mécaniciens dans les dépôts | Angular |
| `customer` | Clients de flotte : réservations, véhicules, factures | Angular (Next.js en section 12) |
| `backoffice` | Finance, support, administrateurs | Angular (Nuxt en section 13) |

### 5.2. Domaines et équipes

| Domaine | Possède | Équipe | Utilisé par les apps |
|---|---|---|---|
| `maintenance` | Ordres de travail, checklists, tableau de planification, SLA | Workshop | ops-portal, backoffice |
| `fleet` | Véhicules, kilométrage, historique d'entretien | Workshop | les trois |
| `inventory` | Pièces, stock par dépôt, réservations | Supply | ops-portal, backoffice |
| `booking` | Créneaux d'intervention, parcours de réservation, reprogrammation | Customer | customer, ops-portal |
| `billing` | Devis, factures, paiements | Finance | customer, backoffice |
| `customers` | Comptes, contrats, contacts | Customer | customer, backoffice |
| `identity` | Connexion, rôles, permissions | Platform | les trois |
| `notifications` | Boîte de réception dans l'app, préférences e-mail | Platform | les trois |
| `shared` | Design system, mise en page, configuration HTTP, dates, montants, tests | Platform | les trois |

Cinq équipes, environ trente-cinq développeurs front-end, environ 280 000 lignes de TypeScript. `CODEOWNERS` associe chaque dossier `libs/<domain>/` à son équipe, si bien qu'une pull request dans maintenance demande une revue à l'équipe Workshop et à personne d'autre.

### 5.3. Le workspace

```tree
fleetline/
├── apps/
│   ├── ops-portal/
│   ├── customer/
│   └── backoffice/
└── libs/
    ├── maintenance/
    │   ├── api/
    │   ├── feature-shell/
    │   ├── feature-work-orders/
    │   ├── feature-work-order-detail/
    │   ├── feature-planning-board/
    │   ├── feature-checklist-editor/
    │   ├── ui-work-order-card/
    │   ├── ui-checklist/
    │   ├── ui-planning-grid/
    │   ├── data-access/
    │   ├── model/
    │   └── util-sla/
    ├── fleet/
    │   ├── api/
    │   ├── feature-shell/
    │   ├── feature-vehicle-list/
    │   ├── feature-vehicle-detail/
    │   ├── ui-vehicle-badge/
    │   ├── ui-odometer-chart/
    │   ├── data-access/
    │   └── model/
    ├── inventory/
    ├── booking/
    ├── billing/
    ├── customers/
    ├── identity/
    ├── notifications/
    └── shared/
        ├── ui-design-system/
        ├── ui-layout/
        ├── data-access-http/
        ├── util-http/
        ├── util-date/
        ├── util-money/
        └── util-testing/
```

Maintenance compte à elle seule douze bibliothèques. C'est normal : une `feature-*` par cas d'usage, une `ui-*` par groupe cohérent de composants, une `data-access` et un `model` par domaine, jusqu'à ce qu'ils deviennent trop gros (section 16.3).

### 5.4. Un cas d'usage à travers les couches

La suite du guide suit un seul cas d'usage : **un planificateur ouvre les ordres de travail d'un dépôt, les filtre et assigne un mécanicien**. Il touche quatre bibliothèques de maintenance et une de fleet :

| Bibliothèque | Ce qu'elle apporte |
|---|---|
| `maintenance/feature-work-orders` | La page : lit la facade, affiche les cartes, transmet les clics |
| `maintenance/ui-work-order-card` | La carte et le filtre de statut, sans état, sans HTTP |
| `maintenance/data-access` | Feature NgRx, effects, client HTTP, facade |
| `maintenance/model` | `WorkOrder`, `WorkOrderFilter`, `matchesFilter`, `isOverdue` |
| `fleet/api` | `VehicleSummaryStore` : immatriculation et modèle pour un identifiant de véhicule |

## 6. Types de bibliothèques

Chaque type répond à une seule question. Si un fichier répond à deux, ce sont deux fichiers.

| Type | Question à laquelle il répond | Contient | Ne doit pas contenir |
|---|---|---|---|
| `feature` | Que fait ce cas d'usage ? | Pages routées, composants smart, branchement de la facade sur l'ui | Appels HTTP, composants visuels réutilisables |
| `ui` | À quoi ça ressemble ? | Composants de présentation, pipes, directives | Stores injectés, services avec état, HTTP |
| `data-access` | D'où viennent les données et comment changent-elles ? | Store, effects, clients d'API, facade, providers | Composants |
| `model` | Quels sont les termes et les règles du domaine ? | Types, enums, fonctions pures comme `isOverdue` | Imports de framework, quels qu'ils soient |
| `util` | De quels helpers techniques a-t-on besoin ? | Formatage, parsing, petits algorithmes | Termes du domaine, état de framework |
| `api` | Que peuvent utiliser les autres domaines ? | Réexports d'un sous-ensemble choisi du domaine | Sa propre logique |
| `shell` | Comment ce domaine est-il monté ? | Routes, providers au niveau des routes, guards | Logique métier |

### 6.1. Qui peut importer qui

| Depuis ↓ peut importer → | shell | feature | ui | data-access | model | util | api d'un autre domaine |
|---|---|---|---|---|---|---|---|
| **app** | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | – |
| **shell** | – | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| **feature** | – | – | ✓ | ✓ | ✓ | ✓ | ✓ |
| **api** | – | ✓ | ✓ | ✓ | ✓ | ✓ | – |
| **ui** | – | – | ✓ | – | ✓ | ✓ | – |
| **data-access** | – | – | – | ✓ | ✓ | ✓ | – |
| **model** | – | – | – | – | ✓ | ✓ | – |
| **util** | – | – | – | – | – | ✓ | – |

Trois lignes de ce tableau portent l'essentiel de la valeur :

- **feature → feature est interdit.** Deux pages qui ont besoin de la même chose la partagent via `ui` ou `data-access`. Les pages sont composées par le shell ou le routeur, pas en s'important l'une l'autre.
- **ui → data-access est interdit.** Un composant qui injecte un store n'est pas un composant de présentation. C'est à cause de cette règle que le type `WorkOrder` vit dans `model`, pas dans `data-access`.
- **model n'importe aucun framework.** `model` et `util` compilent aussi bien en Angular, React, Vue que Node. Dans un workspace mixte, c'est le code que l'on partage (section 8.3).

### 6.2. Quelle taille pour une bibliothèque

- **feature :** un cas d'usage, en général une route et ses enfants. `feature-work-orders`, pas `feature-maintenance`.
- **ui :** un groupe cohérent qui change ensemble. `ui-work-order-card` contient la carte, la puce de statut et le filtre de statut.
- **data-access :** une par domaine pour commencer. On la découpe par sous-domaine quand elle contient plus de trois ou quatre features de store ou que l'équipe se divise (`data-access-planning`, `data-access-work-orders`).
- **model :** un par domaine. Il est petit par nature.
- Si une bibliothèque n'a qu'un fichier, elle est probablement trop petite ; si son `index.ts` exporte plus d'une trentaine de symboles, elle est probablement trop grosse.

### 6.3. Les styles

Les styles obéissent aux mêmes frontières que le TypeScript, mais la règle de frontière ne les voit pas : Nx construit le graphe de dépendances à partir des imports TypeScript et JavaScript, et ignore les `@use` du SCSS. Les styles ont donc leurs quatre propres règles :

1. **Un composant n'a de styles que pour lui-même, dans un fichier à côté de lui.** Une bibliothèque ne définit jamais de classe globale, si bien que `.card` de maintenance et `.card` de billing ne peuvent pas entrer en collision.
2. **Le design system communique par des variables CSS.** Les tokens (couleurs, espacements, rayons, typographie) sont des custom properties de `shared/ui-design-system`. Les composants des domaines lisent `var(--ds-…)` et ne font pas de `@use` sur les fichiers SCSS d'autres bibliothèques.
3. **Seule l'application a des styles globaux :** reset, polices et tokens, en un seul endroit.
4. **Personne ne stylise l'intérieur du composant d'un autre.** Un composant qui doit pouvoir être personnalisé expose un input, une prop ou une variable CSS.

| | Angular | React / Next.js | Vue / Nuxt |
|---|---|---|---|
| Styles du composant | `styleUrl` avec l'encapsulation émulée par défaut | CSS Modules : `*.module.scss` | `<style scoped lang="scss">` |
| Styles globaux | `apps/<app>/src/styles.scss` | import dans le `app/layout.tsx` de l'application | `css` dans `nuxt.config.ts` |
| Interdit dans les bibliothèques | `::ng-deep`, `ViewEncapsulation.None` | `:global(...)`, import d'un `.css` ordinaire | `:deep(...)`, `<style>` sans `scoped` |

`libs/shared/ui-design-system/src/styles/tokens.scss`

```scss
:root {
  --ds-surface: #ffffff;
  --ds-text: #1b1f24;
  --ds-text-muted: #59636e;
  --ds-danger: #c62828;
  --ds-radius: 8px;
  --ds-space-2: 8px;
  --ds-space-3: 12px;
}
```

`libs/maintenance/ui-work-order-card/src/lib/work-order-card.component.scss`

```scss
.card {
  display: grid;
  gap: var(--ds-space-2);
  padding: var(--ds-space-3);
  border-radius: var(--ds-radius);
  background: var(--ds-surface);
  color: var(--ds-text);
}

.card--overdue {
  border-left: 4px solid var(--ds-danger);
}

.vehicle,
.due {
  color: var(--ds-text-muted);
}
```

En React, les mêmes règles CSS vont dans `work-order-card.module.scss`, et en Vue dans le bloc `<style scoped>` du composant. Stylelint en CI rejette les sélecteurs de la dernière ligne du tableau (`selector-disallowed-list`). La règle 2 est vérifiée par une seule commande `grep` en CI : un `@use` dans une bibliothèque de domaine ne peut pointer que vers des fichiers de la même bibliothèque, jamais vers l'alias `@fleetline/`.

## 7. Domaines et frontières

Un domaine est un dossier avec une porte explicite. À l'intérieur du dossier, les règles de types de la section 6 s'appliquent. Entre dossiers, une seule règle s'applique : **vous pouvez importer la bibliothèque `api` d'un autre domaine, et rien d'autre.**

### 7.1. La bibliothèque API

`fleet/api` décide de ce que fleet offre au reste de l'entreprise. Tout ce qui n'y figure pas est privé à l'équipe Workshop et peut changer sans demander l'avis de personne.

`libs/fleet/api/src/index.ts`

```ts
export type { VehicleSummary, VehicleId } from '@fleetline/fleet/model';
export { VehicleSummaryStore } from '@fleetline/fleet/data-access';
export { VehicleBadgeComponent } from '@fleetline/fleet/ui-vehicle-badge';
```

Le store qu'elle exporte est un NgRx Signal Store, alors que maintenance utilise le NgRx Store classique. Maintenance n'a pas besoin de le savoir ; elle ne voit que `VehicleSummaryStore`.

`libs/fleet/data-access/src/lib/vehicle-summary.store.ts`

```ts
import { inject } from '@angular/core';
import { patchState, signalStore, withMethods } from '@ngrx/signals';
import { upsertEntities, withEntities } from '@ngrx/signals/entities';
import { rxMethod } from '@ngrx/signals/rxjs-interop';
import { tapResponse } from '@ngrx/operators';
import { filter, map, mergeMap, pipe } from 'rxjs';
import type { VehicleSummary } from '@fleetline/fleet/model';
import { FleetApi } from './fleet.api';

export const VehicleSummaryStore = signalStore(
  { providedIn: 'root' },
  withEntities<VehicleSummary>(),
  withMethods((store, api = inject(FleetApi)) => ({
    ensureLoaded: rxMethod<readonly string[]>(
      pipe(
        map((ids) => [...new Set(ids)].filter((id) => !store.entityMap()[id])),
        filter((ids) => ids.length > 0),
        mergeMap((ids) =>
          api.summaries(ids).pipe(
            tapResponse({
              next: (vehicles) => patchState(store, upsertEntities(vehicles)),
              error: (error: unknown) => console.error('fleet summaries', error),
            }),
          ),
        ),
      ),
    ),
  })),
);
```

### 7.2. Shared est aussi un domaine

`shared` porte le tag `domain:shared` et ne peut importer que `domain:shared`. Il ne connaît aucun terme métier. Une règle simple pour les revues : si un fichier de `shared` contient un mot d'un domaine (ordre de travail, facture, véhicule), il part dans ce domaine.

### 7.3. Quand deux domaines ont besoin de la même chose

| Situation | Réponse |
|---|---|
| Billing affiche l'immatriculation d'un véhicule | Billing importe `fleet/api`. |
| Maintenance et inventory ont tous deux besoin de la liste des dépôts | Les dépôts sont un concept à part entière : un petit domaine `depots`, ou `fleet` les exporte dans son API. Pas `shared`. |
| Booking doit ouvrir un ordre de travail après une réservation | Booking appelle le backend ; le backend crée l'ordre de travail. Les domaines front-end n'orchestrent pas les écritures les uns des autres. |
| Deux domaines ont besoin du même sélecteur de date | C'est technique, pas métier : `shared/ui-design-system`. |
| Deux bibliothèques API veulent s'importer mutuellement | Les domaines sont mal découpés. Fusionnez-les ou déplacez le concept commun dans un troisième domaine. |

## 8. Faire respecter les règles

Une règle qui n'est pas vérifiée est une suggestion. Nx la vérifie avec des tags et une seule règle de lint.

### 8.1. Tags

Chaque `project.json` reçoit un tag `domain:*` et un tag `type:*`, et dans un workspace mixte un tag `framework:*`.

`libs/maintenance/data-access/project.json`

```json
{
  "name": "maintenance-data-access",
  "sourceRoot": "libs/maintenance/data-access/src",
  "projectType": "library",
  "tags": ["domain:maintenance", "type:data-access", "framework:angular"]
}
```

`libs/maintenance/model/project.json`

```json
{
  "name": "maintenance-model",
  "sourceRoot": "libs/maintenance/model/src",
  "projectType": "library",
  "tags": ["domain:maintenance", "type:model", "framework:agnostic"]
}
```

Les générateurs posent les tags à la création de la bibliothèque :

```bash
nx g @nx/angular:library --directory=libs/maintenance/feature-planning-board \
  --tags=domain:maintenance,type:feature,framework:angular
nx g @nx/js:library --directory=libs/maintenance/model \
  --tags=domain:maintenance,type:model,framework:agnostic --bundler=none
```

### 8.2. La règle de lint

`eslint.config.mjs`

```js
import nx from '@nx/eslint-plugin';

const domains = [
  'maintenance', 'fleet', 'inventory', 'booking',
  'billing', 'customers', 'identity', 'notifications',
];

const types = {
  app: ['shell', 'feature', 'ui', 'data-access', 'model', 'util'],
  shell: ['feature', 'ui', 'data-access', 'model', 'util', 'api'],
  feature: ['ui', 'data-access', 'model', 'util', 'api'],
  api: ['feature', 'ui', 'data-access', 'model', 'util'],
  ui: ['ui', 'model', 'util'],
  'data-access': ['data-access', 'model', 'util'],
  model: ['model', 'util'],
  util: ['util'],
};

export default [
  ...nx.configs['flat/base'],
  ...nx.configs['flat/typescript'],
  ...nx.configs['flat/javascript'],
  {
    files: ['**/*.ts', '**/*.tsx', '**/*.js', '**/*.vue'],
    rules: {
      '@nx/enforce-module-boundaries': [
        'error',
        {
          enforceBuildableLibDependency: true,
          banTransitiveDependencies: true,
          depConstraints: [
            ...Object.entries(types).map(([type, allowed]) => ({
              sourceTag: `type:${type}`,
              onlyDependOnLibsWithTags: allowed.map((t) => `type:${t}`),
            })),
            { sourceTag: 'domain:shared', onlyDependOnLibsWithTags: ['domain:shared'] },
            ...domains.map((domain) => ({
              sourceTag: `domain:${domain}`,
              onlyDependOnLibsWithTags: [`domain:${domain}`, 'domain:shared', 'type:api'],
            })),
            { sourceTag: 'framework:agnostic', onlyDependOnLibsWithTags: ['framework:agnostic'] },
            { sourceTag: 'framework:angular', onlyDependOnLibsWithTags: ['framework:angular', 'framework:agnostic'] },
            { sourceTag: 'framework:react', onlyDependOnLibsWithTags: ['framework:react', 'framework:agnostic'] },
            { sourceTag: 'framework:vue', onlyDependOnLibsWithTags: ['framework:vue', 'framework:agnostic'] },
            { sourceTag: 'platform:client', notDependOnLibsWithTags: ['platform:server'] },
          ],
        },
      ],
    },
  },
];
```

Comment les dimensions se combinent : un import doit satisfaire **toutes** les contraintes de tous les tags de la bibliothèque qui importe. Une feature de maintenance peut importer `fleet/api`, parce que sa règle de type autorise `type:api` et que sa règle de domaine autorise `type:api`. Elle ne peut pas importer `fleet/data-access` : la règle de type autoriserait `data-access`, mais la règle de domaine n'autorise pas `domain:fleet`. Une bibliothèque `ui` de maintenance ne peut pas non plus importer `fleet/api` : la règle de domaine l'autoriserait, mais pas la règle de type.

La même règle refuse aussi les imports relatifs vers une autre bibliothèque, les imports des détails internes d'une bibliothèque au lieu de son `index.ts`, et les dépendances circulaires entre bibliothèques.

### 8.3. La dimension framework

L'application `customer` de Fleetline pourrait passer à Next.js, et `backoffice` à Nuxt, sans déplacer une seule bibliothèque `model` ou `util`. Celles-ci portent le tag `framework:agnostic` et ne peuvent importer que du code agnostique, si bien que `matchesFilter` et `isOverdue` sont la même fonction dans les trois apps. Une bibliothèque React qui tente d'importer une bibliothèque `ui` Angular échoue au lint.

### 8.4. Sans Nx : Sheriff

Toutes les équipes n'utilisent pas Nx. **Sheriff**, de la même équipe ANGULARarchitects, applique les mêmes règles de tags à l'intérieur d'un seul projet TypeScript, par dossier au lieu de par bibliothèque. Il convient à une application Next.js ou Nuxt qui veut les frontières avant de vouloir un monorepo.

`sheriff.config.ts`

```ts
import { sameTag, type SheriffConfig } from '@softarc/sheriff-core';

export const config: SheriffConfig = {
  modules: {
    'src/domains/<domain>': {
      'feature-<name>': ['domain:<domain>', 'type:feature'],
      'ui-<name>': ['domain:<domain>', 'type:ui'],
      'data-access': ['domain:<domain>', 'type:data-access'],
      model: ['domain:<domain>', 'type:model'],
      api: ['domain:<domain>', 'type:api'],
    },
    'src/shared/ui-<name>': ['domain:shared', 'type:ui'],
    'src/shared/util-<name>': ['domain:shared', 'type:util'],
  },
  depRules: {
    root: ['type:feature', 'type:ui', 'type:data-access', 'type:model', 'type:util', 'domain:shared'],
    'domain:*': [sameTag, 'domain:shared', 'type:api'],
    'type:feature': ['type:ui', 'type:data-access', 'type:model', 'type:util', 'type:api'],
    'type:api': ['type:feature', 'type:ui', 'type:data-access', 'type:model', 'type:util'],
    'type:ui': ['type:ui', 'type:model', 'type:util'],
    'type:data-access': ['type:data-access', 'type:model', 'type:util'],
    'type:model': ['type:model', 'type:util'],
    'type:util': ['type:util'],
  },
};
```

### 8.5. En CI

```bash
nx affected -t lint typecheck test build --base=origin/main
nx graph --affected
```

Comme le graphe de dépendances est explicite, une modification dans `maintenance/ui-checklist` lance le lint, les tests et le build des bibliothèques et applications qui en dépendent, et de rien d'autre. Chez Fleetline, une pull request typique touche un domaine et exécute un cinquième du workspace. Avec le cache distant, une bibliothèque inchangée n'est jamais reconstruite, sur aucune machine.

## 9. L'état avec NgRx

`maintenance/data-access` contient tout ce qui concerne l'origine des ordres de travail et la façon dont ils changent. Cette section la montre en entier. Chaque fichier a une seule tâche.

```tree
libs/maintenance/data-access/src/
├── index.ts
└── lib/
    ├── work-orders.api.ts
    ├── work-orders.events.ts
    ├── work-orders.feature.ts
    ├── work-orders.effects.ts
    ├── work-orders.facade.ts
    └── work-orders.providers.ts
```

### 9.1. Le model

Le model est sans framework et vit dans sa propre bibliothèque, pour que les bibliothèques `ui`, les tests et les versions React et Vue puissent l'utiliser.

`libs/maintenance/model/src/lib/work-order.ts`

```ts
export type WorkOrderStatus = 'open' | 'scheduled' | 'in-progress' | 'waiting-parts' | 'done';
export type WorkOrderPriority = 'low' | 'normal' | 'urgent';

export interface WorkOrder {
  id: string;
  vehicleId: string;
  depotId: string;
  title: string;
  status: WorkOrderStatus;
  priority: WorkOrderPriority;
  dueAt: string;
  assigneeId: string | null;
}

export interface WorkOrderFilter {
  depotId: string;
  status: WorkOrderStatus | 'all';
  query: string;
}

export const emptyFilter: WorkOrderFilter = { depotId: '', status: 'all', query: '' };

export function matchesFilter(order: WorkOrder, filter: WorkOrderFilter): boolean {
  const query = filter.query.trim().toLowerCase();
  return (
    (filter.status === 'all' || order.status === filter.status) &&
    (query === '' || order.title.toLowerCase().includes(query))
  );
}

export function isOverdue(order: WorkOrder, now: Date): boolean {
  return order.status !== 'done' && new Date(order.dueAt).getTime() < now.getTime();
}

export function byDueDate(a: WorkOrder, b: WorkOrder): number {
  return a.dueAt.localeCompare(b.dueAt);
}
```

### 9.2. Les événements

Les actions sont nommées d'après **ce qui s'est passé**, et regroupées selon **l'endroit où c'est arrivé**. La page signale des événements ; elle n'émet pas de commandes comme `loadWorkOrders`.

`libs/maintenance/data-access/src/lib/work-orders.events.ts`

```ts
import { createActionGroup, props } from '@ngrx/store';
import type { WorkOrder, WorkOrderFilter } from '@fleetline/maintenance/model';

export const workOrdersPage = createActionGroup({
  source: 'Work Orders Page',
  events: {
    opened: props<{ depotId: string }>(),
    filterChanged: props<{ filter: Partial<Omit<WorkOrderFilter, 'depotId'>> }>(),
    assigneeChosen: props<{ id: string; assigneeId: string; previousAssigneeId: string | null }>(),
  },
});

export const workOrdersApi = createActionGroup({
  source: 'Work Orders API',
  events: {
    loadSucceeded: props<{ workOrders: WorkOrder[] }>(),
    loadFailed: props<{ error: string }>(),
    assignSucceeded: props<{ workOrder: WorkOrder }>(),
    assignFailed: props<{ id: string; previousAssigneeId: string | null; error: string }>(),
  },
});
```

### 9.3. La feature : état, reducer, selectors

`libs/maintenance/data-access/src/lib/work-orders.feature.ts`

```ts
import { createEntityAdapter, type EntityState } from '@ngrx/entity';
import { createFeature, createReducer, createSelector, on } from '@ngrx/store';
import {
  byDueDate, emptyFilter, isOverdue, matchesFilter,
  type WorkOrder, type WorkOrderFilter,
} from '@fleetline/maintenance/model';
import { workOrdersApi, workOrdersPage } from './work-orders.events';

interface WorkOrdersState extends EntityState<WorkOrder> {
  filter: WorkOrderFilter;
  loading: boolean;
  error: string | null;
}

const adapter = createEntityAdapter<WorkOrder>({ sortComparer: byDueDate });

const initialState: WorkOrdersState = adapter.getInitialState({
  filter: emptyFilter,
  loading: false,
  error: null,
});

export const workOrdersFeature = createFeature({
  name: 'workOrders',
  reducer: createReducer(
    initialState,
    on(workOrdersPage.opened, (state, { depotId }) => ({
      ...adapter.removeAll(state),
      filter: { ...emptyFilter, depotId },
      loading: true,
      error: null,
    })),
    on(workOrdersPage.filterChanged, (state, { filter }) => ({
      ...state,
      filter: { ...state.filter, ...filter },
    })),
    on(workOrdersPage.assigneeChosen, (state, { id, assigneeId }) =>
      adapter.updateOne({ id, changes: { assigneeId } }, state),
    ),
    on(workOrdersApi.loadSucceeded, (state, { workOrders }) =>
      adapter.setAll(workOrders, { ...state, loading: false }),
    ),
    on(workOrdersApi.loadFailed, (state, { error }) => ({ ...state, loading: false, error })),
    on(workOrdersApi.assignSucceeded, (state, { workOrder }) => adapter.upsertOne(workOrder, state)),
    on(workOrdersApi.assignFailed, (state, { id, previousAssigneeId, error }) =>
      adapter.updateOne({ id, changes: { assigneeId: previousAssigneeId } }, { ...state, error }),
    ),
  ),
  extraSelectors: ({ selectWorkOrdersState, selectFilter }) => {
    const { selectAll } = adapter.getSelectors(selectWorkOrdersState);
    const selectVisible = createSelector(selectAll, selectFilter, (orders, filter) =>
      orders.filter((order) => matchesFilter(order, filter)),
    );
    const selectOverdueCount = createSelector(
      selectAll,
      (orders) => orders.filter((order) => isOverdue(order, new Date())).length,
    );
    return { selectAll, selectVisible, selectOverdueCount };
  },
});
```

L'assignation est **optimiste** : le reducer applique `assigneeChosen` immédiatement, et `assignFailed` remet le mécanicien précédent. La valeur précédente voyage dans l'événement, car au moment où l'effect s'exécute, l'état contient déjà la nouvelle.

### 9.4. HTTP et effects

`libs/maintenance/data-access/src/lib/work-orders.api.ts`

```ts
import { HttpClient } from '@angular/common/http';
import { inject, Service } from '@angular/core';
import { API_BASE_URL } from '@fleetline/shared/data-access-http';
import type { WorkOrder } from '@fleetline/maintenance/model';

@Service()
export class WorkOrdersHttp {
  private readonly http = inject(HttpClient);
  private readonly baseUrl = inject(API_BASE_URL);

  list(depotId: string) {
    return this.http.get<WorkOrder[]>(`${this.baseUrl}/depots/${depotId}/work-orders`);
  }

  assign(id: string, assigneeId: string) {
    return this.http.put<WorkOrder>(`${this.baseUrl}/work-orders/${id}/assignee`, { assigneeId });
  }
}
```

`@Service()` d'Angular 22 est une écriture plus courte de `@Injectable({ providedIn: 'root' })` ; il obtient ses dépendances uniquement par `inject()`. `HttpClient` utilise par défaut la Fetch API, la configuration n'a donc pas besoin de `withFetch()`. `toErrorMessage` vit dans `shared/util-http`, une bibliothèque sans framework que les versions React et Vue utilisent aussi.

`libs/maintenance/data-access/src/lib/work-orders.effects.ts`

```ts
import { inject } from '@angular/core';
import { Actions, createEffect, ofType } from '@ngrx/effects';
import { catchError, map, mergeMap, of, switchMap } from 'rxjs';
import { toErrorMessage } from '@fleetline/shared/util-http';
import { WorkOrdersHttp } from './work-orders.api';
import { workOrdersApi, workOrdersPage } from './work-orders.events';

export const loadWorkOrders = createEffect(
  (actions$ = inject(Actions), http = inject(WorkOrdersHttp)) =>
    actions$.pipe(
      ofType(workOrdersPage.opened),
      switchMap(({ depotId }) =>
        http.list(depotId).pipe(
          map((workOrders) => workOrdersApi.loadSucceeded({ workOrders })),
          catchError((error: unknown) => of(workOrdersApi.loadFailed({ error: toErrorMessage(error) }))),
        ),
      ),
    ),
  { functional: true },
);

export const assignWorkOrder = createEffect(
  (actions$ = inject(Actions), http = inject(WorkOrdersHttp)) =>
    actions$.pipe(
      ofType(workOrdersPage.assigneeChosen),
      mergeMap(({ id, assigneeId, previousAssigneeId }) =>
        http.assign(id, assigneeId).pipe(
          map((workOrder) => workOrdersApi.assignSucceeded({ workOrder })),
          catchError((error: unknown) =>
            of(workOrdersApi.assignFailed({ id, previousAssigneeId, error: toErrorMessage(error) })),
          ),
        ),
      ),
    ),
  { functional: true },
);
```

`switchMap` pour le chargement (un dépôt plus récent annule la requête précédente), `mergeMap` pour les assignations (deux assignations sur deux cartes doivent toutes deux aboutir).

### 9.5. Providers

La feature du store est enregistrée sur la route du domaine, pas à la racine de l'application. Le store racine reste vide jusqu'à ce qu'un planificateur ouvre maintenance, et son code est chargé en lazy loading avec la route.

`libs/maintenance/data-access/src/lib/work-orders.providers.ts`

```ts
import { makeEnvironmentProviders, type EnvironmentProviders } from '@angular/core';
import { provideEffects } from '@ngrx/effects';
import { provideState } from '@ngrx/store';
import * as workOrderEffects from './work-orders.effects';
import { workOrdersFeature } from './work-orders.feature';
import { WorkOrdersFacade } from './work-orders.facade';

export function provideWorkOrders(): EnvironmentProviders {
  return makeEnvironmentProviders([
    provideState(workOrdersFeature),
    provideEffects(workOrderEffects),
    WorkOrdersFacade,
  ]);
}
```

### 9.6. L'API publique de data-access

`libs/maintenance/data-access/src/index.ts`

```ts
export { provideWorkOrders } from './lib/work-orders.providers';
export { WorkOrdersFacade } from './lib/work-orders.facade';
```

Deux exports. Les actions, le reducer, les selectors et le client HTTP sont privés. Chaque feature de maintenance passe par la facade, et l'équipe Workshop peut restructurer le store sans toucher à un seul composant.

## 10. La facade, et quand s'en passer

:::diagram fe-flow

Une facade est un objet fin entre les features et la gestion d'état. Elle expose un **état** (des signals en Angular, des valeurs en React, des refs en Vue) et des **intentions** (des méthodes). Elle ne contient aucune logique : chaque méthode dispatche exactement un événement, et chaque propriété est exactement un selector.

`libs/maintenance/data-access/src/lib/work-orders.facade.ts`

```ts
import { inject, Service } from '@angular/core';
import { Store } from '@ngrx/store';
import type { WorkOrder, WorkOrderFilter } from '@fleetline/maintenance/model';
import { workOrdersPage } from './work-orders.events';
import { workOrdersFeature } from './work-orders.feature';

@Service({ autoProvided: false })
export class WorkOrdersFacade {
  private readonly store = inject(Store);

  readonly visible = this.store.selectSignal(workOrdersFeature.selectVisible);
  readonly overdueCount = this.store.selectSignal(workOrdersFeature.selectOverdueCount);
  readonly filter = this.store.selectSignal(workOrdersFeature.selectFilter);
  readonly loading = this.store.selectSignal(workOrdersFeature.selectLoading);
  readonly error = this.store.selectSignal(workOrdersFeature.selectError);

  open(depotId: string): void {
    this.store.dispatch(workOrdersPage.opened({ depotId }));
  }

  filterBy(filter: Partial<Omit<WorkOrderFilter, 'depotId'>>): void {
    this.store.dispatch(workOrdersPage.filterChanged({ filter }));
  }

  assign(order: WorkOrder, assigneeId: string): void {
    this.store.dispatch(
      workOrdersPage.assigneeChosen({ id: order.id, assigneeId, previousAssigneeId: order.assigneeId }),
    );
  }
}
```

`autoProvided: false` désactive la fourniture dans `root`. La facade est fournie par `provideWorkOrders()`, elle existe donc exactement là où existe sa feature de store.

### 10.1. Pourquoi une facade

- **Un état remplaçable.** Le jour où les ordres de travail passent du NgRx Store à un Signal Store ou à un cache serveur, la facade change et aucun composant ne change. Fleetline a fait exactement cela pour `fleet` (section 7.1).
- **Une petite surface.** Une feature voit six membres au lieu de quatorze actions et neuf selectors.
- **Des tests faciles.** Un test de feature fournit un faux objet de même forme (section 15).
- **La même forme dans chaque framework.** La classe ici, `useWorkOrders()` en React et en Vue : le code des features se lit presque pareil dans les trois (section 14).

### 10.2. Pourquoi la facade est optionnelle

La communauté NgRx a un bon argument contre les facades : les actions doivent décrire des événements (*« mécanicien choisi sur la page des ordres de travail »*), et une facade avec une méthode `assign()` pousse à penser en commandes. Une facade qui dispatche trois actions d'affilée, ou qui contient de la logique, masque le journal d'événements qui rend NgRx débogable.

Dans notre variante, la facade est donc une règle avec conditions :

| Utilisez une facade quand | Passez-vous-en quand |
|---|---|
| plus d'une feature utilise le même état | une feature possède une petite feature de store |
| l'implémentation de l'état peut changer (Store ↔ Signal Store ↔ cache serveur) | l'état est local à un composant : utilisez un Signal Store ou de simples signals dans le composant |
| les données sont offertes à un autre domaine via `api` | l'équipe préfère dispatcher les événements directement et le domaine est petit |
| la base de code est partagée avec des équipes React ou Vue | |

Deux règles quand vous en utilisez une :

1. **Les noms de méthodes gardent l'événement.** `assign()` dispatche `assigneeChosen` depuis la source `Work Orders Page`. Si deux pages peuvent assigner, chaque page a son propre événement ; la facade a deux méthodes ou un paramètre `source`, jamais un `update()` générique.
2. **Aucune logique.** Pas de `if`, pas de boucle, pas d'appel HTTP. S'il faut une décision, elle appartient à un reducer, un selector ou un effect.

Sans facade, l'`index.ts` de `data-access` exporte à la place les événements de la page et les selectors, et le composant appelle lui-même `store.dispatch()` et `store.selectSignal()`. Les deux formes respectent les règles de frontières ; choisissez-en une par domaine et écrivez-la dans le README du domaine.

## 11. Angular de bout en bout

Une fois `data-access` en place, les bibliothèques restantes sont courtes.

Le workspace Angular avec tous les fichiers de ce cas d'usage. Chaque bibliothèque a aussi son propre `project.json` et son `tsconfig.json` ; l'arbre ne les montre que pour l'application et pour `data-access`.

```tree
fleetline/
├── nx.json
├── package.json
├── tsconfig.base.json
├── eslint.config.mjs
├── apps/
│   └── ops-portal/
│       ├── project.json
│       ├── tsconfig.json
│       └── src/
│           ├── main.ts
│           ├── index.html
│           ├── styles.scss
│           ├── environments/
│           │   └── environment.ts
│           └── app/
│               ├── app.config.ts
│               └── app.routes.ts
└── libs/
    ├── maintenance/
    │   ├── feature-shell/
    │   │   └── src/
    │   │       ├── index.ts
    │   │       └── lib/
    │   │           └── maintenance.routes.ts
    │   ├── feature-work-orders/
    │   │   └── src/
    │   │       ├── index.ts
    │   │       └── lib/
    │   │           ├── work-orders-page.component.ts
    │   │           └── work-orders-page.component.spec.ts
    │   ├── ui-work-order-card/
    │   │   └── src/
    │   │       ├── index.ts
    │   │       └── lib/
    │   │           ├── work-order-card.component.ts
    │   │           ├── work-order-card.component.scss
    │   │           └── status-filter.component.ts
    │   ├── data-access/
    │   │   ├── project.json
    │   │   ├── tsconfig.json
    │   │   └── src/
    │   │       ├── index.ts
    │   │       └── lib/
    │   │           ├── work-orders.api.ts
    │   │           ├── work-orders.events.ts
    │   │           ├── work-orders.feature.ts
    │   │           ├── work-orders.feature.spec.ts
    │   │           ├── work-orders.effects.ts
    │   │           ├── work-orders.facade.ts
    │   │           └── work-orders.providers.ts
    │   └── model/
    │       ├── src/
    │       │   ├── index.ts
    │       │   └── lib/
    │       │       ├── work-order.ts
    │       │       └── work-order.spec.ts
    │       └── testing/
    │           └── src/
    │               └── index.ts
    ├── fleet/
    │   ├── api/
    │   │   └── src/
    │   │       └── index.ts
    │   └── data-access/
    │       └── src/
    │           └── lib/
    │               ├── fleet.api.ts
    │               └── vehicle-summary.store.ts
    ├── identity/
    │   ├── api/
    │   └── data-access/
    └── shared/
        ├── ui-design-system/
        ├── ui-layout/
        ├── data-access-http/
        ├── util-http/
        └── util-date/
```

### 11.1. La bibliothèque ui

`libs/maintenance/ui-work-order-card/src/lib/work-order-card.component.ts`

```ts
import { Component, computed, input, output } from '@angular/core';
import { isOverdue, type WorkOrder } from '@fleetline/maintenance/model';
import { BadgeComponent, MechanicPickerComponent } from '@fleetline/shared/ui-design-system';
import { RelativeDatePipe } from '@fleetline/shared/util-date';

@Component({
  selector: 'mnt-work-order-card',
  imports: [BadgeComponent, MechanicPickerComponent, RelativeDatePipe],
  styleUrl: './work-order-card.component.scss',
  template: `
    <article class="card" [class.card--overdue]="overdue()">
      <header>
        <h3>{{ workOrder().title }}</h3>
        <ds-badge [tone]="workOrder().priority === 'urgent' ? 'danger' : 'neutral'">
          {{ workOrder().priority }}
        </ds-badge>
      </header>
      <p class="vehicle">{{ vehicleLabel() }}</p>
      <p class="due">{{ workOrder().dueAt | relativeDate }}</p>
      <ds-mechanic-picker
        [depotId]="workOrder().depotId"
        [value]="workOrder().assigneeId"
        (valueChange)="assign.emit($event)"
      />
    </article>
  `,
})
export class WorkOrderCardComponent {
  readonly workOrder = input.required<WorkOrder>();
  readonly vehicleLabel = input('');
  readonly assign = output<string>();

  protected readonly overdue = computed(() => isOverdue(this.workOrder(), new Date()));
}
```

La carte connaît `WorkOrder`, parce que `model` est autorisé. Elle reçoit `vehicleLabel` sous forme de chaîne, parce qu'une bibliothèque `ui` de maintenance ne peut pas importer `fleet/api`. Dans Angular 22, `OnPush` est la stratégie de détection des changements par défaut, les composants ne la déclarent donc pas ; les styles de la section 6.3 arrivent par `styleUrl`.

### 11.2. La bibliothèque feature

`libs/maintenance/feature-work-orders/src/lib/work-orders-page.component.ts`

```ts
import { Component, computed, effect, inject, input } from '@angular/core';
import { WorkOrdersFacade } from '@fleetline/maintenance/data-access';
import { StatusFilterComponent, WorkOrderCardComponent } from '@fleetline/maintenance/ui-work-order-card';
import { VehicleSummaryStore } from '@fleetline/fleet/api';
import { EmptyStateComponent, SpinnerComponent } from '@fleetline/shared/ui-design-system';

@Component({
  selector: 'mnt-work-orders-page',
  imports: [StatusFilterComponent, WorkOrderCardComponent, EmptyStateComponent, SpinnerComponent],
  template: `
    <h1>Work orders <small>{{ facade.overdueCount() }} overdue</small></h1>

    <mnt-status-filter
      [status]="facade.filter().status"
      [query]="facade.filter().query"
      (statusChange)="facade.filterBy({ status: $event })"
      (queryChange)="facade.filterBy({ query: $event })"
    />

    @if (facade.loading()) {
      <ds-spinner />
    } @else {
      @for (order of facade.visible(); track order.id) {
        <mnt-work-order-card
          [workOrder]="order"
          [vehicleLabel]="vehicles.entityMap()[order.vehicleId]?.plate ?? ''"
          (assign)="facade.assign(order, $event)"
        />
      } @empty {
        <ds-empty-state title="No work orders match this filter" />
      }
    }
  `,
})
export class WorkOrdersPageComponent {
  readonly depotId = input.required<string>();

  protected readonly facade = inject(WorkOrdersFacade);
  protected readonly vehicles = inject(VehicleSummaryStore);

  constructor() {
    effect(() => this.facade.open(this.depotId()));
    this.vehicles.ensureLoaded(computed(() => this.facade.visible().map((order) => order.vehicleId)));
  }
}
```

`depotId` vient du paramètre de route grâce à `withComponentInputBinding()`. `ensureLoaded` est un `rxMethod` et accepte un signal : chaque fois que la liste visible change, fleet charge en une seule requête les immatriculations qu'il n'a pas encore.

### 11.3. Le shell

`libs/maintenance/feature-shell/src/lib/maintenance.routes.ts`

```ts
import type { Routes } from '@angular/router';
import { provideWorkOrders } from '@fleetline/maintenance/data-access';
import { requirePermission } from '@fleetline/identity/api';

export const maintenanceRoutes: Routes = [
  {
    path: '',
    providers: [provideWorkOrders()],
    canActivate: [requirePermission('maintenance:read')],
    children: [
      {
        path: 'depots/:depotId/work-orders',
        loadComponent: () =>
          import('@fleetline/maintenance/feature-work-orders').then((m) => m.WorkOrdersPageComponent),
      },
      {
        path: 'work-orders/:workOrderId',
        loadComponent: () =>
          import('@fleetline/maintenance/feature-work-order-detail').then((m) => m.WorkOrderDetailPageComponent),
      },
      {
        path: 'planning',
        loadChildren: () =>
          import('@fleetline/maintenance/feature-planning-board').then((m) => m.planningRoutes),
      },
    ],
  },
];
```

Le shell importe `identity/api` pour le guard de permission. Les guards, comme les immatriculations venant de fleet, sont une préoccupation transverse aux domaines : un shell peut donc utiliser l'API d'un autre domaine, tout comme une feature (section 6.1). Tout le reste de ce dont le shell a besoin vient de son propre domaine.

### 11.4. L'application

`apps/ops-portal/src/app/app.routes.ts`

```ts
import type { Routes } from '@angular/router';
import { authGuard } from '@fleetline/identity/data-access';
import { AppLayoutComponent } from '@fleetline/shared/ui-layout';

export const appRoutes: Routes = [
  {
    path: '',
    component: AppLayoutComponent,
    canActivate: [authGuard],
    children: [
      { path: 'maintenance', loadChildren: () => import('@fleetline/maintenance/feature-shell').then((m) => m.maintenanceRoutes) },
      { path: 'fleet', loadChildren: () => import('@fleetline/fleet/feature-shell').then((m) => m.fleetRoutes) },
      { path: 'inventory', loadChildren: () => import('@fleetline/inventory/feature-shell').then((m) => m.inventoryRoutes) },
      { path: 'inbox', loadChildren: () => import('@fleetline/notifications/feature-shell').then((m) => m.inboxRoutes) },
      { path: '', pathMatch: 'full', redirectTo: 'maintenance/planning' },
    ],
  },
];
```

`apps/ops-portal/src/app/app.config.ts`

```ts
import type { ApplicationConfig } from '@angular/core';
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { provideRouter, withComponentInputBinding } from '@angular/router';
import { provideEffects } from '@ngrx/effects';
import { provideStore } from '@ngrx/store';
import { provideStoreDevtools } from '@ngrx/store-devtools';
import { authInterceptor } from '@fleetline/identity/data-access';
import { API_BASE_URL } from '@fleetline/shared/data-access-http';
import { environment } from '../environments/environment';
import { appRoutes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(appRoutes, withComponentInputBinding()),
    provideHttpClient(withInterceptors([authInterceptor])),
    provideStore(),
    provideEffects(),
    provideStoreDevtools({ maxAge: 50 }),
    { provide: API_BASE_URL, useValue: environment.apiUrl },
  ],
};
```

Une nouvelle application Angular 22 fonctionne sans zone.js, et `HttpClient` s'appuie sur la Fetch API, la configuration n'a donc besoin ni de `provideZonelessChangeDetection()`, ni de `withFetch()`. C'est toute l'application : deux fichiers et un `environment`. `backoffice` monte le même `maintenance/feature-shell` avec un autre layout. Une troisième application prendrait un après-midi.

## 12. React et Next.js

L'architecture ne dépend pas d'Angular. Bibliothèques, types, domaines, tags et règle de lint restent les mêmes ; Nx génère les projets React et Next.js avec `@nx/react` et `@nx/next`. Ce qui change, c'est la façon d'implémenter chaque type de bibliothèque, et Next.js ajoute une nouvelle dimension : le code qui ne s'exécute que sur le serveur.

Nous séparons l'état en deux sortes. L'**état serveur**, c'est-à-dire les données dont le backend est propriétaire (la liste des ordres de travail), est gardé par **TanStack Query**. L'**état client**, c'est-à-dire ce qui n'existe que dans le navigateur (critères de filtre, sélections, brouillons), est gardé par **Zustand**. Les deux sont privés à `data-access`, et la feature ne voit que la facade.

Le même workspace avec une application Next.js et tous les fichiers de ce cas d'usage :

```tree
fleetline/
├── nx.json
├── package.json
├── tsconfig.base.json
├── eslint.config.mjs
├── apps/
│   └── customer/
│       ├── project.json
│       ├── next.config.js
│       ├── tsconfig.json
│       ├── public/
│       └── app/
│           ├── layout.tsx
│           ├── page.tsx
│           └── maintenance/
│               ├── layout.tsx
│               └── depots/
│                   └── [depotId]/
│                       └── work-orders/
│                           ├── page.tsx
│                           └── loading.tsx
└── libs/
    ├── maintenance/
    │   ├── feature-shell/
    │   │   └── src/
    │   │       ├── index.ts
    │   │       └── lib/
    │   │           └── maintenance-layout.tsx
    │   ├── feature-work-orders/
    │   │   └── src/
    │   │       ├── index.ts
    │   │       └── lib/
    │   │           ├── work-orders-route.tsx
    │   │           ├── work-orders-page.tsx
    │   │           └── work-orders-page.spec.tsx
    │   ├── ui-work-order-card/
    │   │   └── src/
    │   │       ├── index.ts
    │   │       └── lib/
    │   │           ├── work-order-card.tsx
    │   │           ├── work-order-card.module.scss
    │   │           └── status-filter.tsx
    │   ├── data-access/
    │   │   ├── project.json
    │   │   ├── tsconfig.json
    │   │   └── src/
    │   │       ├── index.ts
    │   │       └── lib/
    │   │           ├── work-orders.http.ts
    │   │           ├── work-orders.queries.ts
    │   │           ├── work-orders.mutations.ts
    │   │           ├── work-orders.store.ts
    │   │           ├── work-orders.store.spec.ts
    │   │           ├── work-orders.provider.tsx
    │   │           └── use-work-orders.ts
    │   ├── data-access-server/
    │   │   └── src/
    │   │       ├── index.ts
    │   │       └── lib/
    │   │           └── work-orders.ts
    │   └── model/
    │       └── src/
    │           ├── index.ts
    │           └── lib/
    │               └── work-order.ts
    ├── fleet/
    │   ├── api/
    │   │   └── src/
    │   │       └── index.ts
    │   └── data-access/
    │       └── src/
    │           └── lib/
    │               ├── fleet.http.ts
    │               ├── vehicle-summary.store.ts
    │               └── vehicle-summaries.tsx
    ├── identity/
    │   └── api/
    └── shared/
        ├── data-access-query/
        │   └── src/
        │       ├── index.ts
        │       └── lib/
        │           ├── query-client.ts
        │           └── query-provider.tsx
        ├── data-access-server/
        ├── ui-design-system/
        ├── util-http/
        └── util-date/
```

### 12.1. Les correspondances

| Angular | React / Next.js |
|---|---|
| Composant `feature` | Un server component conteneur qui charge les données, et un client component qui les affiche ; tous deux dans `feature-*`, et `page.tsx` se contente d'afficher le conteneur |
| Composant `ui` avec `input()`/`output()` | Un composant avec des props et des callbacks |
| Routes du `shell` | Les routes fichiers restent dans `apps/<app>/app/` ; la bibliothèque shell exporte le layout du domaine avec ses providers et la vérification des permissions |
| `provideWorkOrders()` sur une route | `<WorkOrdersProvider>` dans le layout du shell |
| NgRx Store et effects pour les données serveur | TanStack Query : `queryOptions`, `useQuery`, `useMutation` |
| Signal Store pour l'état client | Zustand : `createStore` depuis une factory, exposé par un Context |
| `createSelector` | Un selector dans `useStore(store, selector)` ; les valeurs dérivées sont calculées par la facade, et React Compiler les mémoïse |
| `switchMap` dans un effect | La clé de requête et le `signal` dans `queryFn` |
| Reducer optimiste et `assignFailed` | `onMutate` et `onError` dans `useMutation` |
| Service facade | Un hook : `useWorkOrders()` |
| `@Service()` avec `HttpClient` | Un module de fonctions au-dessus de `createApiClient` de `shared/util-http` |
| `inject()` | Un Context lu par `use()`, seulement pour ce qui a une portée |
| `provideStoreDevtools` | Le middleware `devtools` de Zustand et React Query Devtools |

Redux Toolkit convient aussi à cette architecture : une slice au lieu d'une feature NgRx, `createEntityAdapter`, le listener middleware au lieu des effects. Fleetline a choisi TanStack Query et Zustand parce que, dans Next.js, l'essentiel de l'état est de l'état serveur, et ce qui reste côté client est petit (section 17).

### 12.2. Des tags pour le serveur et le client

Dans l'App Router, un fichier est soit un server component, soit un client component. Le code qui lit des secrets, des cookies ou la base de données ne doit jamais se retrouver dans le bundle du navigateur. Fleetline ajoute une deuxième bibliothèque data-access par domaine et un tag de plus :

| Bibliothèque | Tags | Contient |
|---|---|---|
| `maintenance/data-access` | `type:data-access`, `platform:client` | Client HTTP, requêtes et mutations TanStack Query, store Zustand, provider, hook facade |
| `maintenance/data-access-server` | `type:data-access`, `platform:server` | Fonctions fetch `server-only` et server actions |

La règle de lint de la section 8.2 contient déjà la contrainte `platform:client` → pas `platform:server`. Chaque fichier server-only commence en plus par `import 'server-only'`, si bien qu'une erreur fait échouer le build même là où le lint ne tourne pas. La bibliothèque `feature` n'a pas de tag `platform` : son conteneur serveur importe `data-access-server`, et le client component seulement `data-access`.

### 12.3. HTTP et client de requêtes

React n'a pas de DI, le service HTTP est donc un simple module. `createApiClient` de `shared/util-http` est une fine couche sans framework au-dessus de `fetch` : URL de base, JSON et erreurs HTTP sous forme d'exceptions. Le module ne contient que de la configuration, jamais de données utilisateur, il peut donc vivre au niveau du module.

`libs/maintenance/data-access/src/lib/work-orders.http.ts`

```ts
import { createApiClient } from '@fleetline/shared/util-http';
import type { WorkOrder } from '@fleetline/maintenance/model';

const api = createApiClient(process.env.NEXT_PUBLIC_API_URL ?? '');

export const workOrdersHttp = {
  list: (depotId: string, signal?: AbortSignal) =>
    api.get<WorkOrder[]>(`/depots/${depotId}/work-orders`, { signal }),
  assign: (id: string, assigneeId: string) =>
    api.put<WorkOrder>(`/work-orders/${id}/assignee`, { assigneeId }),
};
```

Le cache des requêtes, contrairement à la configuration, contient des données utilisateur. C'est pourquoi le `QueryClient` est créé dans un provider : un par onglet du navigateur et un distinct pour chaque requête sur le serveur. Le root layout de l'application monte `QueryProvider` une seule fois, comme `provideHttpClient()` dans le `app.config.ts` d'Angular.

`libs/shared/data-access-query/src/lib/query-client.ts`

```ts
import { QueryClient } from '@tanstack/react-query';

export function makeQueryClient() {
  return new QueryClient({ defaultOptions: { queries: { staleTime: 60_000 } } });
}
```

`libs/shared/data-access-query/src/lib/query-provider.tsx`

```tsx
'use client';

import { useState, type ReactNode } from 'react';
import { QueryClientProvider } from '@tanstack/react-query';
import { makeQueryClient } from './query-client';

export function QueryProvider({ children }: { children: ReactNode }) {
  const [client] = useState(makeQueryClient);
  return <QueryClientProvider client={client}>{children}</QueryClientProvider>;
}
```

### 12.4. Requêtes et mutations

`libs/maintenance/data-access/src/lib/work-orders.queries.ts`

```ts
import { queryOptions } from '@tanstack/react-query';
import { workOrdersHttp } from './work-orders.http';

export const workOrdersQuery = (depotId: string) =>
  queryOptions({
    queryKey: ['maintenance', 'work-orders', depotId],
    queryFn: ({ signal }) => workOrdersHttp.list(depotId, signal),
  });
```

La clé contient `depotId`, et `queryFn` transmet `signal` à `fetch`. Changer de dépôt abandonne l'ancienne requête et interrompt son appel réseau : c'est la sémantique de `switchMap` de la section 9.4. Deux composants qui lisent la même clé partagent une seule requête et une seule entrée de cache. Le fichier n'a pas de `'use client'`, car `workOrdersQuery` est aussi importé par le conteneur serveur (section 12.7).

`libs/maintenance/data-access/src/lib/work-orders.mutations.ts`

```ts
'use client';

import { useMutation, useQueryClient } from '@tanstack/react-query';
import { workOrdersHttp } from './work-orders.http';
import { workOrdersQuery } from './work-orders.queries';

export function useAssignWorkOrder(depotId: string) {
  const client = useQueryClient();
  const { queryKey } = workOrdersQuery(depotId);

  return useMutation({
    mutationFn: ({ id, assigneeId }: { id: string; assigneeId: string }) => workOrdersHttp.assign(id, assigneeId),
    onMutate: async ({ id, assigneeId }) => {
      await client.cancelQueries({ queryKey });
      const previous = client.getQueryData(queryKey);
      client.setQueryData(queryKey, (orders) =>
        orders?.map((order) => (order.id === id ? { ...order, assigneeId } : order)),
      );
      return { previous };
    },
    onError: (_error, _variables, context) => client.setQueryData(queryKey, context?.previous),
    onSettled: () => client.invalidateQueries({ queryKey }),
  });
}
```

La même mise à jour optimiste qu'en section 9.3 : `onMutate` inscrit immédiatement le nouveau mécanicien, `onError` restaure la liste précédente, et `onSettled` récupère l'état du serveur. Les mutations ne s'interrompent pas entre elles, si bien que deux assignations sur deux cartes aboutissent toutes deux, comme avec `mergeMap`.

### 12.5. L'état client dans Zustand

`libs/maintenance/data-access/src/lib/work-orders.store.ts`

```ts
import { createStore } from 'zustand/vanilla';
import { devtools } from 'zustand/middleware';
import type { WorkOrderFilter } from '@fleetline/maintenance/model';

type Criteria = Omit<WorkOrderFilter, 'depotId'>;

export interface WorkOrdersClientState {
  criteria: Criteria;
  filterChanged: (change: Partial<Criteria>) => void;
}

export function createWorkOrdersStore() {
  return createStore<WorkOrdersClientState>()(
    devtools(
      (set) => ({
        criteria: { status: 'all', query: '' },
        filterChanged: (change) =>
          set((state) => ({ criteria: { ...state.criteria, ...change } }), undefined, 'Work Orders Page/filterChanged'),
      }),
      { name: 'maintenance/work-orders' },
    ),
  );
}

export type WorkOrdersStore = ReturnType<typeof createWorkOrdersStore>;
```

Zustand ne garde que ce dont le client est propriétaire : les critères de filtre. La liste des ordres de travail vit dans le cache des requêtes et n'est pas copiée ici, car deux sources de vérité finissent tôt ou tard par diverger. Les actions sont nommées comme les événements de la section 9.2 (`filterChanged`, pas `setFilter`), et le troisième argument de `set` enregistre cet événement dans Redux DevTools : le journal d'événements reste, même sans reducers.

Le store est créé par la factory `createStore`, pas par `create()` au niveau du module. Dans Next.js, un store global serait partagé sur le serveur entre toutes les requêtes, donc entre tous les utilisateurs. La factory est appelée par le provider :

`libs/maintenance/data-access/src/lib/work-orders.provider.tsx`

```tsx
'use client';

import { createContext, use, useState, type ReactNode } from 'react';
import { createWorkOrdersStore, type WorkOrdersStore } from './work-orders.store';

const WorkOrdersStoreContext = createContext<WorkOrdersStore | null>(null);

export function WorkOrdersProvider({ children }: { children: ReactNode }) {
  const [store] = useState(createWorkOrdersStore);
  return <WorkOrdersStoreContext value={store}>{children}</WorkOrdersStoreContext>;
}

export function useWorkOrdersStore(): WorkOrdersStore {
  const store = use(WorkOrdersStoreContext);
  if (!store) throw new Error('useWorkOrdersStore must be used inside <WorkOrdersProvider>');
  return store;
}
```

`WorkOrdersProvider` est l'équivalent de `provideWorkOrders()`. Il est monté par le layout du shell (section 12.8), le store existe donc exactement là où existent les routes de maintenance. React 19 rend un contexte directement comme provider et le lit avec `use()`.

### 12.6. Le hook facade

`libs/maintenance/data-access/src/lib/use-work-orders.ts`

```ts
'use client';

import { useQuery } from '@tanstack/react-query';
import { useStore } from 'zustand';
import { isOverdue, matchesFilter, type WorkOrder } from '@fleetline/maintenance/model';
import { toErrorMessage } from '@fleetline/shared/util-http';
import { useAssignWorkOrder } from './work-orders.mutations';
import { useWorkOrdersStore } from './work-orders.provider';
import { workOrdersQuery } from './work-orders.queries';

export function useWorkOrders(depotId: string) {
  const store = useWorkOrdersStore();
  const criteria = useStore(store, (state) => state.criteria);
  const filterChanged = useStore(store, (state) => state.filterChanged);
  const query = useQuery(workOrdersQuery(depotId));
  const assignment = useAssignWorkOrder(depotId);

  const all = query.data ?? [];
  const filter = { ...criteria, depotId };
  const failure = query.error ?? assignment.error;

  return {
    visible: all.filter((order) => matchesFilter(order, filter)),
    overdueCount: all.filter((order) => isOverdue(order, new Date())).length,
    filter,
    loading: query.isPending,
    error: failure ? toErrorMessage(failure) : null,
    filterBy: filterChanged,
    assign: (order: WorkOrder, assigneeId: string) => assignment.mutate({ id: order.id, assigneeId }),
  };
}
```

Le hook a les mêmes membres que la facade Angular, sauf `open()` : la requête est indexée par `depotId`, il n'y a donc pas besoin de l'ouvrir. La facade n'a pas d'effets de bord. Elle n'enregistre rien et n'envoie rien au montage, si bien que n'importe quel nombre de composants peut l'utiliser, par exemple un compteur d'ordres en retard dans l'en-tête, sans seconde requête.

Chaque champ du store a son propre selector. Dans Zustand 5, un selector qui renvoie un nouvel objet exige `useShallow`, sinon le rendu boucle à l'infini. `visible` et `overdueCount` sont calculés à chaque rendu ; React Compiler les mémoïse automatiquement, la facade n'a donc besoin ni de `useMemo` ni de `useCallback`.

`libs/maintenance/data-access/src/index.ts`

```ts
export { workOrdersQuery } from './lib/work-orders.queries';
export { WorkOrdersProvider } from './lib/work-orders.provider';
export { useWorkOrders } from './lib/use-work-orders';
```

Trois exports. Le store Zustand, les mutations et le client HTTP restent privés.

### 12.7. Feature, ui et route

La feature a deux conteneurs. `WorkOrdersRoute` est un server component : il charge les ordres de travail via `data-access-server`, avec les cookies de l'utilisateur, et les transmet au cache des requêtes par `HydrationBoundary`. `WorkOrdersPage` est un client component : il lit la facade et assemble les bibliothèques `ui`.

`libs/maintenance/feature-work-orders/src/lib/work-orders-route.tsx`

```tsx
import { dehydrate, HydrationBoundary } from '@tanstack/react-query';
import { workOrdersQuery } from '@fleetline/maintenance/data-access';
import { listWorkOrders } from '@fleetline/maintenance/data-access-server';
import { makeQueryClient } from '@fleetline/shared/data-access-query';
import { WorkOrdersPage } from './work-orders-page';

export async function WorkOrdersRoute({ depotId }: { depotId: string }) {
  const client = makeQueryClient();
  await client.prefetchQuery({ ...workOrdersQuery(depotId), queryFn: () => listWorkOrders(depotId) });

  return (
    <HydrationBoundary state={dehydrate(client)}>
      <WorkOrdersPage depotId={depotId} />
    </HydrationBoundary>
  );
}
```

`libs/maintenance/data-access-server/src/lib/work-orders.ts`

```ts
import 'server-only';
import { apiFetch } from '@fleetline/shared/data-access-server';
import type { WorkOrder } from '@fleetline/maintenance/model';

export function listWorkOrders(depotId: string): Promise<WorkOrder[]> {
  return apiFetch<WorkOrder[]>(`/depots/${depotId}/work-orders`);
}
```

Le premier rendu dans le navigateur a déjà les données, sans seconde requête et sans spinner ; le `loading.tsx` de l'application n'est visible que le temps du chargement sur le serveur.

`libs/maintenance/feature-work-orders/src/lib/work-orders-page.tsx`

```tsx
'use client';

import { useWorkOrders } from '@fleetline/maintenance/data-access';
import { StatusFilter, WorkOrderCard } from '@fleetline/maintenance/ui-work-order-card';
import { useVehicleSummaries } from '@fleetline/fleet/api';
import { EmptyState, Spinner } from '@fleetline/shared/ui-design-system';

export function WorkOrdersPage({ depotId }: { depotId: string }) {
  const workOrders = useWorkOrders(depotId);
  const vehicles = useVehicleSummaries(workOrders.visible.map((order) => order.vehicleId));

  return (
    <>
      <h1>
        Work orders <small>{workOrders.overdueCount} overdue</small>
      </h1>
      <StatusFilter
        status={workOrders.filter.status}
        query={workOrders.filter.query}
        onStatusChange={(status) => workOrders.filterBy({ status })}
        onQueryChange={(query) => workOrders.filterBy({ query })}
      />
      {workOrders.loading ? (
        <Spinner />
      ) : workOrders.visible.length === 0 ? (
        <EmptyState title="No work orders match this filter" />
      ) : (
        workOrders.visible.map((order) => (
          <WorkOrderCard
            key={order.id}
            workOrder={order}
            vehicleLabel={vehicles[order.vehicleId]?.plate ?? ''}
            onAssign={(assigneeId) => workOrders.assign(order, assigneeId)}
          />
        ))
      )}
    </>
  );
}
```

`libs/maintenance/ui-work-order-card/src/lib/work-order-card.tsx`

```tsx
import { isOverdue, type WorkOrder } from '@fleetline/maintenance/model';
import { Badge, MechanicPicker } from '@fleetline/shared/ui-design-system';
import { formatRelative } from '@fleetline/shared/util-date';
import styles from './work-order-card.module.scss';

interface WorkOrderCardProps {
  workOrder: WorkOrder;
  vehicleLabel: string;
  onAssign: (assigneeId: string) => void;
}

export function WorkOrderCard({ workOrder, vehicleLabel, onAssign }: WorkOrderCardProps) {
  const overdue = isOverdue(workOrder, new Date());

  return (
    <article className={overdue ? `${styles.card} ${styles['card--overdue']}` : styles.card}>
      <header>
        <h3>{workOrder.title}</h3>
        <Badge tone={workOrder.priority === 'urgent' ? 'danger' : 'neutral'}>{workOrder.priority}</Badge>
      </header>
      <p className={styles.vehicle}>{vehicleLabel}</p>
      <p className={styles.due}>{formatRelative(workOrder.dueAt)}</p>
      <MechanicPicker depotId={workOrder.depotId} value={workOrder.assigneeId} onChange={onAssign} />
    </article>
  );
}
```

`work-order-card.module.scss` est le fichier de la section 6.3. Les CSS Modules transforment `.card` en un nom unique dans toute l'application, si bien qu'une classe d'une bibliothèque ne peut pas fuir dans une autre.

Les fichiers de route dans l'application font quelques lignes chacun.

`apps/customer/app/maintenance/layout.tsx`

```tsx
import type { ReactNode } from 'react';
import { MaintenanceLayout } from '@fleetline/maintenance/feature-shell';

export default function Layout({ children }: { children: ReactNode }) {
  return <MaintenanceLayout>{children}</MaintenanceLayout>;
}
```

`apps/customer/app/maintenance/depots/[depotId]/work-orders/page.tsx`

```tsx
import { WorkOrdersRoute } from '@fleetline/maintenance/feature-work-orders';

export default async function Page({ params }: { params: Promise<{ depotId: string }> }) {
  const { depotId } = await params;
  return <WorkOrdersRoute depotId={depotId} />;
}
```

### 12.8. Le shell et l'API d'un autre domaine

Le layout du shell est un server component. Il vérifie d'abord la permission côté serveur, puis monte les providers du domaine. Dans Angular, c'est le rôle de `canActivate` et des `providers` sur la route (section 11.3).

`libs/maintenance/feature-shell/src/lib/maintenance-layout.tsx`

```tsx
import type { ReactNode } from 'react';
import { WorkOrdersProvider } from '@fleetline/maintenance/data-access';
import { VehicleSummaryProvider } from '@fleetline/fleet/api';
import { requirePermission } from '@fleetline/identity/api';

export async function MaintenanceLayout({ children }: { children: ReactNode }) {
  await requirePermission('maintenance:read');

  return (
    <VehicleSummaryProvider>
      <WorkOrdersProvider>{children}</WorkOrdersProvider>
    </VehicleSummaryProvider>
  );
}
```

Dans Next.js, un layout n'est pas démonté lors des navigations entre pages de maintenance : les stores survivent donc à la navigation à l'intérieur du domaine et disparaissent quand le planificateur en sort.

`useVehicleSummaries` de `fleet/api` est l'équivalent du `VehicleSummaryStore` de la section 7.1, écrit avec Zustand : maintenance fournit la liste des ids, et fleet récupère les immatriculations manquantes en une seule requête.

`libs/fleet/data-access/src/lib/vehicle-summary.store.ts`

```ts
import { createStore } from 'zustand/vanilla';
import type { VehicleSummary } from '@fleetline/fleet/model';
import { toErrorMessage } from '@fleetline/shared/util-http';
import { fleetHttp } from './fleet.http';

export interface VehicleSummaryState {
  entities: Record<string, VehicleSummary>;
  ensureLoaded: (ids: readonly string[]) => Promise<void>;
}

export function createVehicleSummaryStore() {
  return createStore<VehicleSummaryState>()((set, get) => ({
    entities: {},
    ensureLoaded: async (ids) => {
      const missing = [...new Set(ids)].filter((id) => !get().entities[id]);
      if (missing.length === 0) return;
      try {
        const vehicles = await fleetHttp.summaries(missing);
        set((state) => ({
          entities: { ...state.entities, ...Object.fromEntries(vehicles.map((vehicle) => [vehicle.id, vehicle])) },
        }));
      } catch (error) {
        console.error('fleet summaries', toErrorMessage(error));
      }
    },
  }));
}

export type VehicleSummaryStore = ReturnType<typeof createVehicleSummaryStore>;
```

`libs/fleet/data-access/src/lib/vehicle-summaries.tsx`

```tsx
'use client';

import { createContext, use, useEffect, useState, type ReactNode } from 'react';
import { useStore } from 'zustand';
import { createVehicleSummaryStore, type VehicleSummaryStore } from './vehicle-summary.store';

const VehicleSummaryContext = createContext<VehicleSummaryStore | null>(null);

export function VehicleSummaryProvider({ children }: { children: ReactNode }) {
  const [store] = useState(createVehicleSummaryStore);
  return <VehicleSummaryContext value={store}>{children}</VehicleSummaryContext>;
}

export function useVehicleSummaries(ids: readonly string[]) {
  const store = use(VehicleSummaryContext);
  if (!store) throw new Error('useVehicleSummaries must be used inside <VehicleSummaryProvider>');
  const entities = useStore(store, (state) => state.entities);
  const key = ids.join(',');

  useEffect(() => {
    void store.getState().ensureLoaded(key ? key.split(',') : []);
  }, [store, key]);

  return entities;
}
```

L'effet dépend de `key` et non du tableau, car la feature crée un nouveau tableau à chaque rendu.

`libs/fleet/api/src/index.ts`

```ts
export type { VehicleSummary, VehicleId } from '@fleetline/fleet/model';
export { VehicleSummaryProvider, useVehicleSummaries } from '@fleetline/fleet/data-access';
export { VehicleBadge } from '@fleetline/fleet/ui-vehicle-badge';
```

### 12.9. Les pièges propres à Next.js

- **`'use client'` est une frontière à part.** Placez-le dans les client components, les providers et les hooks, jamais dans `model`, `util` ni dans le fichier de `queryOptions` que le serveur importe aussi.
- **Aucun store dans une variable de module.** Un `create()` de Zustand ou un `new QueryClient()` au niveau du module partage l'état entre toutes les requêtes sur le serveur. Les stores et le client de requêtes sont créés dans des providers.
- **Zustand ne copie pas les données du serveur.** La liste de l'API vit dans le cache des requêtes ; sa copie dans un store est une deuxième source de vérité.
- **N'importez pas une bibliothèque serveur dans un fichier client « juste pour le type ».** Les types vivent dans `model`.
- **Les server actions appartiennent à `data-access-server`.** Une feature ne les importe via des réexports de `data-access` que si les tags de lint le permettent ; sinon, la page les passe en props.
- **Les fichiers de route restent fins.** Un `page.tsx` qui accumule de la logique est la version Next.js d'un gros composant d'app Angular.

## 13. Vue et Nuxt

Vue se transpose encore plus directement, car les setup stores Pinia ressemblent beaucoup à un NgRx Signal Store, et les composables sont la forme naturelle d'une facade.

Cette section montre le montage que nous utilisons dans notre propre workspace Nuxt : **une seule application Nuxt**, les bibliothèques comme simples dossiers sous `libs/`, des alias de chemin au lieu de packages, et **Sheriff** (section 8.4) au lieu de Nx pour les frontières. Les tags et les règles sont ceux de la section 8 ; seul l'outil qui les vérifie change. Quand Fleetline aura une deuxième application Nuxt, les mêmes dossiers passeront tels quels dans un workspace Nx avec `@nx/vue` et `@nx/nuxt`, et `@nx/enforce-module-boundaries` prendra le relais de Sheriff.

Les exemples sont écrits pour **Vue 3.5**, **Nuxt 4.7** avec `compatibilityVersion: 5`, **Pinia 4**, **VueUse 15** et **TypeScript 6**.

L'application `backoffice` sur Nuxt, et tous les fichiers de ce cas d'usage :

```tree
backoffice/
├── package.json
├── nuxt.config.ts
├── tsconfig.json
├── sheriff.config.ts
├── eslint.config.ts
├── app/
│   ├── app.vue
│   ├── layouts/
│   │   └── default.vue
│   ├── middleware/
│   │   └── maintenance-read.ts
│   ├── plugins/
│   │   └── pinia-plugins.ts
│   └── pages/
│       ├── index.vue
│       └── maintenance/
│           └── [depotId]/
│               └── [[screen]].vue
└── libs/
    ├── maintenance/
    │   ├── api/
    │   │   └── index.ts
    │   ├── feature-shell/
    │   │   ├── index.ts
    │   │   ├── MaintenanceShell.vue
    │   │   ├── maintenance-views.ts
    │   │   └── require-maintenance-read.ts
    │   ├── feature-work-orders/
    │   │   ├── index.ts
    │   │   ├── WorkOrdersScreen.vue
    │   │   └── WorkOrdersScreen.test.ts
    │   ├── ui-work-order-card/
    │   │   ├── index.ts
    │   │   ├── WorkOrderCard.vue
    │   │   └── StatusFilter.vue
    │   ├── data-access/
    │   │   ├── index.ts
    │   │   ├── __mocks__/
    │   │   │   └── work-orders.ts
    │   │   ├── http/
    │   │   │   └── work-orders.http.ts
    │   │   ├── stores/
    │   │   │   ├── work-orders.store.ts
    │   │   │   └── work-orders.store.test.ts
    │   │   └── composables/
    │   │       └── use-work-orders.ts
    │   └── model/
    │       ├── index.ts
    │       ├── screens.ts
    │       ├── work-order.ts
    │       └── work-order.test.ts
    ├── fleet/
    │   ├── api/
    │   │   └── index.ts
    │   └── data-access/
    │       ├── stores/
    │       │   └── vehicle-summary.store.ts
    │       └── composables/
    │           └── use-vehicle-summaries.ts
    ├── identity/
    │   └── api/
    └── shared/
        ├── design-system/
        ├── util-http/
        ├── util-date/
        └── util-pinia/
```

Une bibliothèque est un dossier avec un `index.ts` à sa racine ; il n'y a ni `project.json` ni `src/lib/`. Une bibliothèque `data-access` a les mêmes quatre parties dans chaque domaine : `stores/` avec les stores Pinia, `composables/` avec les facades et les providers, `http/` avec les services HTTP, et `__mocks__/` avec des fixtures qui remplacent une API qui n'existe pas encore. Son `index.ts` exporte les facades et les providers, jamais un store.

### 13.1. Les correspondances

| Angular | Vue / Nuxt |
|---|---|
| Bibliothèque Nx avec `project.json` et tags | Un dossier sous `libs/<domain>/`, tagué par son chemin dans `sheriff.config.ts` |
| `@nx/enforce-module-boundaries` | `@softarc/sheriff/dependency-rule` et `deep-import` dans ESLint |
| Composant `feature` | Un single-file component dans `feature-*`, affiché par le shell |
| Composant `ui` | Un composant avec `defineProps` et `defineEmits`, styles dans `<style scoped>` |
| Routes du `shell` | Une page par domaine dans l'app ; le composant shell choisit l'écran et appelle les providers |
| `provideWorkOrders()` sur une route | `provideWorkOrders()` appelé dans le composant shell |
| NgRx Store / Signal Store | Pinia (setup store) |
| Selectors | `computed` dans le store |
| Effects | Actions asynchrones dans le store ; `useAsyncData` pour le chargement pendant le rendu serveur |
| `switchMap` dans un effect | `AbortController` dans une action du store |
| Meta-reducers | Plugins Pinia : `$reset`, persistance, annulation, sauvegarde automatique |
| Service facade | Un composable : `useWorkOrders()` |
| `@Service()` avec `HttpClient` | Le composable `useWorkOrdersHttp()` avec `$fetch.create` et `useRuntimeConfig()` |
| `provideStoreDevtools` | Nuxt DevTools avec l'onglet Pinia |

Pinia ne sépare pas actions et reducers. Cela supprime le journal d'événements et le time-travel debugging de NgRx, mais aussi l'essentiel du cérémonial. Pour l'architecture, cela ne change rien : le store est privé à `data-access`, et le composable est la porte.

### 13.2. Une application, des dossiers et Sheriff

Chaque bibliothèque reçoit un alias de chemin. Nuxt lit les alias dans `nuxt.config.ts` ; Sheriff lit les mêmes alias dans `paths` du `tsconfig.json` racine pour savoir dans quelle bibliothèque arrive un import. Les deux listes doivent donc correspondre.

Nuxt importe automatiquement les composants et les composables. C'est pratique dans une petite app et fatal pour les frontières : **un import qui n'est jamais écrit ne peut pas être linté.** Si une feature de billing peut utiliser `useWorkOrders()` sans ligne `import`, la règle de lint ne voit jamais le franchissement. Les auto-imports sont donc désactivés pour tout ce qui est hors de l'app :

- les bibliothèques sont importées par des instructions `import` explicites via leurs alias, jamais enregistrées comme dossiers d'auto-import ;
- les domaines ne sont pas des layers Nuxt, parce que les layers auto-importent leurs composants et composables dans l'app ;
- le code des bibliothèques importe Vue depuis `vue`, les fonctions Nuxt depuis `#imports`, les composants Nuxt depuis `#components` et VueUse depuis `@vueuse/core` ;
- l'app ne garde les auto-imports des API Vue et Nuxt que dans ses propres `pages/`, `layouts/`, `middleware/` et `plugins/`.

`nuxt.config.ts`

```ts
import { fileURLToPath } from 'node:url';

const at = (path: string) => fileURLToPath(new URL(path, import.meta.url));

export default defineNuxtConfig({
  future: { compatibilityVersion: 5 },
  modules: ['@pinia/nuxt', '@vueuse/nuxt'],
  components: { dirs: [] },
  imports: { scan: false },
  alias: {
    '@fleetline/maintenance': at('./libs/maintenance'),
    '@fleetline/fleet': at('./libs/fleet'),
    '@fleetline/identity': at('./libs/identity'),
    '@fleetline/shared': at('./libs/shared'),
  },
  css: ['./libs/shared/design-system/styles/tokens.scss'],
  runtimeConfig: { public: { apiUrl: '' } },
});
```

`tsconfig.json`

```json
{
  "files": [],
  "compilerOptions": {
    "paths": {
      "@fleetline/maintenance/*": ["./libs/maintenance/*"],
      "@fleetline/fleet/*": ["./libs/fleet/*"],
      "@fleetline/identity/*": ["./libs/identity/*"],
      "@fleetline/shared/*": ["./libs/shared/*"]
    }
  },
  "references": [
    { "path": "./.nuxt/tsconfig.app.json" },
    { "path": "./.nuxt/tsconfig.server.json" },
    { "path": "./.nuxt/tsconfig.shared.json" },
    { "path": "./.nuxt/tsconfig.node.json" }
  ]
}
```

La configuration Sheriff est celle de la section 8.4, avec deux ajouts. Le **design system** est une bibliothèque à part, `shared/design-system` au lieu d'une bibliothèque `ui-*`, avec son propre type, `type:design-system`. Il sert de fondation, comme Vue lui-même : shell, feature, ui et data-access peuvent l'utiliser, et data-access n'en prend que des types. Le **shell** a lui aussi son propre type, pour que `api` puisse le réexporter quand un autre domaine a besoin de l'app entière.

`sheriff.config.ts`

```ts
import { anyTag, sameTag, type SheriffConfig } from '@softarc/sheriff-core';

export const config: SheriffConfig = {
  entryFile: 'app/app.vue',
  ignoreFileExtensions: (defaults) => [...defaults, 'vue'],
  modules: {
    'libs/shared/design-system': ['domain:shared', 'type:design-system'],
    'libs/<domain>/feature-shell': ['domain:<domain>', 'type:shell'],
    'libs/<domain>/feature-<name>': ['domain:<domain>', 'type:feature'],
    'libs/<domain>/ui-<name>': ['domain:<domain>', 'type:ui'],
    'libs/<domain>/util-<name>': ['domain:<domain>', 'type:util'],
    'libs/<domain>/data-access': ['domain:<domain>', 'type:data-access'],
    'libs/<domain>/model': ['domain:<domain>', 'type:model'],
    'libs/<domain>/api': ['domain:<domain>', 'type:api'],
  },
  depRules: {
    root: ['type:shell', 'type:feature', 'type:ui', 'type:data-access', 'type:model', 'type:util', 'type:api', 'type:design-system'],
    'domain:*': [sameTag, 'domain:shared', 'type:api', 'noTag'],
    'type:shell': ['type:feature', 'type:ui', 'type:data-access', 'type:model', 'type:util', 'type:api', 'type:design-system'],
    'type:feature': ['type:ui', 'type:data-access', 'type:model', 'type:util', 'type:api', 'type:design-system'],
    'type:api': ['type:shell', 'type:feature', 'type:ui', 'type:data-access', 'type:model', 'type:util'],
    'type:ui': ['type:ui', 'type:model', 'type:util', 'type:design-system'],
    'type:data-access': ['type:data-access', 'type:model', 'type:util', 'type:design-system'],
    'type:model': ['type:model', 'type:util'],
    'type:util': ['type:util'],
    'type:design-system': ['noTag'],
    noTag: anyTag,
  },
};
```

`<domain>` et `<name>` sont des emplacements génériques : une seule entrée tague chaque domaine. `root` est l'app elle-même, `noTag` couvre Vue, Nuxt et tous les autres packages.

`eslint.config.ts`

```ts
import pluginVue from 'eslint-plugin-vue';
import { defineConfigWithVueTs, vueTsConfigs } from '@vue/eslint-config-typescript';
import sheriff from '@softarc/eslint-plugin-sheriff';

export default defineConfigWithVueTs(
  pluginVue.configs['flat/recommended'],
  vueTsConfigs.recommendedTypeChecked,
  {
    files: ['{app,libs}/**/*.{ts,vue}'],
    plugins: { '@softarc/sheriff': sheriff },
    rules: {
      '@softarc/sheriff/dependency-rule': 'error',
      '@softarc/sheriff/deep-import': 'error',
    },
  },
);
```

Un franchissement fait échouer `pnpm lint` avec un message qui nomme les deux côtés :

```bash
module /libs/billing/feature-invoices cannot access /libs/maintenance/data-access.
Tag domain:billing has no clearance for tags domain:maintenance, type:data-access
```

### 13.3. Le store

Le service HTTP est un composable. Il prend sa configuration dans le `runtimeConfig` de l'application, c'est-à-dire dans la DI de Nuxt, comme `WorkOrdersHttp` dans Angular obtient `API_BASE_URL` par `inject()`.

`libs/maintenance/data-access/http/work-orders.http.ts`

```ts
import { useRuntimeConfig } from '#imports';
import type { WorkOrder } from '@fleetline/maintenance/model';

export function useWorkOrdersHttp() {
  const api = $fetch.create({ baseURL: useRuntimeConfig().public.apiUrl });

  return {
    list: (depotId: string, signal?: AbortSignal) => api<WorkOrder[]>(`/depots/${depotId}/work-orders`, { signal }),
    assign: (id: string, assigneeId: string) =>
      api<WorkOrder>(`/work-orders/${id}/assignee`, { method: 'PUT', body: { assigneeId } }),
  };
}
```

Tant que l'endpoint n'existe pas, les deux mêmes fonctions lisent `__mocks__/work-orders.ts`. Le store ne voit pas la différence, et rien au-dessus de lui non plus.

`libs/maintenance/data-access/stores/work-orders.store.ts`

```ts
import { defineStore } from 'pinia';
import { computed, ref } from 'vue';
import {
  byDueDate, emptyFilter, isOverdue, matchesFilter,
  type WorkOrder, type WorkOrderFilter,
} from '@fleetline/maintenance/model';
import { toErrorMessage } from '@fleetline/shared/util-http';
import { useWorkOrdersHttp } from '../http/work-orders.http';

export const useWorkOrdersStore = defineStore(
  'maintenance/work-orders',
  () => {
    const http = useWorkOrdersHttp();

    const byId = ref<Record<string, WorkOrder>>({});
    const filter = ref<WorkOrderFilter>({ ...emptyFilter });
    const error = ref<string | null>(null);
    let inflight: AbortController | undefined;

    const all = computed(() => Object.values(byId.value).sort(byDueDate));
    const visible = computed(() => all.value.filter((order) => matchesFilter(order, filter.value)));
    const overdueCount = computed(() => all.value.filter((order) => isOverdue(order, new Date())).length);

    async function open(depotId: string) {
      inflight?.abort();
      const controller = new AbortController();
      inflight = controller;
      filter.value = { ...emptyFilter, depotId };
      error.value = null;
      try {
        const orders = await http.list(depotId, controller.signal);
        byId.value = Object.fromEntries(orders.map((order) => [order.id, order]));
      } catch (cause) {
        if (!controller.signal.aborted) error.value = toErrorMessage(cause);
      }
    }

    function filterBy(change: Partial<Omit<WorkOrderFilter, 'depotId'>>) {
      filter.value = { ...filter.value, ...change };
    }

    async function assign(id: string, assigneeId: string) {
      const order = byId.value[id];
      if (!order) return;
      byId.value[id] = { ...order, assigneeId };
      try {
        byId.value[id] = await http.assign(id, assigneeId);
      } catch (cause) {
        byId.value[id] = order;
        error.value = toErrorMessage(cause);
      }
    }

    return { byId, filter, error, visible, overdueCount, open, filterBy, assign };
  },
  {
    history: { pick: ['byId'], actions: ['assign'] },
  },
);
```

`open` interrompt la requête précédente avant d'en envoyer une nouvelle : c'est le `switchMap` de la section 9.4 écrit à la main. Sans cela, un changement rapide de dépôt laisserait une réponse plus ancienne écraser une plus récente. `assign` n'interrompt rien, comme `mergeMap`, et en cas d'erreur restaure l'ordre mémorisé. Les erreurs sont interceptées par le store et enregistrées dans `error`, comme le fait le reducer de la section 9.3.

`byId`, `filter` et `error` sont retournés pour que Pinia les sérialise dans le payload du rendu serveur et que le navigateur démarre avec le même état. `inflight` n'est pas retourné, il reste donc privé à l'instance du store.

Le store ne définit ni `$reset` ni annulation. Les deux viennent de plugins Pinia, et le troisième argument de `defineStore` les active : ici, chaque `assign` peut être annulé.

### 13.4. Les plugins Pinia

Ce que chaque store écrirait sinon à la main existe une seule fois, dans `shared/util-pinia`. Les plugins jouent le rôle des meta-reducers dans NgRx :

| Plugin | Option | Ce que reçoit le store |
|---|---|---|
| reset | aucune, toujours actif | `$reset()` pour les setup stores : retour à l'état de création du store, les clés persistées restent |
| persist | `persist: { key, pick }` | l'état choisi, gardé dans `localStorage` sous une seule clé |
| history | `history: { pick, actions, limit }` | `$history` : `undo`, `redo`, `canUndo`, `canRedo`, `commit`, `clear`, avec un snapshot avant chaque action listée |
| autosave | `autosave: { actions, delay }` | `$autosave` : `state` (`saved` ou `saving`) et `touch()`, mis à jour après chaque action listée |

Un setup store ne reçoit pas `$reset` de Pinia. Le plugin prend un snapshot de l'état de départ à la création du store et le restaure :

`libs/shared/util-pinia/reset.ts`

```ts
import { type PiniaPluginContext } from 'pinia';
import { snapshot } from './snapshot';

export function resetPlugin({ store, options }: PiniaPluginContext) {
  const persisted = new Set(options.persist?.pick ?? []);
  const keys = Object.keys(store.$state).filter((key) => !persisted.has(key));
  const initial = snapshot(store.$state, keys);
  store.$reset = () => {
    store.$patch((state: Record<string, unknown>) => Object.assign(state, structuredClone(initial)));
    store.$history.clear();
  };
}
```

`snapshot` copie les clés choisies hors de l'état réactif avec `toRaw` et `structuredClone`. Les options sont typées une seule fois, en étendant les interfaces de Pinia :

`libs/shared/util-pinia/types.ts`

```ts
import type { StoreAutosave, StoreHistory } from './state';

export interface PersistOptions { key: string; pick: string[] }
export interface HistoryOptions { pick: string[]; actions?: string[]; limit?: number }
export interface AutosaveOptions { actions: string[]; delay?: number }

declare module 'pinia' {
  export interface DefineStoreOptionsBase<S, Store> {
    persist?: PersistOptions;
    history?: HistoryOptions;
    autosave?: AutosaveOptions;
  }

  export interface PiniaCustomProperties {
    $history: StoreHistory;
    $autosave: StoreAutosave;
  }
}
```

L'app les enregistre une seule fois, après que `@pinia/nuxt` a créé Pinia :

`app/plugins/pinia-plugins.ts`

```ts
import { PINIA_PLUGINS } from '@fleetline/shared/util-pinia';

export default defineNuxtPlugin({
  name: 'fleetline:pinia-plugins',
  dependsOn: ['pinia'],
  setup(nuxtApp) {
    for (const plugin of PINIA_PLUGINS) nuxtApp.$pinia.use(plugin);
  },
});
```

Les facades exposent ce qu'ajoutent les plugins sous forme de valeurs simples (`canUndo`, `undo`, `saving`), jamais les objets `$history` ou `$autosave`. Une feature ne sait donc pas qu'un plugin existe.

### 13.5. Le composable facade et la portée du store

La facade et le provider d'un store sont dans un seul fichier de `composables/` :

`libs/maintenance/data-access/composables/use-work-orders.ts`

```ts
import { useAsyncData } from '#imports';
import { storeToRefs } from 'pinia';
import { computed, onUnmounted, toValue, type MaybeRefOrGetter } from 'vue';
import type { WorkOrder } from '@fleetline/maintenance/model';
import { useWorkOrdersStore } from '../stores/work-orders.store';

export async function useWorkOrders(depotId: MaybeRefOrGetter<string>) {
  const store = useWorkOrdersStore();
  const { visible, overdueCount, filter, error } = storeToRefs(store);

  const { pending } = await useAsyncData(
    () => `maintenance:work-orders:${toValue(depotId)}`,
    () => store.open(toValue(depotId)).then(() => true),
  );

  return {
    visible,
    overdueCount,
    filter,
    error,
    loading: pending,
    canUndo: computed(() => store.$history.canUndo),
    undo: () => store.$history.undo(),
    filterBy: store.filterBy,
    assign: (order: WorkOrder, assigneeId: string) => store.assign(order.id, assigneeId),
  };
}

export function provideWorkOrders() {
  const store = useWorkOrdersStore();
  onUnmounted(() => store.$reset());
}
```

La clé est une fonction de `depotId` : changer de dépôt relance donc le chargement. Sur le serveur, `useAsyncData` attend les données ; dans le navigateur, la page s'hydrate à partir du payload sans seconde requête.

Pinia garde un store par application, et sur le serveur un par requête. Sans étape supplémentaire, l'état de maintenance resterait en mémoire après la sortie du domaine. `provideWorkOrders()` donne la même portée que le provider sur une route dans Angular : le shell l'appelle, donc le store vit tant que le domaine est à l'écran. `onUnmounted` ne s'exécute pas sur le serveur : l'état arrive donc dans le payload avant l'hydratation, et dans le navigateur il disparaît quand le planificateur quitte maintenance.

`libs/maintenance/data-access/index.ts`

```ts
export * from './__mocks__/work-orders';
export { provideWorkOrders, useWorkOrders } from './composables/use-work-orders';
```

Les fixtures sont exportées pour que les tests et les écrans d'un prototype de design puissent les utiliser. Le store n'est pas exporté du tout.

Une équipe qui préfère la séparation entre état serveur et état client comme en React se tourne vers **Pinia Colada**, la couche de requêtes officielle de Pinia : l'équivalent de TanStack Query, avec clés, cache et mutations optimistes. La facade et la feature ne changent pas.

### 13.6. Feature, ui, shell et page

Une feature est un écran. Elle prend son contexte dans ses props ou dans une facade, et n'émet rien vers le shell :

`libs/maintenance/feature-work-orders/WorkOrdersScreen.vue`

```vue
<script setup lang="ts">
import { useWorkOrders } from '@fleetline/maintenance/data-access';
import { StatusFilter, WorkOrderCard } from '@fleetline/maintenance/ui-work-order-card';
import { useVehicleSummaries } from '@fleetline/fleet/api';
import { EmptyState, Spinner, UndoButton } from '@fleetline/shared/design-system';

const { depotId } = defineProps<{ depotId: string }>();

const { visible, overdueCount, filter, loading, canUndo, undo, filterBy, assign } = await useWorkOrders(() => depotId);
const vehicles = useVehicleSummaries(() => visible.value.map((order) => order.vehicleId));
</script>

<template>
  <h1>Work orders <small>{{ overdueCount }} overdue</small></h1>
  <StatusFilter
    :status="filter.status"
    :query="filter.query"
    @update:status="(status) => filterBy({ status })"
    @update:query="(query) => filterBy({ query })"
  />
  <UndoButton :disabled="!canUndo" @click="undo" />
  <Spinner v-if="loading" />
  <template v-else>
    <WorkOrderCard
      v-for="order in visible"
      :key="order.id"
      :work-order="order"
      :vehicle-label="vehicles[order.vehicleId]?.plate ?? ''"
      @assign="(assigneeId) => assign(order, assigneeId)"
    />
    <EmptyState v-if="visible.length === 0" title="No work orders match this filter" />
  </template>
</template>
```

Vue 3.5 conserve la réactivité des props après déstructuration, si bien que `() => depotId` suit le changement de route. La règle `vue/no-setup-props-reactivity-loss` repère les endroits où une prop n'est lue qu'une fois.

Un dossier de feature contient l'écran et les parties qu'il est seul à utiliser (`WorkOrdersToolbar.vue`, `WorkOrdersEmpty.vue`), chacune assez petite pour se lire d'une traite. Une partie dont une deuxième feature a besoin passe dans une bibliothèque `ui-*`.

`libs/maintenance/ui-work-order-card/WorkOrderCard.vue`

```vue
<script setup lang="ts">
import { computed } from 'vue';
import { isOverdue, type WorkOrder } from '@fleetline/maintenance/model';
import { Badge, MechanicPicker } from '@fleetline/shared/design-system';
import { formatRelative } from '@fleetline/shared/util-date';

const { workOrder, vehicleLabel } = defineProps<{ workOrder: WorkOrder; vehicleLabel: string }>();
const emit = defineEmits<{ assign: [assigneeId: string] }>();

const overdue = computed(() => isOverdue(workOrder, new Date()));
</script>

<template>
  <article class="card" :class="{ 'card--overdue': overdue }">
    <header>
      <h3>{{ workOrder.title }}</h3>
      <Badge :tone="workOrder.priority === 'urgent' ? 'danger' : 'neutral'">{{ workOrder.priority }}</Badge>
    </header>
    <p class="vehicle">{{ vehicleLabel }}</p>
    <p class="due">{{ formatRelative(workOrder.dueAt) }}</p>
    <MechanicPicker
      :depot-id="workOrder.depotId"
      :model-value="workOrder.assigneeId"
      @update:model-value="(id) => emit('assign', id)"
    />
  </article>
</template>

<style scoped lang="scss">
.card {
  display: grid;
  gap: var(--ds-space-2);
  padding: var(--ds-space-3);
  border-radius: var(--ds-radius);
  background: var(--ds-surface);
  color: var(--ds-text);
}

.card--overdue {
  border-left: 4px solid var(--ds-danger);
}

.vehicle,
.due {
  color: var(--ds-text-muted);
}
</style>
```

Le domaine liste ses écrans une seule fois, dans `model/screens.ts` : id, libellé, icône et groupe. La navigation, la palette de commandes et la validation de la page lisent toutes cette liste. Le shell associe chaque id à une vue chargée à la demande, si bien que le code d'un écran n'est téléchargé que lorsqu'on l'ouvre :

`libs/maintenance/feature-shell/maintenance-views.ts`

```ts
import { defineAsyncComponent } from 'vue';

export const maintenanceViews = {
  'work-orders': defineAsyncComponent(() =>
    import('@fleetline/maintenance/feature-work-orders').then((m) => m.WorkOrdersScreen),
  ),
  'planning-board': defineAsyncComponent(() =>
    import('@fleetline/maintenance/feature-planning-board').then((m) => m.PlanningBoardScreen),
  ),
};
```

Le shell est un composant. Il appelle les providers, dessine le cadre du domaine et affiche l'écran courant :

`libs/maintenance/feature-shell/MaintenanceShell.vue`

```vue
<script setup lang="ts">
import { provideWorkOrders } from '@fleetline/maintenance/data-access';
import { SCREENS, type Screen } from '@fleetline/maintenance/model';
import { AppLayout, SideNav } from '@fleetline/shared/design-system';
import { maintenanceViews } from './maintenance-views';

const { depotId, screen } = defineProps<{ depotId: string; screen: Screen }>();

provideWorkOrders();
</script>

<template>
  <AppLayout>
    <template #nav>
      <SideNav :items="SCREENS" :current="screen" :base="`/maintenance/${depotId}`" />
    </template>
    <Suspense>
      <component :is="maintenanceViews[screen]" :depot-id="depotId" />
    </Suspense>
  </AppLayout>
</template>
```

Le shell exporte aussi le route middleware avec la condition de permission :

`libs/maintenance/feature-shell/require-maintenance-read.ts`

```ts
import { abortNavigation, defineNuxtRouteMiddleware } from '#imports';
import { hasPermission } from '@fleetline/identity/api';

export const requireMaintenanceRead = defineNuxtRouteMiddleware(() => {
  if (!hasPermission('maintenance:read')) return abortNavigation({ statusCode: 403 });
});
```

Une page référence un middleware par un nom écrit dans une chaîne, et le lint ne peut pas vérifier une chaîne. L'app contient donc un réexport d'une ligne, et le lint voit l'import depuis `feature-shell` :

`app/middleware/maintenance-read.ts`

```ts
export { requireMaintenanceRead as default } from '@fleetline/maintenance/feature-shell';
```

L'app a une page par domaine. Elle lit la route, valide l'écran par rapport au registre et affiche le shell :

`app/pages/maintenance/[depotId]/[[screen]].vue`

```vue
<script setup lang="ts">
import { computed } from 'vue';
import { MaintenanceShell } from '@fleetline/maintenance/feature-shell';
import { DEFAULT_SCREEN, isScreen, screenLabel, type Screen } from '@fleetline/maintenance/model';

definePageMeta({
  middleware: ['maintenance-read'],
  validate: (route) => isScreen(route.params.screen || DEFAULT_SCREEN),
});

const route = useRoute();
const depotId = computed(() => String(route.params.depotId));
const screen = computed(() => (route.params.screen || DEFAULT_SCREEN) as Screen);
useHead({ title: () => screenLabel(screen.value) });
</script>

<template>
  <MaintenanceShell :depot-id="depotId" :screen="screen" />
</template>
```

Les layouts de l'app restent minces : ils chargent les feuilles de style et le thème du design system et affichent un `<slot />`. Rien dans `app/` ne connaît un store.

Un autre domaine qui a besoin de toute l'app de maintenance, par exemple un tableau de bord qui l'intègre, l'obtient depuis `api` sous forme de loader différé, si bien que le code n'est téléchargé que lorsqu'il est affiché :

`libs/maintenance/api/index.ts`

```ts
export const loadMaintenanceShell = () =>
  import('@fleetline/maintenance/feature-shell').then((m) => m.MaintenanceShell);
```

En Vue, `useVehicleSummaries` de `fleet/api` est un petit store Pinia avec une action `ensureLoaded`, la même qu'en section 12.8, et un composable qui l'appelle :

`libs/fleet/data-access/composables/use-vehicle-summaries.ts`

```ts
import { storeToRefs } from 'pinia';
import { toValue, watch, type MaybeRefOrGetter } from 'vue';
import { useVehicleSummaryStore } from '../stores/vehicle-summary.store';

export function useVehicleSummaries(ids: MaybeRefOrGetter<readonly string[]>) {
  const store = useVehicleSummaryStore();
  watch(() => toValue(ids).join(','), (key) => store.ensureLoaded(key ? key.split(',') : []), { immediate: true });
  return storeToRefs(store).entities;
}
```

### 13.7. Les pièges propres à Nuxt

- **Sheriff ne suit pas les imports de `.vue`.** TypeScript ne sait pas résoudre un fichier `.vue`, donc `ignoreFileExtensions` les ignore. Cela reste sûr tant qu'un fichier `.vue` n'est importé que depuis sa propre bibliothèque ; entre bibliothèques, chaque import passe par un `index.ts`, que Sheriff vérifie bien.
- **Deux listes d'alias.** `alias` dans `nuxt.config.ts` et `paths` dans `tsconfig.json` doivent nommer les mêmes dossiers. Un alias qui n'existe que dans Nuxt compile, mais Sheriff ne voit pas quelle bibliothèque il atteint.
- **Linter les fichiers `.vue`** demande `vue-eslint-parser`, que `@vue/eslint-config-typescript` met en place ; sinon la règle de frontière ignore silencieusement chaque composant.
- **Un store par requête.** Pinia avec `@pinia/nuxt` en crée déjà un par requête côté serveur. Ne gardez jamais d'état dans un `ref` au niveau du module dans une bibliothèque : côté serveur, il serait partagé entre utilisateurs.
- **`useAsyncData` a sa place dans la facade**, pas dans le store. Le store reste utilisable depuis les tests et depuis du code exclusivement client.
- **Plugins uniquement navigateur.** `persist` lit `localStorage`, il ne fait donc rien sur le serveur ; l'état persisté apparaît après l'hydratation. Une application rendue uniquement dans le navigateur (`ssr: false`) n'a pas ce décalage.
- **Un `await` au premier niveau de `<script setup>`** exige un `<Suspense>` au-dessus du composant. Les pages Nuxt en ont un ; un écran affiché par `<component :is>` dans le shell y est enveloppé.
- **Des styles `scoped` par défaut.** Un bloc `<style>` sans `scoped` dans une bibliothèque finit dans le CSS global de toute l'application. La seule exception est le shell : les classes que partagent tous les écrans d'un domaine peuvent y vivre, sans `scoped` et préfixées par le domaine.
- **TypeScript 6, pas 7.** `vue-tsc` a besoin de l'API JavaScript de TypeScript, que TypeScript 7 natif ne fournit pas encore.

## 14. Côte à côte

:::diagram fe-frameworks

Le même cas d'usage dans trois frameworks, fichier par fichier :

| Bibliothèque | Angular | React / Next.js | Vue / Nuxt |
|---|---|---|---|
| `model` | `work-order.ts` | le même fichier | le même fichier |
| état de `data-access` | `createFeature` + `createEntityAdapter` | TanStack Query (serveur) + Zustand (client) | setup store Pinia + plugins Pinia |
| effects de `data-access` | `createEffect` fonctionnel | `queryFn` et `useMutation` | actions asynchrones du store + `useAsyncData` |
| concurrence | `switchMap` / `mergeMap` | clé de requête + `signal` | `AbortController` |
| service HTTP | `@Service()` + `HttpClient` | module au-dessus de `createApiClient` | composable avec `$fetch.create` |
| facade de `data-access` | `WorkOrdersFacade` (signals) | `useWorkOrders()` (valeurs) | `useWorkOrders()` (refs) |
| portée de l'état | `provideWorkOrders()` sur une route | `<WorkOrdersProvider>` dans le layout du shell | `provideWorkOrders()` dans le composant shell |
| `ui` | `input()` / `output()` | props / callbacks | `defineProps` / `defineEmits` |
| styles `ui` | `styleUrl`, encapsulation émulée | CSS Modules | `<style scoped>` |
| `feature` | composant standalone, `OnPush` par défaut | conteneur serveur + client component | single-file component |
| `shell` | `Routes` avec `providers` et `canActivate` | layout serveur avec providers | composant shell avec écrans chargés à la demande + route middleware |
| route de l'app | `loadChildren` | `page.tsx` | une page `pages/<domain>/…/[[screen]].vue` par domaine |
| fausse facade dans un test | provider dans `TestBed` | `vi.mock` du module | `vi.mock` du module |
| frontières | `@nx/enforce-module-boundaries` | la même règle | Sheriff avec les mêmes tags, avec `vue-eslint-parser` |

Ce qui reste identique dans les trois : le domaine et la bibliothèque de chaque fichier, les tags et les règles d'import, la bibliothèque `model`, les membres de la facade (en React sans `open()`, car la requête s'ouvre d'elle-même), les styles des composants et les tests de la bibliothèque `model`. Un développeur qui passe d'une app Fleetline à l'autre n'a à réapprendre que le framework lui-même.

## 15. Tester par type de bibliothèque

Chaque type a sa forme naturelle de test, et les frontières rendent chacune peu coûteuse.

| Type | Test | Vitesse | Ce qu'il simule |
|---|---|---|---|
| `model`, `util` | Tests unitaires simples, sans framework | millisecondes | rien |
| reducers, selectors de `data-access` | Tests de fonctions pures | millisecondes | rien |
| effects, requêtes et mutations de `data-access` | Tests avec le réseau simulé par MSW | rapide | HTTP |
| facade | Intégration avec le vrai store | rapide | HTTP (MSW) |
| `ui` | Tests de composants, stories dans Storybook | rapide | rien, il n'a que des entrées |
| `feature` | Test de composant avec une fausse facade | rapide | la facade |
| app | End-to-end avec Playwright, quelques parcours | lent | le backend, ou rien |

Un test de reducer n'a pas besoin de TestBed :

```ts
import { describe, expect, it } from 'vitest';
import { workOrdersApi, workOrdersPage } from './work-orders.events';
import { workOrdersFeature } from './work-orders.feature';
import { aWorkOrder } from '@fleetline/maintenance/model/testing';

describe('work orders reducer', () => {
  it('puts the previous mechanic back when an assignment fails', () => {
    const order = aWorkOrder({ id: 'wo-1', assigneeId: 'mech-1' });
    const loaded = workOrdersFeature.reducer(undefined, workOrdersApi.loadSucceeded({ workOrders: [order] }));
    const optimistic = workOrdersFeature.reducer(
      loaded,
      workOrdersPage.assigneeChosen({ id: 'wo-1', assigneeId: 'mech-2', previousAssigneeId: 'mech-1' }),
    );
    const failed = workOrdersFeature.reducer(
      optimistic,
      workOrdersApi.assignFailed({ id: 'wo-1', previousAssigneeId: 'mech-1', error: 'conflict' }),
    );

    expect(optimistic.entities['wo-1']?.assigneeId).toBe('mech-2');
    expect(failed.entities['wo-1']?.assigneeId).toBe('mech-1');
    expect(failed.error).toBe('conflict');
  });
});
```

Un test de feature fournit une fausse facade, car le composant ne voit rien d'autre :

```ts
import { signal } from '@angular/core';
import { TestBed } from '@angular/core/testing';
import { expect, it, vi } from 'vitest';
import { WorkOrdersFacade } from '@fleetline/maintenance/data-access';
import { VehicleSummaryStore } from '@fleetline/fleet/api';
import { aWorkOrder } from '@fleetline/maintenance/model/testing';
import { WorkOrdersPageComponent } from './work-orders-page.component';

it('assigns the chosen mechanic', async () => {
  const order = aWorkOrder({ id: 'wo-1' });
  const facade = {
    visible: signal([order]),
    overdueCount: signal(0),
    filter: signal({ depotId: 'd-1', status: 'all' as const, query: '' }),
    loading: signal(false),
    error: signal(null),
    open: vi.fn(),
    filterBy: vi.fn(),
    assign: vi.fn(),
  };
  TestBed.configureTestingModule({
    providers: [
      { provide: WorkOrdersFacade, useValue: facade },
      { provide: VehicleSummaryStore, useValue: { entityMap: signal({}), ensureLoaded: vi.fn() } },
    ],
  });
  const fixture = TestBed.createComponent(WorkOrdersPageComponent);
  fixture.componentRef.setInput('depotId', 'd-1');
  await fixture.whenStable();

  fixture.debugElement.query((el) => el.name === 'mnt-work-order-card').triggerEventHandler('assign', 'mech-7');

  expect(facade.open).toHaveBeenCalledWith('d-1');
  expect(facade.assign).toHaveBeenCalledWith(order, 'mech-7');
});
```

En React et en Vue, la facade n'arrive pas par la DI, le test de feature remplace donc le module. Le principe est le même : le composant ne voit rien d'autre que la facade et les bibliothèques `ui`.

`libs/maintenance/feature-work-orders/src/lib/work-orders-page.spec.tsx`

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { expect, it, vi } from 'vitest';
import { useWorkOrders } from '@fleetline/maintenance/data-access';
import { aWorkOrder } from '@fleetline/maintenance/model/testing';
import { WorkOrdersPage } from './work-orders-page';

vi.mock('@fleetline/maintenance/data-access', () => ({ useWorkOrders: vi.fn() }));
vi.mock('@fleetline/fleet/api', () => ({ useVehicleSummaries: () => ({}) }));
vi.mock('@fleetline/maintenance/ui-work-order-card', () => ({
  StatusFilter: () => null,
  WorkOrderCard: ({ onAssign }: { onAssign: (assigneeId: string) => void }) => (
    <button type="button" onClick={() => onAssign('mech-7')}>
      assign
    </button>
  ),
}));

it('assigns the chosen mechanic', async () => {
  const order = aWorkOrder({ id: 'wo-1' });
  const assign = vi.fn();
  vi.mocked(useWorkOrders).mockReturnValue({
    visible: [order],
    overdueCount: 0,
    filter: { depotId: 'd-1', status: 'all', query: '' },
    loading: false,
    error: null,
    filterBy: vi.fn(),
    assign,
  });

  render(<WorkOrdersPage depotId="d-1" />);
  await userEvent.click(screen.getByRole('button', { name: 'assign' }));

  expect(useWorkOrders).toHaveBeenCalledWith('d-1');
  expect(assign).toHaveBeenCalledWith(order, 'mech-7');
});
```

En Vue, le même test s'écrit avec `@vue/test-utils` et le même `vi.mock`, et un composant avec `await` dans `<script setup>` se monte avec `mountSuspended` de `@nuxt/test-utils`. Dans les tests d'intégration de la facade, les stores Pinia sont remplacés par `createTestingPinia` de `@pinia/testing`, et le réseau est simulé par MSW dans les trois frameworks, si bien que les tests de `data-access` ne dépendent pas de la façon dont le service HTTP obtient sa configuration.

Les builders de données de test comme `aWorkOrder` vivent dans un point d'entrée secondaire de `model` (`@fleetline/maintenance/model/testing`), si bien que les tests de chaque framework utilisent les mêmes.

## 16. Grandir vers cette architecture et migrer

Personne ne commence avec soixante-dix bibliothèques. Fleetline a démarré comme une seule application Angular avec un dossier `src/app` ; les étapes ci-dessous sont l'ordre qui a fonctionné.

### 16.1. La migration en huit étapes

1. **Créer le workspace autour de l'app.** `nx init` dans le dépôt existant. Rien ne bouge encore.
2. **Dessiner les domaines sur papier.** Utilisez les mots du métier : de quoi parlent les planificateurs, les clients et la finance ? Comptez six à dix domaines. Écrivez-les dans un README.
3. **Activer la règle en avertissement.** Ajoutez la configuration de lint de la section 8.2 avec `'warn'`. Comptez les avertissements : c'est votre point de départ.
4. **Extraire d'abord `model` et `util`.** Ils n'ont aucune dépendance, donc les déplacer est sans risque, et toutes les étapes suivantes en ont besoin. Utilisez `nx g @nx/workspace:move`.
5. **Extraire `ui` par domaine.** Tout composant qui n'a que des entrées et des sorties est déplacé. Les composants qui injectent un store restent en place pour l'instant.
6. **Découper `data-access` par domaine.** Découpez le store racine par domaine ; déplacez chaque feature de store, ses effects et son HTTP dans la `data-access` du domaine, et enregistrez-la sur la route du domaine.
7. **Déplacer les pages dans `feature-*` et les routes dans `feature-shell`.** L'app se réduit à ses routes et à ses providers.
8. **Passer la règle en `'error'` et ajouter CODEOWNERS.** Désormais, tout nouveau franchissement fait échouer la CI.

Les étapes 4 à 7 se font domaine par domaine, et l'application continue d'être livrée entre-temps. Chez Fleetline, toute la migration a pris quatre mois en parallèle du travail sur les fonctionnalités, un domaine à la fois, en commençant par le plus petit (`notifications`) pour apprendre les gestes.

### 16.2. Ce qui tourne mal d'habitude

- **Un domaine appelé `common` ou `core`.** Il devient le nouveau `shared/`. Chaque concept a un propriétaire métier ; trouvez-le.
- **Des domaines découpés par page plutôt que par langage métier.** « Dashboard » n'est pas un domaine ; c'est une feature qui lit plusieurs domaines à travers leurs API.
- **Des bibliothèques API qui réexportent tout.** La frontière n'est alors que cosmétique. Exportez ce qu'une autre équipe utilise vraiment, et rien d'autre.
- **Des lignes de lint désactivées.** Un `eslint-disable` pour la règle de frontière devient quarante en un an. Les exceptions vont dans la configuration, avec une justification dans la pull request.

### 16.3. Quand découper une bibliothèque

- Une `data-access` avec plus de trois ou quatre features de store, ou possédée par deux équipes : découpez par sous-domaine.
- Une bibliothèque `ui` importée par une seule feature : réintégrez-la dans cette feature ou gardez-la, mais ne la déplacez pas dans `shared`.
- Une `feature` avec plusieurs routes sans rapport : une bibliothèque par cas d'usage.
- Un domaine dont les bibliothèques appartiennent surtout à une autre équipe : le domaine est mal découpé, ou ce sont les frontières des équipes qui le sont.

### 16.4. Quand c'est trop

Pour une application, une équipe et un ou deux domaines, la structure complète coûte plus qu'elle ne rapporte. Commencez plutôt par des dossiers dans un seul projet (`src/domains/<domain>/feature-…`, `ui-…`, `data-access`, `model`) et faites-les respecter avec Sheriff (section 8.4). Transformer plus tard ces dossiers en bibliothèques Nx est une étape mécanique, puisque les règles de dépendances sont déjà vraies.

## 17. Questions

**Faut-il NgRx pour tout l'état ?**
Non. L'état partagé et durable que plusieurs features lisent va dans un store. L'état des formulaires, les panneaux ouverts ou fermés et tout autre état possédé par un seul composant restent dans le composant, avec des signals ou un Signal Store au niveau du composant.

**NgRx Store ou NgRx Signal Store ?**
Les deux conviennent à l'architecture, les deux vivent dans `data-access`, et la facade masque le choix. Fleetline utilise le Store là où un journal d'événements et les devtools sont rentables (maintenance, planification) et le Signal Store pour les domaines plus simples (résumés de flotte, notifications). Le plugin d'événements du Signal Store (`@ngrx/signals/events`) lui apporte des événements à la Flux, si bien que le journal d'événements cesse d'être le seul argument en faveur du Store classique.

**Et l'état serveur dans Angular ?**
Dans Angular 22, `resource`, `rxResource` et `httpResource` sont stables, et quand deux requêtes se chevauchent, seule la plus récente compte, comme avec `switchMap`. Pour des données surtout lues, c'est l'équivalent Angular de TanStack Query et de Pinia Colada : `data-access` garde un `httpResource`, et la facade expose ses `value()` et `isLoading()`. La feature ne change pas.

**Pourquoi Zustand et TanStack Query en React, et pas Redux Toolkit ?**
Les deux variantes passent les mêmes règles de frontière et se cachent toutes deux derrière la même facade. Redux Toolkit offre ce qu'offre NgRx Store : des slices, `createEntityAdapter`, le listener middleware et un journal d'événements complet. Mais dans Next.js, l'essentiel de l'état est de l'état serveur, et ce qui reste côté client est petit : Fleetline garde donc les données dans le cache des requêtes, et le reste dans de petits stores Zustand avec des actions nommées dans les devtools. Une équipe qui a besoin d'un journal d'événements dans un grand domaine côté client peut y utiliser Redux Toolkit.

**Une facade, ce n'est pas juste une couche de plus ?**
Si, et la section 10 dit quand elle en vaut la peine. En React et en Vue, le hook ou le composable est de toute façon la manière idiomatique de partager l'accès à l'état, donc là, la facade ne coûte presque rien.

**Chaque domaine doit-il avoir une bibliothèque `api` dès le premier jour ?**
Non. Créez-la la première fois qu'un autre domaine a besoin de quelque chose. Avant cela, le domaine est entièrement privé, ce qui est la meilleure frontière qui soit.

**Est-ce que ce sont des micro front-ends ?**
Non. Tout ici se construit en une seule application par dossier d'app. Le même découpage en domaines est la ligne de coupe naturelle pour des micro front-ends plus tard, si l'organisation a un jour besoin de déploiements indépendants.

**React, Vue et Angular peuvent-ils vraiment partager des bibliothèques ?**
Ils partagent les bibliothèques `model` et `util`, taguées `framework:agnostic`, ainsi que les builders de données de test. Les composants et les stores sont propres à chaque framework. Chez Fleetline, environ un cinquième du code front-end est agnostique.

**Où en lire davantage ?**
Les articles de Manfred Steyer et l'e-book gratuit *Enterprise Angular* sur [angulararchitects.io](https://www.angulararchitects.io/), la [documentation Nx](https://nx.dev/) sur les frontières de modules, [Sheriff](https://github.com/softarc-consulting/sheriff), la [documentation NgRx](https://ngrx.io/), [TanStack Query](https://tanstack.com/query), [Zustand](https://zustand.docs.pmnd.rs/) et [Pinia](https://pinia.vuejs.org/).
