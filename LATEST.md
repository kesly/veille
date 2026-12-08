# AI Watch — 2026-12-08 Matin

> Collecte : treg 4/4 sources (Reddit : aucun post exploitable retourné), 12 recherches extended, GitHub Trending ok, 4 pages lues, 5 items confirmés par une deuxième source.

## 🔥 Breaking

### OpenAI et Anthropic accélèrent leur migration cryptographique après avoir trouvé des failles
- **Quoi** : Déclaration commune : des chercheurs des deux labos ont trouvé séparément, en testant des modèles non publiés, des faiblesses dans une partie de la cryptographie qui protège Internet. Migration de leurs propres systèmes avancée au premier semestre 2027. Pas de menace immédiate selon eux, et les standards post-quantiques du NIST ne sont pas touchés.
- **Date** : 5-6 décembre 2026 (relayé le 7)
- **Lien** : https://www.cnbc.com/2026/12/06/openai-anthropic-accelerating-efforts-to-prevent-cryptography-attacks.html (aussi Quartz, Forbes)
- **Pourquoi c'est important** : Première fois que deux labos concurrents annoncent en commun que leurs modèles trouvent des failles dans des primitives cryptographiques. Fortune rapporte que la NSA envisage de restreindre la recherche en cryptographie par IA. Les détails techniques restent restreints.
- **Testable** : Non

### Cohere Transcribe 2 et Transcribe 2 Nano (reconnaissance vocale open-weight)
- **Quoi** : Modèle STT d'environ 2 Md de paramètres (Nano : environ 450 M), 14 langues, horodatage au mot, détection automatique de la langue. Licence Apache 2.0. Cohere annonce le meilleur WER parmi les modèles ouverts ; les sources divergent sur le classement face aux API commerciales.
- **Date** : 7 décembre 2026
- **Lien** : https://cohere.com/blog/transcribe-2 (HN 286 pts ; démo Simon Willison : https://simonwillison.net/2026/Dec/7/transcribe-2/)
- **Pourquoi c'est important** : STT open-weight sous licence permissive, utilisable en local et commercialement, avec une variante Nano pour l'edge.
- **Testable** : Oui — open-source, gratuit, poids sur Hugging Face (CohereLabs), démo web de Simon Willison.

### Gemini 4 Live et Gemini 4 Live Translate (Google)
- **Quoi** : Modèle vocal temps réel (latence annoncée 0,39 s, 79,6 % sur Tau Voice v2 contre 65,1 %) et traduction vocale dans plus de 70 langues, plus de 2 000 voix. Disponible dans l'app Gemini, Google Translate, Search Live ; en preview dans la Gemini Live API et AI Studio.
- **Date** : 2 décembre 2026 (lancement Product Hunt, 207 votes, le 7-8)
- **Lien** : https://www.producthunt.com/products/gemini-6
- **Pourquoi c'est important** : Les chiffres sont ceux de Google, non vérifiés indépendamment. L'accès via API ouvre la voie à des agents vocaux plus rapides.
- **Testable** : Oui — app Gemini, AI Studio (preview), payant selon l'usage API.

## 🆕 Nouveaux Outils & Produits

### Alibaba HappyWan (génération vidéo)
- **Quoi** : 4e génération de la série Wan, jusqu'à 45 s de vidéo en une passe, avec dialogue, musique et son. Lancé sur fal.
- **Date** : 7-8 décembre 2026
- **Lien** : https://technode.com/2026/12/08/alibaba-unveils-happywan-ai-video-model-with-up-to-45-seconds-of-video-generation-in-a-single-run/
- **Pourquoi c'est important** : Durée native très supérieure à la moyenne du marché ; la fiabilité sur tous types de scènes reste à démontrer.
- **Testable** : Oui — via fal (payant).

### OpenPencil (Product Hunt, 205 votes)
- **Quoi** : Espace de design open-source, auto-hébergeable, compatible Figma.
- **Date** : 8 décembre 2026
- **Lien** : https://www.producthunt.com/products/openpencil-2
- **Pourquoi c'est important** : Alternative self-hosted à Figma ; compatibilité réelle à vérifier.
- **Testable** : Oui — open-source.

### JetBrains Air in IDEs, Cruise, Opaline, HippO (agents de code)
- **Quoi** : JetBrains permet d'utiliser ses agents dans l'IDE (84 votes). Cruise : fabrique logicielle open-source du ticket à la PR relue (84). Opaline : analytics locales pour Claude Code, Codex et Antigravity (76). HippO : agents de code du poste, pilotés depuis le mobile (72).
- **Date** : 8 décembre 2026
- **Lien** : https://www.producthunt.com/products/jetbrains
- **Pourquoi c'est important** : Signal de l'outillage autour des agents de code (orchestration, observabilité). Un seul signal par produit, non recoupé.
- **Testable** : Oui — Cruise, Opaline et HippO sont open-source.

