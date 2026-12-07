# Comparatif fal.ai / kie.ai pour les fonctions de Higgsfield

> **Méthode** : on a téléchargé le catalogue complet de chaque fournisseur en décembre 2026 (**fal.ai : 1 378 endpoints** via son API publique ; **kie.ai : environ 460 endpoints** image, vidéo et audio via sa documentation et son sitemap), puis cherché chaque modèle utilisé par Higgsfield.
>
> ✅ disponible · ⚠️ partiel ou version différente · ❌ absent
>
> Les identifiants fal.ai sont ceux qu'on passera à l'API (ex. `fal-ai/veo3.1`). Pour kie.ai, c'est le nom de la page de documentation.

---

## 1. Synthèse

| | **fal.ai** | **kie.ai** |
|---|---|---|
| Couverture des modèles Higgsfield | **Très large** : quasiment tous les modèles d'image, de vidéo, d'audio et de 3D, plus les outils (upscale, détourage, profondeur, FPS, relight, essayage, LoRA) | **Bonne sur les gros modèles** vidéo et image ; faible sur la 3D, les utilitaires et une partie de l'audio |
| Exclusivités utiles | 3D (Meshy, Tripo, Hunyuan, SAM 3), entraînement LoRA, Ideogram 4.x, Recraft V4, FLUX 3.1, Veo 3.1 Lite, sync.so v3, relight, essayage virtuel, interpolation, Depth, détourage vidéo | **Wan Animate** (Move et Replace : alternative à Genjutsu et Isekai), **Runway Aleph**, **Suno** (musique complète), Kling Avatar |
| Prix | Prix « officiels » des éditeurs, en général | **Souvent nettement moins cher** (voir section 7) |
| Fonctionnement de l'API | File d'attente + suivi de statut + webhook ; SDK JavaScript et Python officiels | `createTask` → identifiant de tâche → **interrogation régulière** du statut, ou webhook (callback) |
| En local | Rien de spécial : la clé API suffit | Rien de spécial : la clé suffit. On interroge le statut, car les webhooks demandent une adresse publique. |

**Recommandation** : **fal.ai comme fournisseur principal**, parce qu'il couvre tout, et **kie.ai en second** pour (1) les modèles vidéo chers quand il est moins cher, et (2) ce que fal.ai n'a pas (Wan Animate, Aleph, Suno). L'application aura une couche « fournisseur » qui permet de choisir, pour chaque modèle, qui l'exécute.

---

## 2. Images

