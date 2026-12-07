# Points ouverts : limites, zones floues et décisions à prendre

> Tout ce qu'on ne peut pas reproduire, ce qui reste incertain, et ce sur quoi on doit se mettre d'accord **avant de construire**.
> Chaque point a une **proposition**. Il suffit d'écrire ✅ (d'accord) ou ta décision dans la colonne « Ta décision ».

---

## A. Ce qu'on ne peut pas reproduire à l'identique

| # | Limite | Pourquoi | Proposition | Ta décision |
|---|---|---|---|---|
| A1 | **Modèles maison de Higgsfield** : Soul, Soul Cinema, Cinema Studio, Genjutsu, Isekai, Intone | Ils n'existent que chez Higgsfield, aucune API publique | Les remplacer par les meilleures alternatives (voir A1 bis), choisies **en les testant côte à côte**. Le rendu sera proche, pas identique. | |
| A2 | **Leurs recettes internes** : prompts et enchaînements des presets, apps, effets et studios | Calculées sur leurs serveurs, invisibles | **Écrire nos propres recettes** et les améliorer sur de vrais résultats. C'est le gros du travail qualité. | |
| A3 | **Leurs images et vidéos d'aperçu** (vignettes des presets) | Ce sont leurs contenus, protégés par le droit d'auteur | Générer **nos propres aperçus** (coût : quelques dollars pour toute la bibliothèque) ou afficher un simple texte | |
| A4 | **Bibliothèque de mouvements tendance** (danses, gestes) pour le transfert de mouvement | Leurs vidéos de référence leur appartiennent | Tu fournis tes vidéos de référence (filmées par toi ou libres de droits). L'application les range en bibliothèque. | |
| A5 | **MAGI-2, OpenAI Hazel, Draw to Video, Deflicker** | Absents de fal.ai et de kie.ai | Ignorer pour l'instant (aucun n'est essentiel à tes usages) | |

### A1 bis. Alternatives proposées aux modèles maison

| Higgsfield | Alternative | Niveau de confiance |
|---|---|---|
| Soul ID (avatar de toi) | Références multiples (Nano Banana Pro) **ou** LoRA entraîné (FLUX sur fal.ai) | 🟢 Bon, à valider sur tes photos |
| Soul 2.0 (réalisme UGC) | Nano Banana Pro, Seedream 5.5 + recettes de style « photo smartphone » | 🟡 À tester |
| Genjutsu (mouvement) | Kling Motion Control, Wan Animate Move | 🟢 Bon |
| Isekai / Recast (remplacer une personne) | Wan Animate Replace (kie.ai) | 🟡 À tester |
| Intone (avatar qui parle) | OmniHuman, Kling Avatar, Infinitalk, sync.so | 🟡 À tester : c'est le point le plus sensible pour les UGC |

---

## B. Zones floues (à éclaircir par des tests)

| # | Sujet | Ce qui est flou | Proposition | Ta décision |
|---|---|---|---|---|
| B1 | **Prix réels kie.ai vs fal.ai** | kie.ai affiche des prix « à partir de » (configuration minimale) | Mesurer le prix réel des 10 modèles principaux à réglage égal, puis choisir le fournisseur par défaut de chaque modèle. Tu pourras toujours forcer l'un ou l'autre. | |
| B2 | **LoRA entraîné et modèles compatibles** | Un LoRA ne marche qu'avec la famille de modèles sur laquelle il a été entraîné (FLUX), pas avec Nano Banana, Kling ou Veo | En vidéo, l'avatar passe par une **image de départ** générée avec le LoRA ou les références. Comparer les deux méthodes sur tes photos et garder la meilleure. | |
| B3 | **Clonage de ta voix** | Le meilleur fournisseur (ElevenLabs, MiniMax, Qwen) dépend du rendu en français | Tester les 3 sur ton enregistrement et garder le meilleur | |
| B4 | **Filtres de sécurité des fournisseurs** | Certains modèles refusent les visages réels, les personnes connues ou certains contenus. L'avatar de toi peut être bloqué par certains modèles. | L'application affiche clairement le refus et propose un autre modèle | |
| B5 | **Click to Ad** (pub depuis une URL produit) | Beaucoup de sites (Amazon…) bloquent la lecture automatique de leurs pages | Lecture automatique quand c'est possible, sinon tu colles le texte et les photos du produit | |
| B6 | **Liens des fichiers générés** | Les liens fournis par fal.ai et kie.ai expirent | Tout télécharger automatiquement sur ton disque | |

---

## C. Décisions techniques à prendre

| # | Sujet | Pourquoi c'est important | Proposition | Ta décision |
|---|---|---|---|---|
| C1 | **Modèle de langage (LLM)** pour l'« intelligence » de l'app : améliorer les prompts, écrire les scripts (Shorts, pubs UGC), lire une page produit, analyser une image, prédire la viralité | Sans LLM, beaucoup de fonctions intelligentes de Higgsfield sont impossibles | Utiliser un LLM **via kie.ai ou fal.ai** (mêmes clés, rien de plus à créer). Option : une clé Claude/OpenAI directe plus tard. | |
| C2 | **Montage et sous-titres** | Couper, assembler, incruster des sous-titres et ajouter la musique se font en local | Installer **ffmpeg** (gratuit) sur ton PC, automatiquement via le script d'installation | |
| C3 | **Je développe sur Linux (dans le cloud), tu utilises Windows** | Je ne peux pas tester directement sur ton PC | Je teste tout ici (y compris de vraies générations) ; toi tu lances la version finale. Option : relier ton PC à cette session (Remote Control) pour que je teste chez toi. | |
| C4 | **Où vont tes fichiers** | Les vidéos prennent de la place | Un dossier `Higgy/storage` sur ton disque, configurable | |
| C5 | **Récupérer les mises à jour** | Le code est sur GitHub, ton PC doit le télécharger | Un script `mettre-a-jour.bat` en un double-clic (pas besoin de connaître Git) | |
| C6 | **Interface** | On ne copie pas l'identité visuelle de Higgsfield | Notre propre design sombre et épuré, avec une ergonomie inspirée (générateur à gauche, résultats à droite, `@` pour les éléments) | |
| C7 | **Budget des tests** | Les vidéos coûtent de 0,05 à 1 $ par seconde selon le modèle | Plafond de **20 $** pour toute la phase de tests, avec un bilan des dépenses à chaque étape | |

---

## D. Cadre légal et bon usage (pour info)

- **Ton avatar** : aucun problème avec ton propre visage et ta propre voix. Pour quelqu'un d'autre, **accord écrit** de la personne.
- **Contenu IA dans les pubs** : les plateformes (TikTok, Meta) et la réglementation européenne demandent de **signaler les contenus générés par IA**, surtout ceux qui montrent une personne réaliste. On pourra ajouter un marquage automatique.
- **Marques et produits** : n'utilise que tes produits ou ceux de clients qui t'y autorisent.
- **Conditions d'utilisation** de fal.ai et kie.ai : usage commercial autorisé, mais chaque modèle peut avoir ses propres règles.
