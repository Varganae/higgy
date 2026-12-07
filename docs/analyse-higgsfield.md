# Analyse fonctionnelle de Higgsfield

> **Objectif** : inventorier tout ce que propose Higgsfield pour construire notre propre plateforme, branchée sur nos clés API **fal.ai** et **kie.ai**.
>
> **Contexte du projet** : un seul utilisateur (toi), qui tourne **en local** au début. Tout ce qui touche aux comptes, à la connexion, aux abonnements, aux crédits, aux équipes et à la communauté est donc **hors périmètre** (voir section 12).
>
> **Sources** (décembre 2026) :
> 1. le **site web higgsfield.ai** (menus, pages des outils, pages de présentation), parcouru avec un navigateur ;
> 2. le **catalogue officiel** exposé par le connecteur Higgsfield (modèles avec tous leurs paramètres, presets, apps).
>
> **Légende** :
> - 🟢 **Tiers** : modèle d'un autre éditeur, accessible par API. Voir [`comparatif-fournisseurs.md`](comparatif-fournisseurs.md) pour savoir s'il est chez fal.ai ou kie.ai.
> - 🟠 **Surcouche** : fonction Higgsfield bâtie sur des modèles tiers (prompts, chaînes d'étapes, interface). Reproductible en écrivant la logique nous-mêmes.
> - 🔴 **Propriétaire** : modèle propre à Higgsfield. Pas reproductible à l'identique, il faut une alternative.
>
> ✏️ = à compléter par toi.

---

## 1. Plan du site (menus)

| Menu | Entrées |
|---|---|
| **Image** | Create Image · Edit Image (Layers) · Soul ID Character · AI Influencer · Upscale · Inpaint · Soul Moodboard · Mangaka · Relight · *Modèles mis en avant* : Soul 2.0, Soul Cinema, Nano Banana 2.1, GPT Image 2.6 Sunburst, Seedream 5.5 |
| **Video** | Create Video · Edit Video · Cinema Studio · Genjutsu · Editing Room · Upscale · Click to Ad · Shorts Studio · Intone · *Modèles* : Seedance 2.5 / 2.5 Flash, Genjutsu, Happy Wan, MAGI-2 |
| **Audio** | Text to Speech · Voice Change · Translate · *Modèles* : Seed Audio 1.0 / 1.5, Eleven v4 / v4 Turbo, Qwen Audio 3.0, MiniMax Speech 2.8 HD, Seed Speech |
| **Agentic** | Supercomputer · Short Drama · GPU · Shorts Studio · Skills · Agentic Apps · Games · Agentic Canvas · Content Factory · Property Studio · Ads Studio · Ad Multiplier · Faceless Studio · Playables |
| **Studios** | Cinema Studio · Short Drama · Shorts Studio · Ads Studio · Marketing Studio · Editing Room · Property Studio · Content Factory · Faceless Studio |
| **More** | Effects · Apps · GPU · API · Reference Extension (extension Chrome) |
| *Pied de page, en plus* | Lipsync Studio · Higgsfield Popcorn (storyboard) · Canvas · Mangaka · Isekai · Mixed Media · AI Motion Designer · Face Swap · Collab · MCP/CLI |
| *Hors périmètre* | MCP · Community · Contests · Arena · Learn · Enterprise · Pricing · Team |

Partout, dans la colonne de gauche ou l'en-tête : **My generations** (historique), **My elements** (personnages, lieux…), **My favorites**, **Projects**.

---

## 2. Générateur d'images (`/ai/image`)

### 2.1 Interface
- **Sélecteur de modèle**, avec un mode « Auto » qui choisit le modèle d'après le prompt.
- **Prompt**, avec option d'amélioration automatique. On peut **citer une référence avec `@`** dans le texte.
- **Images de référence** : jusqu'à 16 selon le modèle. **Masque** pour l'inpainting.
- **Format** : nombreux ratios (1:1, 3:2, 4:5, 9:16, 16:9, 21:9, 4:1…, ainsi que `auto`).
- **Résolution** 1K, 2K ou 4K. **Qualité** de low à max.
- **Nombre de résultats** : 1 à 4. **Seed** pour reproduire un résultat.
- **Format de sortie** : PNG, JPEG, WEBP, GIF animé ou SVG. **Fond transparent** possible.
- **Style** : Soul Styles ou Moodboard. **Personnage** : Soul ID.
- Le coût s'affiche sur le bouton Generate. Les résultats arrivent dans **My generations**.

### 2.2 Modèles d'image

| Modèle | Éditeur | Points forts | Type |
|---|---|---|---|
| GPT Image 2 / 2.5 / 2.6 (Flare, Sunburst) | OpenAI | Édition, texte lisible, GIF et SVG, 4K | 🟢 |
| OpenAI Hazel | OpenAI | Édition, rendu du texte | 🟢 |
| Nano Banana / 2 / 2 Lite / 2.1 / Pro | Google | Réalisme, inpainting, recherche web | 🟢 |
| Seedream 4.5 / 5.0 Lite, Flash, Pro / 5.5 | ByteDance | 4K, édition par instructions, fond transparent, séparation en calques | 🟢 |
| FLUX.2 (pro, flex, max) / FLUX 3 / 3.1 / Kontext / Outpaint | Black Forest Labs | Respect du prompt, 10 références, masque, placement par zones | 🟢 |
| Kling O1 Image / Image 4.0 | Kling | Photoréalisme, « éléments » | 🟢 |
| Grok Image / 2.0 | xAI | Images expressives et contrastées | 🟢 |
| Ideogram 4.5 / 4.6 / Precise Edit / Vector | Ideogram | Typographie, édition précise, SVG | 🟢 |
| Recraft V4.1 / Styles | Recraft | Logos et icônes vectoriels, mockups | 🟢 |
| MiniMax H3 Image | MiniMax | 16 références | 🟢 |
| Z Image | Alibaba | Très rapide | 🟢 |
| Topaz / ByteDance Upscale | — | Upscale, visages | 🟢 |
| **Soul 2.0 / Soul Cinema / Soul Cast / Soul Location** | Higgsfield | Réalisme UGC (contenu façon utilisateur), mode, cinéma, personnage constant, décors | 🔴 |
| **Cinema Studio Image 2.5** | Higgsfield | Choix de caméra, objectif, focale, ouverture | 🟠 |
| **Marketing Studio Image / DTC Ads** | Higgsfield | Visuels publicitaires, charte de marque | 🟠 |
| **Image Command** (`/polish`) | Higgsfield | Retouche en un clic, prompt écrit par la plateforme | 🟠 |

---

## 3. Outils image

| Outil | Ce qu'il fait (d'après le site) | Type |
|---|---|---|
| **Edit Image / Layers** (`/layers`) | Transforme une image plate en **calques modifiables**. Onglets : Relight, Inpaint, Layer Decomposition, Edit Text, Effects. Chaque retouche est enregistrée comme projet. | 🟠 |
| **Inpaint** (`/image-editing`) | Pinceau sur une zone + prompt. Gomme magique : retirer objets, personnes, texte, logos, fils, imperfections. | 🟢 |
| **Upscale** (`/upscale`) | Améliorer la résolution d'images **et de vidéos**. | 🟢 |
| **Relight** (`/apps/relight`) | Direction de la lumière (haut, face, droite, gauche, dos, bas, ou réglage libre à la souris), lumière douce ou dure, luminosité, couleur. | 🟢 |
| **Soul Moodboard** (`/moodboard`) | Construire un moodboard à partir de références pour fixer le style, le ton et la direction artistique. Environ 33 moodboards prêts à l'emploi : Warm ambient, Y2K studio, Disposable camera, 80s horror, BW film… | 🟠 / 🔴 |
| **Soul ID Character** (`/character`) | Entraîner un personnage à partir de **photos sous plusieurs angles**, puis le réutiliser en image et en vidéo. | 🔴 |
| **Expand image** | Agrandir une image au-delà de ses bords (outpainting). | 🟢 |
| **Angles 2.0 / Shots / Zooms** | N'importe quel angle de vue, 9 plans ou 9 niveaux de zoom à partir d'une image. | 🟠 |
| **Color grading** | Température, contraste, grain, ambiance. | 🟠 (côté navigateur) |
| **Skin Enhancer** | Texture de peau naturelle. | 🟠 |
| **Breakdown / Image Decompose** | Séparer une image en ses composants. | 🟢 |