| Modèle (Higgsfield) | fal.ai | kie.ai |
|---|---|---|
| GPT Image 2 / 2.5 / 2.6 (Flare, Sunburst) | ✅ `openai/gpt-image-2`, `openai/gpt-image-2.6/{flare,sunburst}/{text-to-image,edit}` | ✅ GPT Image 2, 2.5, 2.6 (Flare, Economy) |
| OpenAI Hazel | ❌ | ❌ |
| Nano Banana Pro | ✅ `fal-ai/nano-banana-pro` (+ `/edit`) | ✅ |
| Nano Banana 2 / 2.1 / 2 Lite | ✅ `fal-ai/nano-banana-2`, `google/nano-banana-2.1` (+ `/edit`) | ✅ (dont 2 Lite) |
| Seedream 5.5 | ✅ `bytedance/seedream/v5.5/{text-to-image,edit,layerize}` | ✅ (dont séparation en calques) |
| Seedream 5.0 Pro / Flash / Lite | ⚠️ Pro seulement : `bytedance/seedream/v5/pro/...` | ✅ Pro, Flash, Lite |
| Seedream 4.5 | ✅ | ✅ |
| FLUX.2 (pro, flex, max) | ✅ (49 variantes, dont LoRA et entraînement) | ⚠️ Flux-2 et Flux-2 Pro |
| FLUX 3 / 3.1 | ✅ `blackforestlabs/flux-3.1/{text-to-image,edit-image}` | ⚠️ FLUX 3 Klein seulement |
| Flux Kontext | ✅ | ✅ |
| FLUX.2 Pro Outpaint | ✅ `fal-ai/flux-2-pro/outpaint` | ❌ |
| Kling Image O1 / O3 / V3 / 4.0 | ✅ `fal-ai/kling-image/...` | ✅ Kling 4.0 Image |
| Grok Image / 2.0 | ✅ `xai/grok-imagine-image/...` | ✅ (dont « Segment Edit ») |
| Ideogram 4.5 / 4.6 / Vector | ✅ `ideogram/v4.5`, `ideogram/v4.6`, `ideogram/vector/...` | ❌ (V3 seulement) |
| Recraft V4.1 (dont vectoriel) | ✅ `fal-ai/recraft/v4.1/...` | ❌ (upscale et détourage seulement) |
| MiniMax H3 Image | ✅ | ✅ |
| Z Image | ✅ | ✅ |
| Topaz (upscale image) | ✅ `topaz/...` | ✅ |
| Upscale image (autres) | ✅ Clarity, SeedVR, Bria, Recraft | ✅ Kie Upscale, Recraft Crisp |
| Détourage image | ✅ Bria, BiRefNet… | ✅ Recraft Remove Background |
| Séparation en calques (Layers) | ✅ Seedream layerize, `fal-ai/qwen-image-layered` | ✅ Seedream Layer Decomposition |
| Relight | ✅ `fal-ai/iclight-v2`, `bria/fibo-edit/relight` | ❌ |
| Essayage virtuel (AI Stylist, Outfit Swap) | ✅ `fal-ai/fashn/tryon/v1.6` | ❌ |
| Face swap photo | ❌ dédié (faisable avec Nano Banana ou Seedream en édition) | ❌ dédié (idem) |
| **Entraînement de personnage** (alternative à Soul ID) | ✅ `fal-ai/flux-2-trainer`, `flux-3/klein/base/trainer`, Z Image trainer… | ❌ |

## 3. Vidéo

| Modèle (Higgsfield) | fal.ai | kie.ai |
|---|---|---|
| Veo 3.1 (+ extension, image de début et de fin) | ✅ `fal-ai/veo3.1`, `/fast`, `/extend-video` | ✅ Generate / Extend Veo 3.1 |
| Veo 3.1 Lite | ✅ `fal-ai/veo3.1/lite` | ❌ |
| Gemini Omni Flash 1.1 / 1.2 | ✅ `google/gemini-omni-flash/...` | ✅ |
| Kling 4.0 / 4.0 Flash | ✅ `kling/v4/...`, `kling/v4/flash/...` | ✅ |
| Kling 3.0 / O3 (Omni), 4K | ✅ `fal-ai/kling-video/o3/...`, `/v3/...` | ✅ |
| Kling 2.6 | ✅ | ✅ |
| Kling Motion Control (2.6 / 3.0) | ✅ `fal-ai/kling-video/v3/pro/motion-control` | ✅ |
| Kling édition vidéo (O1 / O3) | ✅ `.../video-to-video/edit` | ⚠️ |
| Seedance 2.5 / 2.5 Flash (+ brouillon) | ✅ `bytedance/seedance-2.5/us/...`, `/flash/...` | ✅ Seedance 2.5, Flash, Draft |
| Seedance 2.0 / Fast / Mini | ✅ | ✅ |
| MiniMax Hailuo 02 / 2.3 | ✅ (02) | ✅ (02 et 2.3) |
| MiniMax H3 / H3 Max (+ relight, recadrage, lipsync) | ✅ `minimax/h3-max/...` | ✅ |
| Wan 3.0 / Prime | ✅ `alibaba/wan-3.0/...` | ✅ |
| Wan 2.6 / 2.7 | ✅ (2.7, dont édition vidéo) | ✅ (2.6, dont flash) |
| **Wan Animate Move / Replace** (alternative à Genjutsu et Isekai) | ❌ | ✅ |
| Happy Wan / Prime (édition, extension) | ✅ `alibaba/happy-wan/...` | ✅ |
| Happy Horse 1.0 / 1.1 | ✅ | ✅ |
| Grok Video / 1.5 | ✅ `xai/grok-imagine-video/...` (dont édition et extension) | ✅ (dont extension et upscale) |
| FLUX 3 Video / Edit / Extend | ✅ `blackforestlabs/flux-3/...` | ❌ |
| MAGI-2 | ❌ | ❌ |
| **Runway Aleph** (édition vidéo avancée) | ❌ | ✅ |
| Draw to Video | ❌ (à construire : image annotée → image vers vidéo) | ❌ |

