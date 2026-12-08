# Comment Higgsfield fonctionne (source officielle)

> **Source** : les « workflows » que Higgsfield publie officiellement pour les agents IA, via son connecteur (MCP), c'est-à-dire la documentation qu'ils donnent à Claude ou ChatGPT pour piloter leurs studios. Ce n'est pas de la rétro-ingénierie : c'est leur propre mode d'emploi.
> On s'en sert pour comprendre **la structure** (étapes, modèles, réglages). On écrit **nos propres** prompts.

---

## 1. Le principe général

Les fonctions « intelligentes » de Higgsfield (pubs UGC, photoshoots produit, Ad Multiplier, Shorts…) ne sont pas un modèle magique. Ce sont des **enchaînements d'étapes pilotés par un modèle de langage (LLM)** :

1. **Recueil** des informations (produit, format, durée), avec au plus quelques questions.
2. **Choix d'un « mode »** parmi une liste fermée (par exemple 6 formats d'UGC, 10 modes de photoshoot).
3. **Construction du prompt** à partir d'un **gabarit par mode**, enrichi de vocabulaire photo, de références de style et de **prompts négatifs**.
4. **Génération par lots** (plusieurs variantes en parallèle), avec suivi par interrogation régulière du statut.
5. **Contrôle visuel** du résultat par le LLM (produit fidèle, texte correct, cohérence), puis **au plus 2 retouches** ciblées par image.
6. **Assemblage** (montage, sous-titres, musique) avec **ffmpeg** dans un environnement serveur.
7. **Enregistrement** dans l'historique.

➡️ **Conséquence pour nous** : il nous faut un **LLM** (décision C1) et **ffmpeg** (décision C2). C'est exactement l'architecture de Higgsfield.

---

## 2. Photoshoot produit (`product-photoshoot`)

- **Modèle unique** : Nano Banana Pro en **2K**, la photo du produit passée en référence.
- **10 modes** : product shot (studio, catalogue), lifestyle scene, gros plan produit + personne, pin Pinterest, bannière, carrousel (3 à 10 visuels), pack de pubs, essayage sur modèle virtuel, produit conceptuel (lévitation, éclaboussure, rendu 3D), restyle.
- **Par défaut** : 3 variantes, style « studio propre », format 1:1, couleurs tirées du produit.
- **Prompt** : gabarit par mode + règles de typographie + vocabulaire photo + références de photographes **traduites en descriptions** (lumière, palette, composition ; jamais de noms dans le prompt) + prompts négatifs.
- **Cohérence** : on génère la 1re image, puis on la réutilise comme référence pour les autres variantes.
- **Retouche** : au plus 2 par image, en partant toujours de la dernière version de cette image.

## 3. Vidéo UGC (`ugc-video`)

- **6 formats** : review (un créateur présente le produit, format par défaut), product (voix off, produit seul), unboxing, try-on, tutorial (étiquettes « Step N »), website (visite d'un site à partir de vraies captures).
- **Chaîne de modèles** :
  1. **planche (board)** de référence avec **GPT Image 2.6** ;
  2. **nettoyage** de la planche avec **Seedream 5.5** (obligatoire) ;
  3. **contrôle visuel** ;
  4. **vidéo** avec **Seedance 2.5** en mode `omni_reference`, **audio natif activé** (la voix est générée avec la vidéo, pas de synthèse vocale séparée).
- **Durée** : planification en clips, puis **assemblage** et sous-titres optionnels via le workflow de montage (ffmpeg).
- **Personnage UGC** : généré (dont une variante Soul 2.0) ou fourni.

## 4. Autres workflows officiels (à explorer au fil des étapes)

`ad-multiplier` · `video-montage` · `character-sheet` · `faceless-video` · `thumbnail-generation` · `sfx` (bruitages) · `dubbing` · `higgsfield-enhance-video` (upscale via Kling edit) · `ads-studio` · `genjutsu` · plus environ 80 **recettes** nommées : hero-shot, flatlay, in-hand, water-splash, ice-capsule, product-spin, push-in, whip-pan, liquid-wrap, before-after, three-reasons, reel-cover, unboxing, specs…

---

## 5. Leurs règles de bon usage (on les reprend)

- **Identité** : n'utiliser que des personnes qui ont donné leur accord ; une seule personne réelle par création ; pas d'usurpation d'identité.
- **Pubs** : ne jamais inventer d'avis, de résultats, de mesures, de témoignages ou d'usage personnel ; ne reprendre que les **arguments fournis** par l'utilisateur.
- **Modération** : si un modèle refuse, on s'arrête ; on ne contourne pas en changeant de fournisseur ou en retirant les références.
- **Coûts** : ne jamais relancer tout un lot quand une seule image échoue ; au plus 1 nouvelle tentative en cas d'erreur technique.

---

## 6. Ce que ça change dans notre projet

| Décision | Avant | Maintenant (aligné sur Higgsfield) |
|---|---|---|
| C1 LLM | Proposé | **Indispensable** : il orchestre les studios, écrit les prompts et contrôle les résultats. Il doit **voir les images** (LLM multimodal). |
| C2 ffmpeg | Proposé | **Indispensable** : montage, sous-titres, assemblage des clips UGC |
| Recettes | « Prompt + modèle + réglages » | **Gabarit par mode + vocabulaire + négatifs + étapes + contrôle qualité + retouches** |
| Modèles par défaut | Libre | Photoshoot produit : **Nano Banana Pro 2K**. UGC : **GPT Image 2.6 → Seedream 5.5 → Seedance 2.5** (audio natif) |
