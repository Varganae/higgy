# Bilan : comment Higgsfield fonctionne (analyse REA) et ce qu'on reprend

> **Méthode** : REA 7.0.0 (`analyze-web-bundle`) a analysé les pages publiques de higgsfield.ai, sans connexion : **680 scripts, 495 routes, 217 adresses d'API candidates**. On a complété par la lecture des pages légales publiques (conditions d'utilisation, confidentialité, Trust).
>
> ⚠️ **Limite importante découverte pendant l'analyse** : les conditions d'utilisation de Higgsfield **interdisent la rétro-ingénierie et la récupération automatisée de données** de leur service. On s'est donc arrêté à cette analyse passive des pages publiques, et les fichiers téléchargés pendant l'analyse ont été supprimés. Rien de leur code ni de leurs textes n'est repris dans ce projet.

---

## 1. Architecture technique de Higgsfield (observée)

```
Navigateur ── application web React (une seule page, routes du type /ai/video, /apps/$slug)
   │            fichiers servis par un CDN (assets.higgsfield.ai), traductions (l10n.higgsfield.ai)
   │
   ├── Clerk ............ connexion / comptes
   ├── Stripe ........... paiements
   ├── CMS (cms.) ....... contenu éditorial : presets, templates, pages
   │
   └── Passerelle d'API (fnf-api-gw.higgsfield.ai)
         ├── /uploads/multipart/...      envoi des fichiers en plusieurs morceaux
         ├── /media                      médiathèque (?require_consent=true pour les visages)
         ├── /custom-references/...      Soul ID : photo-dump (import de photos) puis retrain (entraînement)
         ├── /marketing-studio/setup/hooks · /settings   catalogue d'« accroches » et de « décors »
         ├── /jobs/text2image · /jobs/text2image-soul · /jobs/flux-kontext · /jobs/text2speech · /jobs/canvas …
         │        → le navigateur envoie des CHOIX (modèle, preset, accroche, décor, avatar, produit)
         │        → le SERVEUR écrit le prompt final et appelle le fournisseur du modèle
         └── crédits, abonnements, quiz d'onboarding, partage…
   Mesure d'audience et outils : Cloudflare, Datadog, Google Tag Manager, Securiti (consentement cookies)
```

### Le point clé : où sont les prompts ?
- Le navigateur **n'envoie jamais le prompt final** des presets : il envoie des identifiants (`preset_id`, `hook_id`, `setting_id`, `avatar_ids`, `product_ids`…). **C'est leur serveur qui assemble le prompt** avant d'appeler le modèle. Leur documentation le confirme pour Ad Multiplier : « le backend analyse la vidéo, classe les images et écrit le prompt ».
- Seuls de **courts descripteurs** sont publics : pour le Marketing Studio, chaque *accroche* (« un objet entre dans le champ et frappe la personne, qui enchaîne sur le produit ») et chaque *décor* (« salle de bain, ring light, ambiance préparation ») est une phrase. Le serveur les combine ensuite avec le produit, l'avatar et des instructions internes.
- **Conclusion** : les prompts complets de Higgsfield ne sont pas récupérables, ni avec REA ni autrement. Ce qu'on reprend, c'est **la structure**, qui est la vraie bonne idée :