## 4. Outils vidéo

| Outil | fal.ai | kie.ai |
|---|---|---|
| Upscale vidéo | ✅ Topaz, SeedVR, ByteDance, Crystal, FLUX | ✅ Topaz, Kie, Grok |
| FPS Boost (interpolation) | ✅ `fal-ai/rife/video`, `fal-ai/film/video`, `topaz/interpolate/video` | ❌ |
| SDR vers HDR | ✅ `topaz/sdr-to-hdr/video` | ❌ |
| Détourage vidéo | ✅ `bria/video/background-removal`, `fal-ai/sam-3-1/video` | ❌ |
| Carte de profondeur | ✅ `fal-ai/depth-anything-video` | ❌ |
| Reframe | ✅ `minimax/h3-max/reframe-video`, `lightricks/ltx-2.5/reframe`, Luma | ❌ |
| Deflicker | ❌ (Topaz deblur ou denoise en partie) | ❌ |
| Lipsync | ✅ `fal-ai/sync-lipsync/v3`, Kling Lipsync, HeyGen, PixVerse | ⚠️ Volcengine lip sync |
| Avatar parlant (alternative à Intone) | ✅ OmniHuman v1.5 / v2, Kling AI Avatar v2, HeyGen Avatar 4 | ✅ OmniHuman 1.5, Kling Avatar, Infinitalk, LongCat Avatar |
| Remplacement de visage ou de personne en vidéo | ⚠️ `fal-ai/pixverse/swap` | ✅ Wan Animate Replace |

## 5. Audio