### GitHub Trending (inférence locale, skills d'agents)
- **Quoi** : Strata (installeur de gros modèles sur matériel grand public, 2 852 étoiles/jour), magnitude (inférence répartie GPU/RAM/SSD), basalt (inférence Blackwell), omlx (serveur Apple Silicon), openui (standard d'UI générative, 1 306), icm-architect et archify (skills d'agents), chrome-devtools-mcp, OpenCLI.
- **Date** : 8 décembre 2026
- **Lien** : https://github.com/trending?since=daily
- **Pourquoi c'est important** : Forte dynamique sur l'inférence locale. À examiner avec prudence : plusieurs repos sont récents et inconnus.
- **Testable** : Oui — open-source.

## 🧠 Mises à jour de Modèles

### Qwen4-35B-A3B (Alibaba, open-weight)
- **Quoi** : MoE 35 Md de paramètres dont 3 Md actifs, multimodal natif, contexte de 1 048 576 tokens, Apache 2.0. Qwen4-Max reste API uniquement.
- **Date** : 3-4 décembre 2026 (décalage de fuseau selon les sources)
- **Lien** : https://pandaily.com/qwen4-35b-a3b-open-weights
- **Pourquoi c'est important** : Premier Qwen4 ouvert, tient sur un seul GPU. Une variante « Looped » (MIT, +5,7 pts de moyenne sur 8 suites selon l'auteur, non vérifié) circule déjà : https://blog.tiltastech.com/projects/looped-qwen4-35b-recurrent-depth/. Un post X rapporte 432 tok/s sur un seul GPU, chiffre non vérifié.
- **Testable** : Oui — Hugging Face `Qwen/Qwen4-35B-A3B`, gratuit.

## 🔬 Research

### OpenAI : disproof annoncée de la conjecture de Poincaré lisse en dimension 4
- **Quoi** : OpenAI a publié 6 manuscrits (le principal : « Exotic four-spheres detected by Khovanov homology », 177 pages) et une formalisation Lean partielle. Elle ne couvre que l'existence d'au moins une 4-sphère exotique. Selon la PR, Lean et Comparator n'ont pas été exécutés.
- **Date** : 4 décembre 2026
- **Lien** : https://www.technology.org/2026/12/07/openai-exotic-four-spheres-smooth-4d-poincare-conjecture-lean/
- **Pourquoi c'est important** : Si elle est vérifiée, ce serait un résultat majeur de topologie obtenu par IA. Aucune vérification indépendante par des topologues à ce stade.
- **Testable** : Non

## 📝 À surveiller
- **Amazon Ergo** : modèle de code téléchargeable (agentic), signalé par un seul média ([Real Python](https://realpython.com/ai-news-weekly-2026-12-04/)). À confirmer.
- **Cursor devient Grok Build** : un seul recoupement ; les handles Slack/GitHub passent de @Cursor à @Build à partir du 7 décembre.
- **NSA et recherche cryptographique par IA** : restrictions envisagées ([Fortune](https://fortune.com/2026/12/07/nsa-looks-to-tighten-grip-ai-companies-research)). Sources divergentes sur la pause de Google.
- **Financement** : Cognition (Devin), plus de 3 Md$ levés pour environ 78 Md$ de valorisation selon la presse ; Baseten 3 Md$ ; Discovery Loop (Jeff Dean) seed de 1,2 Md$ ; F5 rachète Zenity pour environ 700 M$. Chiffres divergents selon les trackers.
- **Meta Muse** (agent personnel) lancé dans l'UE ; Nvidia, OpenAI, Microsoft et Notion forment un groupe sur les standards de données pour agents (un seul digest).
- **ARC Prize 2026** : résultats rapportés de façon contradictoire (grand prix de 275 000 $, 91,25 % selon une source).
- **Salesforce MCP Server** : disponibilité générale attendue en décembre.
- **Sécurité (hors IA)** : faille Linux de détournement de ports TCP (459 pts HN), TeamViewer, faille noyau IPv6.
- **Signal HN** : « So all software is free as in money now? » (522 pts) et « They are vibecoding in the field » (478 pts).

## 📊 Résumé
- **Top 3 du jour** : (1) Annonce commune OpenAI/Anthropic sur les failles cryptographiques et la migration post-quantique ; (2) Cohere Transcribe 2 en open-weight Apache 2.0 ; (3) Qwen4-35B-A3B ouvert, avec Gemini 4 Live côté voix.
- **À tester en priorité** : Cohere Transcribe 2 (Hugging Face), Qwen4-35B-A3B en local, Gemini 4 Live via AI Studio, HappyWan sur fal, Cruise et OpenPencil.
