# Périmètre du projet

> **Usages visés** : 1) publicités produit · 2) influenceurs IA · 3) contenus pour les réseaux sociaux.
> On garde **toutes les fonctions de Higgsfield liées à ces usages**, découpées en étapes de livraison.
> Fournisseurs : fal.ai (principal) et kie.ai (complément). Voir [`comparatif-fournisseurs.md`](comparatif-fournisseurs.md).

---

## Socle commun (nécessaire à tout le reste)

| Fonction | Équivalent Higgsfield | Étape |
|---|---|---|
| Générateur d'images : tous les modèles, références, masque, ratios, 1 à 4 résultats | Create Image | V1 |
| Générateur vidéo : texte, images de début et de fin, références image/vidéo/audio, extension, audio | Create Video | V1 |
| Générateur audio : synthèse vocale, clonage de voix, changement de voix, traduction, musique, bruitages | Audio | V1 |
| Historique avec possibilité de refaire une génération (prompt et réglages conservés), favoris, projets, dossiers | My generations, Projects | V1 |
| Éléments réutilisables : **personnages, produits, marques, lieux, voix**, cités avec `@` | My elements | V1 |
| Suivi des dépenses API (estimation avant génération, total) | — | V1 |
| Moteur de **recettes** (prompt modèle + modèle + réglages + emplacements d'entrée + étapes) | Presets, Apps, Effects | V1 |

## 1. Publicités produit

| Fonction | Équivalent Higgsfield | Modèles envisagés | Étape |
|---|---|---|---|
| Fiche produit (photos, description) et charte de marque (couleurs, ton, public) | Products, Brands | — | V1 |
| **Product shots** : packshots mis en scène à partir de templates | Marketing Studio, Product shot | Nano Banana Pro, Seedream 5.5, GPT Image 2.6 | V1 |
| Produit + personne (avatar ou influenceur qui tient ou porte le produit) | Product shots people | Nano Banana Pro, Seedream | V1 |
| **Product motion** : produit animé (hypermotion, macro, rotation) | Marketing Studio, Motion | Kling 4, Seedance 2.5, Veo 3.1 | V1 |
| Affiches et visuels pour les places de marché | Posters, Marketplace | GPT Image 2.6, Ideogram 4.6 (texte) | V2 |
| **Vidéo UGC** (un avatar présente le produit face caméra) | Marketing Studio, UGC | Synthèse vocale + OmniHuman ou Kling Avatar, Seedance | V2 |
| **Click to Ad** : URL produit → récupération des infos → pubs | Click to Ad | Lecture de la page + recettes | V2 |
| **Ad Multiplier** : décliner une pub (langue, audience, produit, accroche, appel à l'action) | Ad Multiplier | Seedance 2.5, Runway Aleph (kie), doublage | V2 |
| Apps pub : Bullet Time, Billboard, Truck Ad | Apps, Ads & Products | Recettes | V2 |
| Formats narratifs : drama ad, singing ad, cartoon, claymation, objet qui parle | Ads Studio | Enchaînements de plusieurs étapes | V3 |
| Virality Predictor (score de l'accroche) | Virality Predictor | Modèle de langage multimodal | V3 |

## 2. Influenceurs IA

| Fonction | Équivalent Higgsfield | Modèles envisagés | Étape |
|---|---|---|---|
| **Créateur de personnage** : type et une vingtaine d'attributs (visage, corps, coiffure, style…) ou à partir d'une photo | AI Influencer | Nano Banana Pro, Seedream | V1 |
| **Fiche personnage** multi-vues | Character sheet | Nano Banana Pro | V1 |
| **Personnage constant** dans toutes les générations | Soul ID | Références multiples ; **entraînement LoRA** (fal) en V2 | V1 / V2 |
| Séances photo : tenues, lieux, poses, angles, plans, zooms | Soul, Angles, Shots, Zooms | Nano Banana, Seedream, FLUX | V1 |
| Styles et moodboards (looks photo : argentique, flash, Y2K…) | Soul Moodboard | Recettes de prompt + références | V1 |
| **Faire parler le personnage** (texte → voix → vidéo synchronisée) | Intone, Lipsync Studio | ElevenLabs, OmniHuman, Kling Avatar, sync.so | V1 |
| **Transfert de mouvement** : le personnage reproduit une danse ou un geste d'une vidéo | Genjutsu | Kling Motion Control, Wan Animate Move (kie) | V1 |
| Bibliothèque de **mouvements tendance** (vidéos de référence) | Genjutsu trending | Tes propres vidéos de référence | V2 |
| **Remplacer une personne** dans une vidéo par le personnage | Isekai, Recast | Wan Animate Replace (kie) | V2 |
| Essayage de tenues | AI Stylist, Outfit Swap | FASHN try-on (fal) | V2 |
| Changer décor, tenue ou produit en gardant la performance | AI Influencer, Swap scene | Kling O3 edit, Happy Wan edit, Aleph | V2 |
| Retouche de peau, portrait studio | Skin Enhancer, Headshot | Recettes et upscale | V2 |

### 2 bis. Avatar de soi-même (à partir de vraies photos)

> Uniquement avec **tes propres photos**, ou celles de personnes qui ont donné leur accord.

| Fonction | Équivalent Higgsfield | Méthode envisagée | Étape |
|---|---|---|---|
| **Import de photos** (10 à 20, plusieurs angles, expressions, éclairages) avec contrôle qualité : netteté, visage visible, variété | Soul ID Character | Vérification automatique + conseils | V1 |
| **Avatar par références** : l'avatar est généré à partir de 3 à 10 photos de référence à chaque fois, sans entraînement | Soul ID (rapide) | Nano Banana Pro / 2.1, Seedream 5.5, Kling Image (références multiples) | V1 |
| **Avatar entraîné** (LoRA) : un modèle personnel entraîné sur tes photos, pour une ressemblance maximale et constante | Soul ID Character | Entraînement FLUX.2 ou FLUX 3 sur fal.ai (quelques minutes, coût unique) | V1 |
| Comparaison des deux méthodes sur un même prompt, pour garder la meilleure | — | — | V1 |
| **Ta voix** : clonage à partir d'un enregistrement de 30 s à quelques minutes | Voice clone | ElevenLabs, MiniMax voice clone, Qwen TTS clone (fal) | V1 |
| **Avatar qui parle** avec ta voix et ton visage (face caméra, UGC) | Intone, Lipsync Studio | Photo de l'avatar + voix clonée → OmniHuman, Kling Avatar, sync.so | V1 |
| Avatar qui reproduit un mouvement ou une danse | Genjutsu | Kling Motion Control, Wan Animate Move | V1 |
| Te remplacer dans une vidéo existante | Isekai, Recast | Wan Animate Replace (kie) | V2 |
| Utiliser ton avatar dans les pubs produit et les contenus réseaux (élément `@moi`) | My elements | Élément personnage réutilisable | V1 |

## 3. Contenus pour les réseaux

| Fonction | Équivalent Higgsfield | Modèles envisagés | Étape |
|---|---|---|---|
| Bibliothèque d'**effets vidéo** (clones, earth zoom, bullet time, melting…) | Effects (environ 87) | Nos recettes + Seedance, Kling, Veo | V1 (10 effets) → V2 (davantage) |
| Formats verticaux, **reframe** 9:16 | Reframe | MiniMax H3 reframe, LTX | V1 |
| Upscale image et vidéo, FPS Boost, détourage | Upscale, Edit Video | Topaz, SeedVR, RIFE, Bria | V1 |
| Transitions entre plans | Transitions | Image de début et de fin (Kling, Seedance) | V2 |
| **Shorts Studio** : sujet ou script → vidéo courte avec personnage, voix, style | Shorts Studio | Enchaînement : script → plans → vidéos → voix → montage | V2 |
| **Content Factory / Faceless** : vidéos virales sans visage | Content Factory | Idem | V2 |
| Mixed Media (styles visuels appliqués à une vidéo) | Mixed Media | Édition vidéo (Kling, Happy Wan) | V2 |
| Musique, bruitages, doublage et traduction | Audio | ElevenLabs, Suno (kie), Seed Audio | V1 / V2 |
| Storyboard (jusqu'à 8 scènes) | Popcorn | Nano Banana Pro | V2 |
| Montage simple : timeline, coupes, retouche d'un plan, export | Editing Room | ffmpeg en local + modèles | V3 |
| ➕ **Sous-titres automatiques** (pas chez Higgsfield) | — | Whisper (fal) + incrustation via ffmpeg | V2 |

---

## Écarté (hors usages)
Cinema Studio en mode film (on garde ses réglages caméra et lumière comme options de prompt) · Property Studio · Mangaka · Short Drama · Playables · 3D · Supercomputer · Collab, communauté, concours · comptes et paiements.