| Fonction | fal.ai | kie.ai |
|---|---|---|
| ElevenLabs TTS v4 / v4 Turbo / v3 / dialogues | ✅ `elevenlabs/tts/eleven-v4`, `text-to-dialogue` | ✅ v4, v3, Turbo 2.5 |
| ElevenLabs Music v2 / v2.5 | ✅ `elevenlabs/music/v2.5` | ❌ |
| Musique complète avec paroles | ✅ MiniMax Music, Mureka, CassetteAI… | ✅ **Suno** (génération, extension, voix, instrumental, clip, WAV, paroles…) |
| Doublage | ✅ `fal-ai/elevenlabs/dubbing`, `bytedance/seed-audio-1.5/video-dubbing`, VEED | ✅ Seed Audio 1.5 Video Dubbing |
| Voice Change | ✅ `fal-ai/elevenlabs/voice-changer`, Chatterbox | ❌ |
| Clonage de voix | ✅ `fal-ai/minimax/voice-clone`, Qwen 3 TTS clone | ⚠️ (via Suno voice) |
| MiniMax Speech (2.6 / 2.8 HD) | ✅ (jusqu'à 2.6) | ❌ |
| Seed Audio 1.0 / 1.5, Seed Speech | ✅ | ✅ (1.5) |
| Qwen Audio TTS | ✅ `alibaba/qwen-audio-3-tts` | ❌ |
| Séparation des pistes | ✅ Seed Audio 1.5, Demucs, SAM Audio | ✅ Seed Audio 1.5, Suno |
| Bruitages | ✅ ElevenLabs SFX v3, CassetteAI, Stable Audio | ❌ |

## 6. 3D

| Fonction | fal.ai | kie.ai |
|---|---|---|
| Meshy 6 / 7 (texte ou image vers 3D, rigging, animation) | ✅ `fal-ai/meshy/...` | ❌ |
| Tripo H3.1 / H3.5 (image, multivue, texte) | ✅ `tripo3d/...` | ❌ |
| Hunyuan3D v3 / v3.1 | ✅ | ❌ |
| SAM 3 3D Objects / Body | ✅ `fal-ai/sam-3/3d-objects`, `3d-body` | ❌ |

---

## 7. Quelques prix relevés (décembre 2026)

> ⚠️ Les comparaisons sont **indicatives**. kie.ai affiche des prix « **à partir de** » (configuration la moins chère), alors que fal.ai donne le prix de la configuration standard. Pour décider, il faudra comparer à configuration égale.

| Modèle | fal.ai | kie.ai (« à partir de ») |
|---|---|---|
| Nano Banana Pro | 0,15 $ / image (4K : ×2) | 0,09 $ / image |
| Seedream 5.5 | 0,03 $ / image (1K) · 0,12 $ (4K) | 0,0072 $ / image |
| Seedance 2.5 | 0,47 $ / s (720p) · 1,16 $ / s (1080p) | 0,085 $ / s |
| Kling 4.0 | 0,157 $ / s (720p) · 0,235 $ / s (1080p) | 0,0425 $ / s |
| Veo 3.1 | 0,20 $ / s sans audio · 0,40 $ / s avec audio | 0,025 $ / vidéo (sans doute la version la plus légère) |
| Wan 3.0 | 0,10 $ / s (720p) · 0,20 $ / s (1080p) | 0,04 $ / s |
| ElevenLabs TTS | — | 0,028 $ / 1 000 caractères |

À première vue, **kie.ai est 2 à 5 fois moins cher** sur la vidéo. C'est un argument fort pour faire passer la vidéo par kie.ai quand il propose le modèle.

---

## 8. Ce qu'aucun des deux ne fournit

| Manque | Solution |
|---|---|
| Modèles propriétaires Higgsfield (Soul, Cinema Studio, Genjutsu, Isekai, Intone) | Alternatives : voir section 13 de l'analyse |
| OpenAI Hazel, MAGI-2 | Ignorer, ou passer par l'éditeur en direct plus tard |
| Draw to Video | À construire : annotations sur l'image → Nano Banana → image vers vidéo |
| Deflicker | Topaz en partie, ou ignorer |
| Face swap photo dédié | Édition par référence (Nano Banana, Seedream, FLUX) |
| Recettes des apps, effets et studios | **À écrire nous-mêmes** (prompts + enchaînements) |

---

## 9. Proposition d'architecture locale (à valider)

```
Navigateur (localhost:3000)
   │  interface : générateur image / vidéo / audio, outils, studios, historique
   ▼
Application Next.js (React + routes API côté serveur)
   │  - clés API dans un fichier .env.local (jamais envoyées au navigateur)
   │  - « registre de modèles » : pour chaque modèle, ses paramètres et son fournisseur (fal ou kie)
   │  - couche fournisseur : falProvider / kieProvider → même interface submit / status / result
   │  - suivi des tâches par interrogation régulière (pas besoin d'adresse publique)
   ▼
Stockage local
   - SQLite : historique, prompts, réglages, éléments, favoris, projets, coûts
   - dossier ./storage : images, vidéos et sons téléchargés (les liens des fournisseurs expirent)
```

**Pourquoi ces choix**
- **Next.js** : interface et serveur dans un seul projet, `npm run dev` et c'est lancé.
- **SQLite** : un simple fichier, rien à installer, et migrable plus tard vers Postgres si besoin.
- **Registre de modèles** : ajouter un modèle se résume à ajouter une entrée (paramètres, ratios, fournisseur). L'interface se construit automatiquement à partir de ces entrées, comme chez Higgsfield.
- **Recettes** (presets, apps, effets) : des fichiers de configuration (prompt modèle, modèle, réglages, emplacements d'entrée, étapes), faciles à ajouter un par un.