---

## 4. Générateur vidéo (`/ai/video`)

### 4.1 Interface (observée sur le site)
- Trois onglets : **Create video · Edit video · Effects**.
- **Model** : sélecteur, Seedance 2.5 par défaut.
- **References** : images, vidéos, audio, avec **citation `@` dans le prompt**. Option **Extend Video**.
- Image de **début** et de **fin** selon le modèle.
- **Prompt** en langage naturel.
- **Batch** : 1 à 4. **Durée** (5 s par défaut, jusqu'à 30 s, et 45 s sur Happy Wan). **Ratio** (16:9…). **Résolution** (720p, 1080p, 4K). **Débit** (High). **Audio** activé ou non.
- Coût affiché sur **Generate**. Résultats dans **My generations**. Encadré « How it works ».

### 4.2 Modes possibles selon le modèle
Texte vers vidéo · image vers vidéo · image de début et de fin · références multiples (images, vidéos, audio) · édition d'une vidéo · prolongement · multi-plans (plusieurs prompts) · audio natif · brouillon (draft) · genre · slow motion · speed ramp.

### 4.3 Modèles vidéo

| Modèle | Éditeur | Points forts | Type |
|---|---|---|---|
| Veo 3.1 / 3.1 Lite | Google | Ultra réaliste, audio | 🟢 |
| Gemini Omni Flash 1.1 / 1.2 | Google | Keyframes, références, édition, extension | 🟢 |
| Kling 2.6 / 3.0 / 3.0 Turbo / 3.0 Omni / 4.0 / 4.0 Flash | Kling | Physique, multi-plans, audio, édition, 4K, HDR | 🟢 |
| Kling Motion Control | Kling | Transfert de mouvement | 🟢 |
| Seedance 2.0 / Mini / 2.5 / 2.5 Flash | ByteDance | Références image, vidéo et audio, identité constante, brouillon | 🟢 |
| MiniMax Hailuo / H3 / H3 Max | MiniMax | Physique, émotions, références | 🟢 |
| Wan 2.6 / 2.7 / 3.0 / 3.0 Prime | Alibaba | Audio synchronisé, références | 🟢 |
| Happy Wan / Prime | Alibaba | Jusqu'à 45 s et 70 entrées, son, édition, extension | 🟢 |
| Happy Horse | Alibaba | Texte et image vers vidéo | 🟢 |
| Grok Video / 1.5 / 1.5 Lite | xAI | Multimodal, audio | 🟢 |
| FLUX 3 Video / Video Edit | Black Forest Labs | Vidéo avec audio, édition | 🟢 |
| MAGI-2 | Sand AI | Audio natif, keyframes | 🟢 (fournisseur à trouver) |
| **Cinema Studio Video 1 à 4.0** | Higgsfield | Voir section 6 | 🔴 / 🟠 |
| **Genjutsu / Lite** | Higgsfield | Transfert de mouvement d'une vidéo vers un personnage ; remplacement d'objets | 🔴 |
| **Isekai (Cameo)** | Higgsfield | Remplacer les personnes d'une vidéo par celles de photos | 🔴 |
| **Intone** | Higgsfield | Une ou deux personnes qui parlent d'après des enregistrements audio, jusqu'à 5 plans | 🔴 |
| **Draw to Video** | Higgsfield | Animer à partir d'un dessin ou d'annotations | 🟠 |

---

## 5. Outils vidéo

### 5.1 Edit Video (`/ai/video/edit`)

| Outil | Rôle | Type |
|---|---|---|
| Edit Video | Modifier une partie précise de la vidéo | 🟢 |
| Extend Video | Générer la suite | 🟢 |
| Reframe | Redimensionner et recadrer pour un autre format | 🟢 |
| Upscale | Augmenter la résolution | 🟢 |
| Remove Background | Détourer le sujet | 🟢 |
| SDR to HDR | Conversion en HDR | 🟢 |
| FPS Boost | Augmenter le nombre d'images par seconde | 🟢 |
| Depth Map | Carte de profondeur | 🟢 |
| Relight & Atmosphere | Passer du jour au crépuscule, éclairage cinéma, en tenant compte du relief 3D | 🟢 |

### 5.2 Editing Room (`/editing-room`) : montage

- Import d'une vidéo **jusqu'à 10 min**. **Timeline** découpée en plans (« Cut here »). Historique des retouches. **Export** final.

| Retouche | Rôle | Portée | Durée |
|---|---|---|---|
| Upscale | Résolution et netteté sur la partie choisie | Plusieurs plans | 1 s à 10 min |
| FPS Boost | Mouvement plus fluide | Plusieurs plans | 1 s à 10 min |
| Swap person / object / location / style | Remplacer une personne, un objet, le décor ou le style | Plusieurs plans | 2 à 30 s |
| Move camera | Ajouter un travelling, un panoramique ou une orbite à un plan fixe | Un plan | 2 à 15 s |
| Change angle | Même instant vu par une « deuxième caméra » | Un plan | 2 à 15 s |
| Edit with prompt | Peindre une zone et décrire ce qu'elle doit devenir | Un plan | 2 à 30 s |
| Relight | Heure, couleur, direction de la lumière | Un plan | 2 à 15 s |

### 5.3 Autres outils vidéo
Video Upscaler · Video Background Remover · Video Deflicker · Lipsync (sync.so) · Voice Change · Dubbing · **Mixed Media** (plus de 40 effets visuels, néon, doodle, appliqués à une vidéo avec détourage automatique) · **Transitions** entre plans · **Recast / Video Face Swap** (remplacer un personnage ou un visage) · **Virality Predictor** (potentiel viral de l'accroche).

---

## 6. Cinema Studio (`/generate`)

- Onglets **Image** et **Video**. Projets : **New project**, **Explore**.
- **Jusqu'à 50 références** par génération : fichiers importés, éléments, prises précédentes, favoris.
- **Film setup** (auto ou manuel) :
  - **Camera** : modèle, objectif, focale, ouverture ;
  - **Color palette** ;
  - **Lighting**.
- Le prompt cite les **personnages et lieux avec `@`**.
- **Genre** : General, Action, Epic, Drama, Comedy, Horror. La mise en scène et le mouvement suivent les codes du genre.
- **Époque** : un curseur de 1960 à 2020 qui change le grain, le halo et l'étalonnage.
- **Tempo / rythme.** Multi-plans. Prompt amélioré automatiquement (« direction »).
- Réglages : modèle 4.0, 1080p, 16:9, 5 s, audio, batch de 1 à 4.
- **Elements** (personnages, lieux) et **favoris** réutilisables.

> 🟠 L'interface et les listes (caméras, objectifs, genres, époques, lumières) sont reproductibles : ce sont surtout des **morceaux de prompt** envoyés à un bon modèle vidéo (Kling, Seedance, Veo). 🔴 Le modèle « Cinema Studio » lui-même ne l'est pas.

---

## 7. Audio (`/audio`)

- Trois modes : **Text to Speech · Voice Change · Translate**.
- **Upload media** : jusqu'à 3 voix ou audios, ou une image.
- **Script**, avec citation des pièces jointes par `@`.
- **Model** : Seed Audio 1.0 / 1.5, Eleven v4 / Turbo, Qwen Audio 3.0, MiniMax Speech 2.8 HD, Seed Speech.
- **Voice details** : choisir une voix prédéfinie, **cloner** la sienne, ou décrire le rendu voulu.
- **Advanced settings** : vitesse, hauteur, volume, stabilité…
- **Batch** de 1 à 4. **Historique** avec filtres.
- Autres fonctions audio (catalogue) : **musique** (ElevenLabs Music), **bruitages** (recherche, écoute), **séparation des pistes**, **doublage**, **traduction de vidéo**.

---

## 8. Studios et parcours guidés

| Studio | Ce qu'il fait (d'après le site) | Type |
|---|---|---|
| **Marketing Studio** (`/marketing-studio`) | « Transformer un produit en contenu prêt à publier ». Onglets : **UGC, Product shot, Motion, Ads, Posters, Marketplace, TikTok**. Image ou vidéo, avec **Avatar** et **Produit**. Environ 650 templates. | 🟠 |
| **Click to Ad** | URL d'un produit → pubs UGC et vidéos publicitaires. | 🟠 |
| **Ads Studio** (`/ads-studio`) | Agent conversationnel qui génère pubs statiques, vidéos et mini-séries. **Marque** (couleurs, ton et public récupérés depuis le site), **Produits**, **Avatars**. Formats : *Drama ads* (script, personnages, produit → épisode de 20 min), *Singing ads* (une chanson devient une pub en dessin animé), Cartoon story, Claymation, Cinematic story, Talking object. Mise en ligne sur Meta. Tâches planifiées. | 🟠 |
| **Ad Multiplier** | Décliner une pub existante (audience, langue, produit, casting) en gardant sa structure ; refaire seulement l'accroche ou l'appel à l'action. | 🟠 |
| **AI Influencer** (`/ai-influencer-studio`) | Créer un personnage depuis une photo ou de zéro. **Type** (Average, Bold, Extreme, insecte, grenouille, chat, chien, rongeur, oiseau) et **une vingtaine d'attributs** : genre, carrure, coiffure (26), couleur de cheveux, style, origine, âge, peau, taille, proportions, forme de tête, cou, yeux (forme et couleur), traits, pilosité, signes distinctifs, accessoires. Ensuite : choix d'un **mouvement tendance** (ou vidéo à imiter), animation, puis **changement de tenue, de décor ou de produit** en gardant la performance. | 🟠 + 🔴 (Genjutsu) |
| **Shorts Studio** (`/shorts-studio`) | Vidéos courtes avec **ton personnage, ta voix et ton style**. Presets officiels et communautaires. | 🟠 |
| **Short Drama** (`/short-drama`) | **Import d'un script** (PDF, DOCX, FDX, TXT, MD) → **série complète** : casting, scènes, épisodes, choix d'un style visuel. | 🟠 |
| **Faceless Studio** (`/faceless-studio`) | Chaîne sans visage : Education, History, Kids, Storytelling. Import d'un script ou d'une référence. | 🟠 |
| **Content Factory** (`/content-factory`) | Vidéos courtes virales sans visage : « Fais une vidéo sur… », 30 s, N épisodes, à partir d'une **vidéo tendance prise comme référence** (style « What If »). | 🟠 |
| **Higgsfield Popcorn** (storyboard) | Une idée → **storyboard jusqu'à 8 scènes**, 4 images de référence, mode Auto (un prompt) ou Manuel (une description par scène), ratio, qualité. Extension au-delà de 8 scènes, angles multiples, personnages constants. | 🟠 |
| **Mangaka** | Idée ou script → **manga** (noir et blanc, couleur, comics, webtoon) : casting, chapitres, pages, **bulles**, régénération page par page, choix de la langue. | 🟠 |
| **Lipsync Studio** | Image ou vidéo + audio (importé ou généré) → vidéo qui parle. Modèles : Higgsfield Speak, Infinite Talk, Kling Lipsync, Wan… | 🟢 / 🟠 |
| **Canvas** (`/canvas`) | Tableau nodal (des blocs reliés entre eux) pour enchaîner les générations. Templates, Quick Start. | 🟠 |
| **Property Studio** (immobilier) | **Visite vidéo depuis un plan** + photos des pièces, *Flash Tour* (montage rapide de photos), *Enhance*, *Renovation*, *Virtual Staging* (meubler une pièce vide), *Floor plan to 3D*. | 🟠 |
| **Playables** | Description + fichiers → **jeu jouable** (shooter, runner, puzzle, stratégie…). | 🟠 |
| **Supercomputer** | Agent IA avec skills, connecteurs (Slack, Drive…), mémoire, tâches planifiées, choix du modèle de langage. | 🟠 (plus tard) |
| **AI Motion Designer** | Animations After Effects générées par un agent. | 🟠 (plus tard) |
| **Photo to 3D / Scene Builder 3D** | Photo vers modèle 3D ; scène 3D, angles, vidéo. | 🟢 / 🟠 |

---

## 9. Apps en un clic (`/apps`) et effets (`/effects`)

### 9.1 Apps (environ 40)

| Catégorie | Apps |
|---|---|
| Professional | Virality Predictor · Expand image · Angles 2.0 · Shots · Transitions · Color grading · What's Next? (8 suites possibles d'une scène) · Behind the Scenes · Zooms |
| Enhance & Style | Skin Enhancer · AI Stylist (cabine d'essayage) · Relight · Outfit Swap · Style Snap |
| Face & Identity | Face Swap · Headshot Generator · Character Swap 2.0 · Recast (vidéo) · Video Face Swap |
| Video Editing | ClipCut · Urban Cuts (vidéos de tenues calées sur le rythme) · Video Background Remover · Breakdown · Japanese Show |
| Ads & Products | Click to Ad · Billboard Ad · Bullet Time Scene · Truck Ad · Bullet Time White |
| Games & Characters | Game Dump · Nano Strike · Nano Theft · Simlife · Plushies |
| Extras | AI Meme Generator · Background Remover · Micro-Beasts · Signboard · Paint App |
| Trending | On Fire · Skibidi · Mukbang · Cloud Surf · Idol |
| App « Match Cut + Tracelab » | Match cuts, suivi d'objets et de visages, filtres VHS, CRT, thermique, glitch, Nokia, vision nocturne… |

### 9.2 Effets vidéo (environ 87)
Floating fall, Vanish, Eyes in, Cutout, Wild ride, Bullet time, Earth zoom, Clones, Infinite clones, Melting, Street colossus, World morphing, Selfception, Frozen in motion, Architecture wave, Burning man, Comic, Particles, Moonwalk, Fairytale castle…

### 9.3 Autres galeries de presets
- **Marketing Studio** : environ 650 templates (product shot, avec personne, hypermotion, mixed media, 2D motion, SaaS motion, UGC).
- **Genjutsu** : mouvements tendance et styles qui redessinent une vidéo.
- **Isekai** : templates individuel, couple, famille, amis.
- **Soul** : styles. **Katana** : presets communautaires.

> 💡 **À retenir** : une app ou un effet, c'est **un prompt modèle + un modèle + des réglages + des emplacements d'entrée** (photo, produit…), parfois enchaînés en plusieurs étapes (*chain*). C'est le cœur de la valeur perçue, et c'est à 100 % reproductible : il suffit d'écrire nos propres recettes.

---

## 10. Éléments réutilisables (« My elements »)

- **Personnages** (Soul ID, fiches AI Influencer) · **Lieux** · **Produits** · **Marques** (couleurs, ton) · **Avatars** · **Voix** (prédéfinies ou clonées).
- Cités dans les prompts avec `@`.

## 11. Organisation (utile même pour un seul utilisateur)

- **Historique** (My generations), avec filtres et la possibilité de **refaire** une génération (Recreate) ou de **réessayer**.
- **Favoris.**
- **Projets** et **dossiers.**
- Pour chaque fichier : **prompt et réglages d'origine** conservés.
- **Médiathèque** : upload, import depuis une URL.

---

## 12. Hors périmètre (un seul utilisateur, en local)

Connexion et comptes · abonnements, crédits, essais, paiements · équipes et workspaces · **Collab** (projets partagés, chat, appels vidéo) · communauté, profils, concours, Arena, subventions · publication TikTok et Meta Ads · partage public · Academy et blog · location de GPU · extension Chrome.

> Une seule chose de cette catégorie mérite d'être gardée : **un suivi de nos dépenses API** (coût estimé avant de générer, total consommé), puisqu'on paie directement fal.ai et kie.ai.

---

## 13. Ce qui est propriétaire (🔴) et les alternatives possibles

| Fonction Higgsfield | Alternative possible |
|---|---|
| Soul 2.0 / Soul ID (personnage constant) | Entraînement de LoRA FLUX 2 ou 3 (fal.ai), ou références multiples (Nano Banana, Seedream, Kling) |
| Soul Cinema / Cinema Studio | Veo, Kling 4 ou Seedance 2.5 + notre bibliothèque de prompts « caméra, objectif, lumière, genre, époque » |
| Genjutsu (transfert de mouvement) | Kling Motion Control (fal.ai, kie.ai), Wan Animate Move (kie.ai) |
| Isekai / Recast (remplacer des personnes) | Wan Animate Replace (kie.ai), PixVerse Swap (fal.ai) |
| Intone (personnes qui parlent) | Synthèse vocale + OmniHuman, Kling Avatar, Infinitalk ou sync.so |
| Recettes des studios, apps et effets | À écrire nous-mêmes |

---

## 14. ✏️ Tes ajouts et priorités

> Pour chaque fonction, indique **V1** (première version), **V2** ou **Plus tard**. Ajoute ce qui manque.

- …

---

## 15. Prochaines étapes

1. Toi : **classer les fonctions** (V1, V2, plus tard).
2. Nous : choisir l'**architecture locale** (voir la proposition à la fin de [`comparatif-fournisseurs.md`](comparatif-fournisseurs.md)).
3. Nous : construire la V1.
