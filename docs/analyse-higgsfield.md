# Analyse fonctionnelle de Higgsfield

> **Objectif** : inventorier tout ce que propose Higgsfield pour construire notre propre plateforme, branchée sur nos clés API (fal.ai, kie.ai…).
>
> **Source** : le catalogue officiel exposé par le connecteur Higgsfield (MCP) en décembre 2026, c'est-à-dire la liste des modèles, presets, studios et outils. Le site public `higgsfield.ai` n'était pas joignable depuis l'environnement d'analyse. Les pages de tarifs et la navigation exacte sont donc **à compléter**.
>
> **Légende** :
> - 🟢 **Tiers** : modèle d'un autre éditeur, en principe accessible par API (fal.ai, kie.ai ou en direct). Disponibilité à vérifier.
> - 🟠 **Surcouche** : fonction Higgsfield bâtie sur des modèles tiers (prompts, chaînes d'étapes, interface). Reproductible en réécrivant la logique nous-mêmes.
> - 🔴 **Propriétaire** : modèle ou service propre à Higgsfield. Pas reproductible à l'identique, il faudra une alternative.
>
> ✏️ = section à compléter par toi.

---

## 1. Vue d'ensemble

Higgsfield est une **plateforme de création par IA** qui regroupe environ 60 modèles d'image, 60 de vidéo, 13 d'audio et 15 de 3D. Au-dessus, elle ajoute :

1. **Des générateurs bruts** : image, vidéo, audio, 3D, avec choix du modèle et de ses paramètres.
2. **Des « studios »** : des parcours guidés pour un métier (cinéma, marketing, publicité, immobilier, montage…).
3. **Des bibliothèques de presets** : effets viraux, templates marketing, styles, mouvements.
4. **Des outils de retouche** : upscale, détourage, outpainting, recadrage, relight, doublage, lipsync…
5. **La gestion de « personnages / éléments »** réutilisables : personnes, produits, lieux, voix.
6. **L'organisation** : projets, dossiers, historique, espaces d'équipe, partage, publication.
7. **La distribution** : publication TikTok, Meta Ads, site communautaire, concours.
8. **La monétisation** : abonnements, crédits, essais gratuits, générations illimitées.

---

## 2. Génération d'images

### 2.1 Paramètres communs de l'interface
- Prompt texte, avec option d'amélioration automatique du prompt.
- **Images de référence** : jusqu'à 16 selon le modèle.
- **Masque** pour l'inpainting, c'est-à-dire modifier une seule zone de l'image.
- **Format** : de nombreux ratios (1:1, 16:9, 9:16, 4:5, 21:9, 4:1… ainsi que `auto`).
- **Résolution** : 1K, 2K ou 4K.
- **Qualité** : low, medium, high, xhigh ou max.
- **Nombre de résultats** : jusqu'à 4.
- **Seed**, pour pouvoir reproduire un résultat.
- **Format de sortie** : PNG, JPEG, WEBP, GIF animé ou SVG.
- **Fond transparent.**
- **Rangement** dans un dossier.
- **Modèle « Auto »** : la plateforme choisit le meilleur modèle d'après le prompt.

### 2.2 Modèles d'image

| Modèle | Éditeur | Points forts | Type |
|---|---|---|---|
| GPT Image 2 / 2.5 / 2.6 (variantes Flare, Sunburst) | OpenAI | Génération et édition, texte lisible dans l'image, GIF et SVG, 4K | 🟢 |
| OpenAI Hazel | OpenAI | Édition, rendu du texte | 🟢 |
| Nano Banana / 2 / 2 Lite / 2.1 / Pro | Google | Réalisme, inpainting, recherche web, références vidéo | 🟢 |
| Seedream 4.5 / 5.0 Lite / Flash / Pro / 5.5 | ByteDance | 4K, édition par instructions, fond transparent | 🟢 |
| FLUX.2 (pro, flex, max) / FLUX 3 / FLUX 3.1 | Black Forest Labs | Respect du prompt, jusqu'à 10 références, masque, placement par zones | 🟢 |
| FLUX.2 Pro Outpaint | Black Forest Labs | Agrandir l'image au-delà de ses bords | 🟢 |
| Flux Kontext | Black Forest Labs | Édition contextuelle, transfert de style | 🟢 |
| Kling O1 Image / Kling Image 4.0 | Kling | Photoréalisme, « éléments » Kling | 🟢 |
| Grok Image / 2.0 | xAI | Images contrastées et expressives | 🟢 |
| Ideogram 4.5 / 4.6 / Precise Edit / Vector | Ideogram | Typographie, édition précise, sortie SVG | 🟢 |
| Recraft V4.1 / V4 Styles | Recraft | Logos et icônes vectoriels, mockups, styles personnels | 🟢 |
| MiniMax H3 Image | MiniMax | Jusqu'à 16 références | 🟢 |
| Z Image | Tongyi-MAI (Alibaba) | Très rapide, stylisé | 🟢 |
| Topaz (classique et génératif) | Topaz | Upscale, visages, débruitage | 🟢 |
| ByteDance Image Upscale | ByteDance | Upscale avec détourage | 🟢 |
| **Soul 2.0** | Higgsfield | Réalisme UGC (contenu façon utilisateur), mode, personnages, styles | 🔴 |
| **Soul Cinema / Soul Cinema Studio** | Higgsfield | Images de cinéma, concept art | 🔴 |
| **Soul Cast** | Higgsfield | Identité de personnage constante | 🔴 |
| **Soul Location** | Higgsfield | Génération de décors et de lieux | 🔴 |
| **Cinema Studio Image 2.5** | Higgsfield | Images cinéma en 4K, choix de caméra, d'objectif, de focale et d'ouverture | 🟠 |
| **Marketing Studio Image / Product Shot / DTC Ads** | Higgsfield | Visuels publicitaires produit, charte de marque | 🟠 |
| **3D Jutsu Angles** | Higgsfield (Seedream 5 Pro) | Nouveaux angles de vue d'un même lieu | 🟠 |
| **Image Command** (`/polish`…) | Higgsfield | Retouche en un clic, le prompt est écrit par la plateforme | 🟠 |
| Image Decompose | ? | Décomposer une image en calques | 🟠 |
| Image Background Remover | ? | Détourage | 🟢 |

### 2.3 Styles
- **Styles Soul 2.0** : catalogue de styles et « moodboards » personnels, partageables par lien. 🔴
- **Styles Recraft** : styles personnels entraînés. 🟢

---

## 3. Génération vidéo

### 3.1 Modes d'entrée
- Texte seul (text-to-video).
- **Image de départ** et **image de fin** (keyframes).
- **Références multiples** : images, vidéos, audio (« omni-reference »).
- **Édition** d'une vidéo existante par prompt.
- **Prolongement** d'une vidéo (extension).
- **Multi-plans** : plusieurs prompts successifs dans une même vidéo.
- **Audio natif** généré avec la vidéo.

### 3.2 Paramètres
Durée, résolution (720p, 1080p, 4K), ratio, audio activé ou non, débit, genre (pour le cinéma), slow motion, speed ramp, mode brouillon (draft), seed, amélioration du prompt.

### 3.3 Modèles vidéo

| Modèle | Éditeur | Points forts | Type |
|---|---|---|---|
| Veo 3.1 / 3.1 Lite | Google | Ultra réaliste, audio | 🟢 |
| Gemini Omni Flash 1.1 / 1.2 | Google | Keyframes, références, édition, extension, audio | 🟢 |
| Kling 2.6 / 3.0 / 3.0 Turbo / 4.0 / 4.0 Flash | Kling | Physique, multi-plans, audio, édition | 🟢 |
| Kling 3.0 Omni (références / frames / edit) | Kling | Jusqu'à 7 références, édition vidéo | 🟢 |
| Kling 3.0 Motion Control | Kling | Transfert de mouvement | 🟢 |
| Seedance 2.0 / 2.0 Mini / 2.5 / 2.5 Flash | ByteDance | Références image, vidéo et audio, identité constante, édition, extension | 🟢 |
| MiniMax Hailuo / H3 / H3 Max | MiniMax | Physique naturelle, émotions, références | 🟢 |
| Wan 2.6 / 2.7 / 3.0 / 3.0 Prime | Alibaba (Wan) | Open-weight, audio synchronisé | 🟢 |
| Happy Wan / Prime | Falcon | Édition, extension, audio | 🟢 |
| Happy Horse | Happy Horse | Text-to-video, image-to-video | 🟢 |
| Grok Video / 1.5 / 1.5 Lite | xAI | Multimodal, audio | 🟢 |
| FLUX 3 Video / Video Edit | Black Forest Labs | Vidéo avec audio, édition par prompt | 🟢 |
| MAGI-2 | Sand AI | Audio natif, keyframes, références | 🟢 |
| **Cinema Studio Video 1 / 2 / 3.0 / 3.5 / 4.0** | Higgsfield | Réglages cinéma : caméra, objectif, ouverture, époque, rythme, genre, lumière, palette, multi-plans | 🔴 / 🟠 |
| **Marketing Studio Video / V2 / Reference Video** | Higgsfield | Pubs produit, UGC, à partir d'une URL produit, recréation d'une pub de référence | 🟠 |
| **Ad Multiplier / Recreate** | Higgsfield (Seedance 2.5) | Décliner une pub pour une autre audience, langue ou produit ; refaire l'accroche ou l'appel à l'action | 🟠 |
| **Genjutsu / Lite** | Higgsfield | Transfert de mouvement d'une vidéo vers un personnage ; remplacement d'objets | 🔴 |
| **Isekai (Cameo)** | Higgsfield | Remplacer les personnes d'une vidéo par celles de photos | 🔴 |
| **Intone** | Higgsfield | Vidéo de personnes qui parlent (1 ou 2 personnages, jusqu'à 6 enregistrements audio, plusieurs plans) | 🔴 |
| **Draw to Video** | Higgsfield | Animer à partir d'un dessin ou d'annotations | 🟠 |
| **Reframe** | ? | Recadrer une vidéo dans un autre ratio | 🟠 |
| **Higgsfield Preset (legacy)** | Higgsfield | Image vers vidéo à partir d'un preset | 🟠 |

### 3.4 Post-traitement vidéo

| Outil | Rôle | Type |
|---|---|---|
| Topaz Video / Hyperion 2.5 | Upscale, interpolation d'images, conversion SDR vers HDR | 🟢 |
| ByteDance Video Upscale / Video Upscale | Upscale | 🟢 |
| FPS Boost | Augmenter le nombre d'images par seconde | 🟢 |
| Video Deflicker | Supprimer le scintillement | 🟢 |
| Video Background Remover / SAM 3 Video | Détourage vidéo | 🟢 |
| Depth Anything Video | Carte de profondeur | 🟢 |
| Sync Lipsync 3 (sync.so) | Synchronisation labiale | 🟢 |
| Voice Change | Changer la voix d'une vidéo | 🟢 |
| Dubbing | Doublage dans une autre langue | 🟢 |

---

## 4. Audio

| Modèle | Rôle | Type |
|---|---|---|
| ElevenLabs v4 / v4 Turbo | Synthèse vocale, dialogues jusqu'à 10 voix | 🟢 |
| ElevenLabs Music v2 / v2.5 | Musique avec ou sans paroles, de 3 s à 10 min | 🟢 |
| ElevenLabs Audio Dubbing | Doublage d'un fichier audio | 🟢 |
| Seed Audio 1.0 / 1.5 (ByteDance) | Synthèse vocale, traduction de vidéo, séparation des pistes | 🟢 |
| Qwen Audio 3.0 TTS Flash | Synthèse vocale expressive, clonage | 🟢 |
| Inworld TTS / Sonilo Music / Mirelo SFX (via fal.ai) | Voix, musique, bruitages (pour les jeux) | 🟢 |
| Text to Speech V2 (Higgsfield) | Interface unique pour plusieurs moteurs : ElevenLabs, MiniMax, Seed, VibeVoice, CosyVoice | 🟠 |

**Fonctions annexes**
- **Création de voix** : clonage à partir d'un enregistrement.
- **Bibliothèque de bruitages** : recherche, écoute, téléchargement.
- **Séparation des pistes** (stems) : voix, musique, etc.
- **Musiques TikTok tendance.**

---

## 5. 3D

| Modèle | Rôle | Type |
|---|---|---|
| Meshy 6 (texte vers 3D) / 7 (image vers 3D) / Multi-image | Maillage GLB, textures PBR, squelette d'animation, animation | 🟢 |
| Meshy Rigging | Ajouter un squelette et une animation (bibliothèque de 697 animations) | 🟢 |
| Tripo (texte vers 3D, H3.1 image ou multivue, P2) | GLB ou FBX, maillage en quads | 🟢 |
| Hunyuan3D v3 / v3.1 (Tencent) | Image ou texte vers 3D, low-poly | 🟢 |
| SAM 3 3D Objects / 3D Body (Meta) | Objet ou corps humain en 3D à partir d'une photo | 🟢 |
| **Scene Builder 3D** | Scène 3D type Blender, génération d'angles et de vidéos, scripts Python | 🟠 |

---

## 6. Studios et parcours guidés

| Studio | Description | Type |
|---|---|---|
| **Cinema Studio** | Images et vidéos cinéma : caméra, objectif, focale, ouverture, genre, époque, lumière, étalonnage | 🟠 / 🔴 |
| **Marketing Studio** (environ 650 templates) | Product shots, « hypermotion », mixed media, motion 2D, motion SaaS, UGC, pub depuis une URL produit, pub d'app | 🟠 |
| **Ads Studio** | Marques, produits, avatars, devis, génération de pubs, « story presets » | 🟠 |
| **Ad Multiplier** | Déclinaison de pubs existantes | 🟠 |
| **AI Influencer** | Créer un influenceur virtuel (fiche personnage), puis l'animer | 🟠 |
| **Soul Training** | Entraîner un personnage (Soul ID) à partir de photos | 🔴 |
| **Character Sheet** | Fiche personnage multi-vues | 🟠 |
| **Monsters** | Créatures et transformations en monstre | 🟠 |
| **Photo to 3D Model** | Photo vers modèle 3D | 🟠 |
| **Property Studio** (immobilier) | Photos de pièces, visites vidéo, narration | 🟠 |
| **Editing Room** | Montage : timeline, coupes, trims, édition d'un clip par prompt, relight, mouvement de caméra, Genjutsu, rendu, export | 🟠 |
| **Canvas** | Tableau nodal : on enchaîne des étapes de génération sur un canevas | 🟠 |
| **Website Builder** | Créer et déployer des sites, apps ou jeux (avec base de données et secrets) | 🟠 |
| **Playable Game** | Publier un jeu jouable | 🟠 |
| **Shorts Studio** (`/shorts`) | Vidéos courtes à partir d'un sujet ou d'un script | 🟠 |
| **Content Factory / What If** | Contenus « Et si… » par style | 🟠 |
| **Faceless Channel** | Vidéos pour chaînes sans visage | 🟠 |
| **Short Drama** | Mini-séries : script, puis choix d'un style visuel | 🟠 |
| **Musical Cards** | Cartes musicales personnalisées : occasion, destinataire, musique, look | 🟠 |
| **Explainer** | Vidéos explicatives | 🟠 |
| **Katana** | Presets communautaires et Higgsfield : retouches personnalisées, transfert de style, transfert de mouvement | 🟠 |
| **Match Cut + Tracelab** (app) | Match cuts, suivi d'objets et de visages, overlays et filtres (VHS, CRT, thermique, glitch, Nokia…) | 🟠 |
| **Virality Predictor** | Prédire le potentiel viral d'un contenu | 🟠 |
| **Video Analysis** | Analyser une vidéo | 🟠 |
| **GPU** | Location de GPU, modèles open source, import de LoRA, jobs | 🟢 (autre métier) |

---

## 7. Bibliothèques de presets

| Galerie | Contenu | Volume constaté |
|---|---|---|
| **Viral / Effects** | Effets vidéo en chaîne (Earth zoom, Bullet time, Melting, Clones, Vanish, Eyes in…), catégories Motion, Product shot, Effects | 87 |
| **Marketing Studio** | Templates de pub (product shot, product + personne, hypermotion, mixed media, 2D motion, SaaS motion) | 649 |
| **Genjutsu** | Mouvements à appliquer (tendances, nouveautés) et styles qui redessinent une vidéo (laine tricotée, jouet CGI…) | ✏️ |
| **Isekai** | Templates vidéo : individuel, couple, famille, amis, communauté | ✏️ |
| **Soul** | Styles d'image et moodboards | ✏️ |
| **Katana** | Presets communautaires et officiels | ✏️ |
| **Shorts Studio / What If / Faceless / Short Drama / Musical Cards** | Styles propres à chaque studio | ✏️ |

> 💡 **À retenir pour notre version** : un preset, c'est un **prompt modèle + un modèle choisi + des paramètres + des emplacements d'entrée** (photo du sujet, produit…), parfois enchaînés en plusieurs étapes. C'est la partie la plus facile à reproduire, et celle qui donne le plus de valeur perçue.

---

## 8. Éléments réutilisables (« Elements »)

- **Personnages** (Soul ID, fiches AI Influencer, éléments Kling).
- **Produits**, avec photos et descriptions, et **marques** (brand kits).
- **Lieux.**
- **Voix** : prédéfinies ou clonées.
- **Avatars** pour les pubs.
- Opérations : créer, rechercher, organiser, assigner, modifier, supprimer.

---

## 9. Organisation et compte

- **Historique** des générations, avec affichage par identifiant.
- **Médiathèque** : upload, import depuis une URL, confirmation des fichiers.
- **Projets** : création, archivage, assets attachés, copie et déplacement d'assets, récupération du prompt et de la source d'un asset.
- **Dossiers** : créer, renommer, déplacer, rechercher.
- **Préférences utilisateur.**
- **Espaces d'équipe (workspaces)** : membres, crédits partagés, suivi de consommation, mise en pause d'un membre, limites par groupe.
- **Partage de projets** et **publication** avec relecture (review) et aperçu.
- **Vérification de compte social** (TikTok, etc.).

---

## 10. Distribution et communauté

- **Publication TikTok** : connexion du compte, préparation, suivi, musiques tendance.
- **Meta Ads** : connexion, lecture et écriture de campagnes.
- **Concours** : « Hustle », « Arena », soumissions et participations.
- **Publication communautaire** de projets.

---

## 11. Monétisation

- **Abonnements** : Plus, Ultra, éventuellement une offre « Secret » ; paiement mensuel ou annuel.
- **Packs de crédits** : 500, 1 000, 2 000 ou 4 000.
- **Recharge automatique.**
- **Essai gratuit** de 3 jours, puis renouvellement automatique.
- **Générations « illimitées »** pendant 7 ou 365 jours, sur certains modèles seulement.
- **Générations gratuites** sur certaines fonctions (par exemple 3 Isekai).
- **Estimation du coût** avant chaque génération (image, vidéo, audio).
- **Historique des transactions.**
- **Paiement** : Stripe.
- ✏️ Prix exacts à relever sur la page de tarifs.

---

## 12. Intégrations

- **Serveur MCP** : piloter Higgsfield depuis un agent IA (c'est ce qui a permis cette analyse).
- ✏️ API publique, apps mobiles : à vérifier.

---

## 13. Ce qui est propriétaire (🔴) et les alternatives possibles

| Fonction Higgsfield | Alternative avec nos fournisseurs |
|---|---|
| Soul 2.0 / Soul ID (personnage constant) | Entraînement de LoRA (Flux) sur fal.ai, ou références multiples (Nano Banana, Seedream, Kling Elements) |
| Soul Cinema / Cinema Studio | Bons modèles (Veo, Kling, Seedance) + bibliothèque de prompts « caméra / objectif / lumière » |
| Genjutsu (transfert de mouvement) | Kling Motion Control, Wan Animate, Runway Act-Two |
| Isekai (remplacer des personnes) | Wan Animate (remplacement), outils de face swap vidéo |
| Intone (personnes qui parlent) | Synthèse vocale + modèles avatar ou lipsync (OmniHuman, Kling Avatar, Hedra, sync.so) |
| Prompts internes des studios et presets | À écrire nous-mêmes : c'est notre propre valeur ajoutée |

---

## 14. ✏️ Tes ajouts

> Ajoute ici ce que tu utilises et qui manque, ce que tu veux en plus, et tes priorités.

- …
- …

---

## 15. Prochaine étape proposée

1. Toi : compléter ou corriger ce document et **classer les fonctions par priorité** (version 1, version 2, plus tard).
2. Nous : comparer ces modèles avec les catalogues **fal.ai** et **kie.ai** pour savoir qui fournit quoi, et à quel prix.
3. Nous : choisir l'architecture technique et commencer la version 1.
