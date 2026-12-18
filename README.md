# Coach SEO Upgrade — Documentation technique

## Vue d'ensemble

Le Coach SEO est un assistant de rédaction pour les consultants Upgrade. Il les accompagne dans la rédaction d'articles de blog optimisés SEO, en s'appuyant sur l'audit mots-clés réalisé par Baptiste Clair.

**URL du coach :** https://troyyy92.github.io/seo-upgrade/
**Mot de passe consultant :** stocké dans les secrets Cloudflare (voir section Accès)

---

## Architecture

```
Consultant (navigateur)
        |
        v
GitHub Pages (frontend)          — index.html
   https://troyyy92.github.io/seo-upgrade/
        |
        v
Cloudflare Worker (backend)      — worker.js + references.js
   https://coach-seo-upgrade.tardieurobin.workers.dev
        |                                |
        v                                v
API Anthropic (Claude Haiku 5.5)   Cloudflare KV (historique conversations)
```

**4 briques, 3 comptes :**

| Brique | Rôle | Hébergement | Coût |
|--------|------|-------------|------|
| **Frontend** (`index.html`) | Interface chat, login avec username, sidebar historique, bouton déconnexion | GitHub Pages (gratuit) | 0 € |
| **Backend** (`worker.js` + `references.js`) | Proxy sécurisé, system prompt, fiches de référence, mots-clés | Cloudflare Workers (gratuit jusqu'à 100K req/jour) | 0 € |
| **Stockage conversations** | Historique durable par utilisateur (clé : `conversations:{username}`) | Cloudflare KV (gratuit jusqu'à 100K lectures/jour) | 0 € |
| **IA** | Modèle Claude Haiku 5.5 | API Anthropic | ~0,05-0,20 € par conversation SEO |

---

## Fichiers du projet

| Fichier | Description |
|---------|-------------|
| `index.html` | Interface utilisateur complète : login (username + mot de passe), chat, sidebar historique, bouton déconnexion. Design thème clair avec charte Upgrade (police Outfit, palette Azur/Midnight/Snow) |
| `worker.js` | Backend Cloudflare : authentification, system prompt (coach SEO + assistant professionnel cadré), appel API Anthropic, routes KV pour lecture/écriture des conversations |
| `references.js` | Contenu de référence en 2 exports : `REFERENCES_CORE` (fiches 00-06 + index mots-clés, ~20K tokens) et `REFERENCES_KEYWORDS_FULL` (base complète de 2 799 mots-clés, ~69K tokens). Le worker charge keywords-full uniquement quand le consultant parle de SEO/rédaction |
| `wrangler.toml` | Configuration de déploiement Cloudflare (nom du worker, compatibilité, binding KV) |
| `.gitignore` | Exclut .DS_Store et .wrangler/ du versioning |

---

## Fonctionnalités

### Authentification

- **Username :** prénom + initiale du nom (ex : `thomas.r`). Permet d'identifier chaque consultant et de séparer leurs historiques
- **Mot de passe :** partagé entre tous les consultants, stocké en secret Cloudflare
- **Bouton déconnexion :** dans le header à droite, permet de changer d'utilisateur

### Historique des conversations

Les conversations sont stockées sur **Cloudflare KV** (côté serveur) avec un **cache localStorage** (côté navigateur) :

- ✅ Survivent au rafraîchissement de page et au redémarrage du navigateur
- ✅ Persistent entre navigateurs et appareils (via KV, lié au username)
- ✅ Sont propres à chaque consultant (clé KV : `conversations:{username}`)
- ✅ Chargement instantané (localStorage sert de cache, KV est la source de vérité)
- ⚠️ Le localStorage est perdu si le consultant efface les données de site, mais la prochaine connexion récupère les données depuis KV

**Routes API pour l'historique :**

| Route | Méthode | Description |
|-------|---------|-------------|
| `/conversations?user=xxx&password=xxx` | GET | Récupère les conversations d'un utilisateur depuis KV |
| `/conversations` | POST | Sauvegarde les conversations d'un utilisateur dans KV (body : `{user, password, conversations}`) |

**KV Namespace :** `CONVERSATIONS_KV` — ID : `bfd06effb5504285acf59540b23c1520`

### Chargement dynamique des mots-clés

Pour optimiser les coûts, le worker ne charge la base complète de 2 799 mots-clés que lorsque c'est nécessaire.

**Fonctionnement :**
1. La fonction `needsKeywordsFull(messages)` analyse les 3 derniers messages du consultant
2. Si un terme lié au SEO/rédaction est détecté (liste `KEYWORDS_TRIGGERS`), `REFERENCES_KEYWORDS_FULL` est ajouté au prompt
3. Sinon, seul `REFERENCES_CORE` est envoyé (~31K tokens au lieu de ~147K)

**Résultats mesurés :**
- Message courant : ~31K tokens (cache creation), `keywords_loaded: false`
- Premier message SEO : ~147K tokens (cache creation), `keywords_loaded: true`
- Messages SEO suivants : cache read (~147K tokens lus depuis le cache, ~1K creation)
- Réduction : **-78% de tokens** sur les échanges non-SEO

**Ajouter un terme déclencheur :** modifier la liste `KEYWORDS_TRIGGERS` dans `worker.js`. Les termes sont normalisés (accents retirés) pour la comparaison.

### Prompt caching

Le prompt caching est activé avec un TTL de 1 heure (`cache_control: { type: 'ephemeral', ttl: '1h' }`). Les messages suivants dans une même session relisent le cache au lieu de le recréer (~90% d'économie sur les tokens d'input).

Nécessite le header `anthropic-version: 2026-10-21`.

---

## Modifier le contenu du coach

### Mettre à jour les fiches de référence ou les mots-clés

Les fiches et mots-clés sont dans `references.js`. Ce fichier exporte deux constantes :

- `REFERENCES_CORE` : les 7 fiches coaching (00-06) + l'index mots-clés (top 5 par sous-catégorie)
- `REFERENCES_KEYWORDS_FULL` : la base complète de 2 799 mots-clés

1. Ouvrir `references.js` dans un éditeur de texte
2. Chercher la fiche à modifier (séparées par `# 00.`, `# 01.`, etc.) dans `REFERENCES_CORE`
3. Pour les mots-clés : modifier la section correspondante dans `REFERENCES_CORE` (index) ou `REFERENCES_KEYWORDS_FULL` (base complète)
4. Sauvegarder et déployer (voir section Déployer)

### Modifier le system prompt (comportement général)

Le system prompt est dans `worker.js`. Il est construit dynamiquement par la fonction `buildSystemPrompt(includeKeywords)` à partir de :
- `SYSTEM_PROMPT_BASE` : le prompt principal (rôle du coach SEO, garde-fous, instructions de rédaction) + `REFERENCES_CORE`
- `REFERENCES_KEYWORDS_FULL` : ajouté uniquement quand le consultant parle de SEO/rédaction (détecté automatiquement)

La constante `KEYWORDS_TRIGGERS` dans `worker.js` contient la liste des termes qui déclenchent le chargement des mots-clés complets (ex. : "mot-clé", "rédiger", "seo", "title", "h1", etc.).

### Changer le modèle IA

Dans `worker.js`, chercher la ligne `model: 'claude-haiku-5-5'` et remplacer par le modèle souhaité. Consulter https://docs.anthropic.com/en/docs/about-claude/models pour les modèles disponibles.

**Modèles recommandés :**

| Modèle | Coût input | Coût output | Usage |
|--------|-----------|-------------|-------|
| `claude-haiku-5-5` (actuel) | 0,80 $/MTok | 4 $/MTok | Bon rapport qualité/prix pour le coaching SEO |
| `claude-sonnet-5` | 3 $/MTok | 15 $/MTok | Meilleure qualité de raisonnement, ~4× plus cher |

### Modifier le design

Le design suit la **charte Upgrade** (police Outfit, couleurs Azur/Midnight/Snow, border-radius à 0 partout). Tout le CSS est dans `index.html`, en variables CSS en haut du fichier.

**Variables clés :**

| Variable | Valeur | Usage |
|----------|--------|-------|
| `--bg-primary` | `#FFFFFF` (Snow) | Fond principal |
| `--bg-secondary` | `#F4F4F5` (Froze) | Fond sidebar |
| `--accent` | `#5090FE` (Azur) | Boutons, liens, accents |
| `--text-primary` | `#1D202D` (Carbon) | Texte principal |
| `--error` | `#FF3E3E` (Coral) | Messages d'erreur |

---

## Déployer

### Frontend (après modification de index.html)

```bash
cd coach-seo-backend
git add index.html
git commit -m "Description de la modification"
git push
```

GitHub Pages se met à jour automatiquement en 30-60 secondes.

### Backend (après modification de worker.js ou references.js)

Prérequis : Node.js installé + Wrangler CLI (`npm install -g wrangler`)

```bash
cd coach-seo-backend
npx wrangler deploy
```

Le worker est mis à jour instantanément.

**Important :** le frontend et le backend sont deux circuits de déploiement indépendants. Modifier `worker.js` nécessite `npx wrangler deploy`. Modifier `index.html` nécessite `git push`. Si les deux fichiers changent, faire les deux.

**Première fois sur une nouvelle machine :**

```bash
npm install -g wrangler
wrangler login   # ouvre le navigateur pour s'authentifier sur Cloudflare
npx wrangler deploy
```

---

## Accès à transférer

### 1. GitHub — Code source

- **Repo :** https://github.com/Troyyy92/seo-upgrade
- **Propriétaire actuel :** Troyyy92 (Robin Tardieu)
- **Transférer :** Settings du repo > General > Danger Zone > Transfer ownership
- **Alternative :** ajouter le repreneur comme collaborateur (Settings > Collaborators)

### 2. Cloudflare — Backend (Worker + KV)

- **Dashboard :** https://dash.cloudflare.com
- **Compte actuel :** Robin Tardieu
- **Worker :** coach-seo-upgrade
- **KV Namespace :** CONVERSATIONS_KV (ID : `bfd06effb5504285acf59540b23c1520`)
- **Secrets stockés** (non visibles, à recréer si changement de compte) :
  - `ANTHROPIC_API_KEY` — clé API Anthropic
  - `AUTH_PASSWORD` — mot de passe d'accès consultant
- **Binding KV dans wrangler.toml :**
  ```toml
  [[kv_namespaces]]
  binding = "CONVERSATIONS_KV"
  id = "bfd06effb5504285acf59540b23c1520"
  ```
- **Transférer :** pas de transfert natif. Le repreneur doit :
  1. Créer un compte Cloudflare (gratuit)
  2. `wrangler login` avec son compte
  3. Créer un KV namespace : `npx wrangler kv namespace create "CONVERSATIONS_KV"`
  4. Mettre à jour l'ID dans `wrangler.toml`
  5. `npx wrangler deploy`
  6. Recréer les secrets :
     ```bash
     npx wrangler secret put ANTHROPIC_API_KEY
     npx wrangler secret put AUTH_PASSWORD
     ```
  7. Mettre à jour `WORKER_URL` dans `index.html` avec la nouvelle URL du worker

### 3. Anthropic — API et crédits

- **Console :** https://console.anthropic.com
- **Compte actuel :** Robin Tardieu
- **Pour recharger les crédits :** Console > Billing > Add credits
- **Pour créer une nouvelle clé API :** Console > API Keys > Create Key
- **Pour vérifier l'usage et le modèle utilisé :** Console > Logs
- **Alternative :** le repreneur crée son propre compte Anthropic, génère sa clé, et la met dans les secrets Cloudflare

---

## Changer le mot de passe consultant

```bash
cd coach-seo-backend
npx wrangler secret put AUTH_PASSWORD
# Taper le nouveau mot de passe quand demandé
```

Effet immédiat, pas besoin de redéployer le worker.

---

## Coûts estimés

- **Hébergement :** 0 € (GitHub Pages gratuit + Cloudflare Workers gratuit + Cloudflare KV gratuit)
- **API Anthropic (Claude Haiku 5.5) :**
  - Tarifs : Input 0,80 $/MTok — Cache write 1 $/MTok — Cache read 0,08 $/MTok — Output 4 $/MTok
  - Soit environ **4× moins cher** que Claude Sonnet 5
  - Avec le chargement dynamique + prompt caching, le coût par conversation SEO est estimé entre **0,05 et 0,20 €**
  - Les échanges courants (non-SEO) coûtent encore moins
  - **Budget recommandé :** 5 € suffisent pour une vingtaine de conversations SEO

---

## Dépannage

| Problème | Cause probable | Solution |
|----------|---------------|----------|
| "Mot de passe incorrect" | Mauvais mot de passe | Vérifier auprès de l'admin ou recréer le secret `AUTH_PASSWORD` |
| "Erreur de communication" | Worker down ou crédits API épuisés | Vérifier les crédits sur console.anthropic.com > Billing |
| "Pas de réponse" | Modèle retiré par Anthropic | Mettre à jour le modèle dans worker.js (voir section Modifier) |
| Page blanche | GitHub Pages pas déployé | Vérifier Settings > Pages dans le repo GitHub |
| 502 Bad Gateway | Erreur dans le worker | Vérifier les logs : `npx wrangler tail` |
| Conversations perdues | localStorage effacé | Elles se rechargent depuis KV à la prochaine connexion |
| KV non visible dans le dashboard | Bug d'affichage connu du CLI wrangler | Les données sont bien stockées, vérifiable via curl GET |

---

## Évolutions possibles

- **Authentification individuelle** : remplacer le mot de passe partagé par des comptes individuels avec mots de passe distincts
- **Analytics** : tracker l'utilisation (nombre de conversations, tokens consommés par consultant)
- **Mise à jour automatique des mots-clés** : script pour régénérer references.js depuis un fichier source
- **Modèle open source** : remplacer l'API Anthropic par un modèle hébergé (ex : Mistral, Llama) pour supprimer le coût API