> **Recette = (modèle) + (prompt modèle interne) + (choix de l'utilisateur : accroche, décor, style, mouvement…) + (éléments : avatar, produit, marque) + (étapes)**

### Pour récupérer les prompts de TES générations
Le connecteur officiel Higgsfield (outil `get_project_asset_prompt`) donne le prompt d'une génération de ton propre compte. Si tu as des générations dont le résultat te plaît, je peux regarder ce qu'il renvoie : ce sont tes données, consultées via un outil officiel.

---

## 2. Leurs choix techniques → nos équivalents (« exactement la même chose », version un seul utilisateur en local)

| Fonction chez Higgsfield | Leur solution | Notre équivalent |
|---|---|---|
| Interface | React, une seule page, routes par outil | **Identique** : React (Next.js), mêmes routes (`/ai/image`, `/ai/video`, `/audio`, `/apps/...`) |
| Connexion | Clerk | **Aucune** (tu es seul), protection par accès local uniquement |
| Paiement, crédits | Stripe + crédits | **Suivi de dépenses** fal.ai / kie.ai |
| Contenu des presets et templates | CMS (`cms.higgsfield.ai`) | **Fichiers de recettes** (JSON) + un écran d'édition dans l'app |
| Catalogue accroches / décors / styles | API `setup/hooks`, `setup/settings` | **Mêmes catalogues**, écrits par nous |
| Composition du prompt | Côté serveur | **Côté serveur aussi** (routes API Next.js). Ça permet de garder des « prompts internes » et d'utiliser un LLM pour les améliorer |
| Lancement des générations | `/jobs/<type>` + file d'attente | **Même modèle** : table `jobs` + appels fal.ai / kie.ai + suivi |
| Envoi de fichiers | Upload en plusieurs morceaux vers leur stockage | Copie sur ton disque + envoi au fournisseur (stockage fal.ai / kie.ai) |
| Soul ID | `/custom-references/photo-dump` → `retrain` | **Même parcours** : import de photos → contrôle → entraînement LoRA (fal.ai) ou références |
| Médias avec visage | `require_consent=true` (case de consentement) | **Même case** : « J'ai le droit d'utiliser ce visage / cette voix » |
| Marquage IA | Filigrane C2PA (Content Credentials) | **Même standard C2PA** ajouté à l'export (outil open source `c2patool`) + option de mention « Contenu généré par IA » |
| Modération | Filtres + refus de traitement | Filtres des fournisseurs + messages clairs |
| Traductions | Service l10n (multilingue) | **Français**, prêt pour d'autres langues |
| Analytics, cookies | Datadog, GTM, Securiti | Inutile en local |
| Mobile, desktop, MCP | Routes `/mobile`, app desktop, MCP | Plus tard : l'interface sera responsive (utilisable sur téléphone en réseau local) |

---

## 3. Cadre légal de Higgsfield → ce qui s'applique à toi

| Sujet | Chez Higgsfield (conditions d'utilisation et confidentialité) | Pour toi (outil personnel, en local) |
|---|---|---|
| Âge | Réservé aux 18 ans et plus | — |
| Visages et voix | Tu **garantis avoir le consentement** de chaque personne dont le visage ou la voix est utilisé, **toi y compris** (§4.2, §5.3) | **Même règle** : case de consentement à l'import |
| Données biométriques | Traitées seulement le temps de la génération, jamais vendues, consentement séparé quand la loi l'exige | Tes photos restent **sur ton disque**. Elles sont envoyées à fal.ai / kie.ai pour la génération : à vérifier dans leurs conditions |
| Propriété | Higgsfield ne revendique pas tes contenus ; tu leur accordes une licence d'exploitation | Rien à céder à personne : tout est chez toi. Les droits sur les résultats dépendent des conditions de fal.ai, kie.ai et de chaque modèle |
| Déclaration IA | Tu dois **signaler les contenus générés par IA** quand la loi l'exige (§5.5) | **Même obligation**, surtout en pub : règlement européen sur l'IA (deepfakes), règles TikTok et Meta → mention + C2PA |
| Filigrane | C2PA possible et invisible (§6.4) | Ajouté à l'export (activé par défaut, désactivable) |
| Contenus interdits | Illégal, diffamatoire, atteinte aux droits d'autrui, mineurs, images intimes sans consentement (retrait sous 48 h) | Mêmes limites légales. Les fournisseurs filtrent aussi |
| Rétro-ingénierie, récupération automatisée | **Interdites** | On ne copie rien de leur service |
| Conditions, confidentialité, cookies, arbitrage | Nécessaires car ils servent des millions d'utilisateurs | **Inutiles** tant que l'outil est pour toi seul. À prévoir **si un jour tu le proposes à d'autres** |

---

## 4. Tes questions

### « Les vidéos des presets sont téléchargeables gratuitement, je peux te les fournir »
- Ce sont **des contenus de Higgsfield** (ou de leurs créateurs). Télécharger un aperçu proposé par le site ne donne pas le droit de le réutiliser, et leurs conditions interdisent de récupérer les données du service en masse.
- **Pour les vignettes de notre app** : non, on génère les nôtres.
- **Comme vidéos de mouvement** (danses, gestes à faire reproduire à ton avatar, pour un usage personnel) : c'est ta décision et ta responsabilité. Le risque est faible pour un test privé, mais **ne publie pas de contenu qui reprend leur création**. Le plus sûr : filmer tes propres mouvements, ou utiliser des vidéos libres de droits (Pexels, Pixabay, Mixkit) et des tendances que tu filmes toi-même.
- Je ne les mettrai pas dans le dépôt GitHub.

### « Les prompts, je ne sais pas »
- Pas besoin : les prompts finaux de Higgsfield ne sont de toute façon pas accessibles (voir §1). **On écrit les nôtres** dans la même structure (accroche + décor + style + éléments), puis on les **améliore sur de vrais résultats**. On peut aussi demander au LLM de reformuler et d'enrichir chaque prompt, comme le fait leur serveur.
- Ce qui m'aide le plus : **tes résultats préférés** (captures ou liens) et le connecteur pour lire les prompts de **tes propres** générations Higgsfield.

### « Décisions techniques et cadre légal : comme Higgsfield »
- C'est fait dans les sections 2 et 3 : on reprend **la même architecture** (choix → composition serveur → fournisseur), **la même case de consentement**, **le même filigrane C2PA** et **la même mention IA**. On retire seulement ce qui ne sert qu'à un service grand public (comptes, paiements, cookies, arbitrage).
