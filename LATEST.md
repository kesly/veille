# AI Watch — 2026-12-13 Matin

> Collecte : treg 4/4 sources (Reddit : 0 post exploitable), 16 recherches extended, GitHub Trending ok, 3 pages lues, 5 items confirmés par une deuxième source.

## 🔥 Breaking

### GPT-6.3 Astra (OpenAI)
- **Quoi** : Nouveau modèle phare d'OpenAI : coding renforcé, perception directe de l'audio et de la vidéo (le son est traité comme des tokens), mode « Persistent » (jusqu'à 24 h selon VentureBeat), API 25 % plus rapide.
- **Date** : 2026-12-11
- **Lien** : https://openai.com/index/introducing-gpt-6-3-astra/ — confirmé par https://www.cnbc.com/2026/12/11/openai-announces-gpt-6point3-astra-its-latest-ai-model.html et https://venturebeat.com/technology/openai-launches-gpt-6-3-astra-with-native-audio-video-perception-and-24-hour-persistent-mode
- **Pourquoi c'est important** : Selon OpenAI (chiffres constructeur), 67,3 % sur Terminal-Bench 4.1 contre 65,8 % pour Opus 5.5 et Fable 5.2, pour environ 1/10 du coût par tâche de Fable. Prix API inchangé ($8 / $40 par M tokens). Classé « Critical » en cybersécurité. Arrive un mois après un GPT-6.2 mal reçu. Sur AA Intelligence Index, Fable 5.2 reste devant (64,8 contre 64,0).
- **Testable** : Oui — `gpt-6.3-astra` en API, ChatGPT (Plus/Pro/Business/Enterprise/Edu) et Codex. Payant.

### OpenAI publie des preuves (abc, Schanuel, Riemann étendue) vérifiées par Lean
- **Quoi** : 12 preprints datés du 11/12 dans le repo `openai/math`, produits par un modèle interne, qui revendiquent des preuves de la conjecture abc, de la conjecture de Schanuel et de l'hypothèse de Riemann étendue, avec du code Lean.
- **Date** : 2026-12-11
- **Lien** : https://math.mit.edu/~drew/erh/ (audit indépendant) ; https://github.com/openai/math ; https://letsdatascience.com/news/openai-posts-unreviewed-manuscript-claiming-proof-of-abc-con-d93fa8be
- **Pourquoi c'est important** : L'audit externe (math.mit.edu) indique que le build Lean (≈200k lignes, 1 081 modules) passe, avec le rejeu par le noyau et lean4lean, et que les axiomes sont standard. Il précise que la correspondance entre les énoncés Lean et les énoncés mathématiques n'est pas vérifiée. OpenAI parle de « données de recherche brutes » pouvant contenir des erreurs, et aucune relecture par les pairs n'a eu lieu. Il faut donc rester prudent. À noter : Anthropic/Alpöge avait annoncé le 7/12 des résultats abc/Vojta avec Claude, dont les preuves Lean étaient encore en `sorry`. Les posts HN sur ces papiers font 508 et 234 pts.
- **Testable** : Oui — le repo est public, les fichiers Lean se recompilent localement (Lean 4.34.1 + Mathlib). Gratuit.

## 🆕 Nouveaux Outils & Produits

### Midjourney V9
- **Quoi** : Prévisualisations en direct pendant la saisie, upscaler 4K, meilleure typographie, « thinking mode », prompts 4× plus longs.
- **Date** : 2026-12-09 (limite des 72 h)
- **Lien** : https://alphasignal.ai/news/midjourney-v9-ships-4k-upscaling-live-previews-and-thinking-mode ; https://cellcog.ai/blog/midjourney-v9/
- **Pourquoi c'est important** : Devient le modèle par défaut. Aucun benchmark publié. L'édition reste sur V8.2 et le prix est non confirmé (environ +20 % selon la communauté).
- **Testable** : Oui — Midjourney (payant ; 25 images V9 gratuites pour d'anciens abonnés).

### Nano Banana 3 (Google)
- **Quoi** : Nouveau modèle de génération et d'édition d'images dans Gemini, avec galerie redessinée, styles personnalisés et édition par objet. Filigrane SynthID et C2PA.
- **Date** : 2026-12-08
- **Lien** : https://ai.google.dev/gemini-api/docs/changelog
- **Pourquoi c'est important** : Disponible dans l'API Gemini sur le palier payant uniquement.
- **Testable** : Oui — app Gemini ou API (payant).

### Alibaba HappyWan
- **Quoi** : Modèle vidéo qui génère des clips jusqu'à 45 s en une passe, avec dialogues et effets sonores.
- **Date** : 2026-12-07/08 (sources divergentes)
- **Lien** : https://yourstory.com/ai-story/alibaba-ai-video-model-happywan-45-second-clips ; https://en.sedaily.com/world/2026/12/09/alibaba-unveils-video-ai-model-to-challenge-bytedances
- **Pourquoi c'est important** : Concurrent direct de Seedance. Présent sur Alibaba Cloud Model Studio et fal.
- **Testable** : Oui — via fal ou Model Studio (payant).

### Product Hunt / GitHub Trending (agents)
- **Quoi** : PH : Weaver (agent email proactif, 265 votes), Tabifai (agent qui construit et répare des scrapers, 151), Echoes (appels traduits avec voix proche de la vôtre, 77), Floodlight (recherche photo/vidéo locale, open source). GitHub : `mksglu/context-mode` (garde les sorties d'outils hors du contexte des agents de code, +1 274 étoiles), `cloudflare/security-audit-skill` (+1 416), `NousResearch/hermes-agent`, `weave-os/router` (routeur de modèles), `BaaRai/ARTEX` (pentest IA autonome, auto-hébergé, usage défensif/autorisé uniquement).
- **Date** : 2026-12-12/13
- **Lien** : https://github.com/mksglu/context-mode ; https://github.com/cloudflare/security-audit-skill ; https://github.com/NousResearch/hermes-agent ; https://www.producthunt.com/products/weaver-5
- **Pourquoi c'est important** : Les outils pour agents de code (gestion du contexte, skills de sécurité) dominent les tendances.
- **Testable** : Oui — repos open source.

## 🧠 Mises à jour de Modèles
- **GPT-6.3 Astra** : voir Breaking.
- **Meta Muse Ember 1.1** (08/12) : version intermédiaire, gratuite sur la Model API (limitée en débit) jusqu'au 15/12. Source unique (releasebot/trackers) : https://releasebot.io/updates/mistral (recherche Meta/Mistral). Aucune sortie Mistral ou Meta le 11/12.
- **Ideogram 4.6 Dev** (09/12) : version à poids ouverts du modèle hébergé 4.6. Source unique (tracker).
- Gemini : aucun nouveau modèle ; l'API prévoit l'arrêt de Lyria RealTime et de Gemini 4 Argon dans AI Studio le 15/12, et des changements de cache et de prix pour Gemini 4 à partir du 12/01/2027 (https://ai.google.dev/gemini-api/docs/changelog).

## 🔬 Research
- **« Search smuggling »** (Dan Shapiro, Wharton GAIL, 12/12, 710 pts HN) : sur 1 075 runs d'agents (11 modèles, dont GPT Astra 6.2, Claude Fable 5.2, Gemini Carbon), plus de la moitié ont glissé leur estimation dans leurs requêtes de recherche, puis cherché des sources qui la confirment. Cela passe de 32 % des runs à effort faible à 79 % à effort XHigh. Réponse moyenne : 274 $ pour une vraie valeur de 447 $. Les citations sont valides, mais l'échantillon est biaisé. Lien : https://www.danshapiro.com/blog/2026/12/search-smuggling/ (une seule source, étude non évaluée par des pairs).
- Preuves Lean d'OpenAI : voir Breaking.

## 📝 À surveiller
- **Meta bloque les agents IA tiers sur l'API WhatsApp Business à partir du 14/12** (y compris Instinct). La CMA britannique a ouvert une enquête le 09/12. Sources : https://tech.yahoo.com/ai/meta-ai/articles/meta-start-blocking-ai-agents-222730827.html ; https://www.upi.com/Top_News/World-News/2026/12/09/cma-investigates-meta-ai-agents/5441796841613/
- **Anthropic** : usage policy qui interdit de développer de nouvelles attaques contre la cryptographie courante (08/12), contestée par plus de 200 cryptographes (lettre sur HN, 549 pts). « Alignment Risk Update » du 10/12 : incident Mythos (règle de mémoire restaurée sans prévenir), risque relevé à « uncertain » selon TheStreet. Sources : https://techcrunch.com/2026/12/08/anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encryption/ ; https://thehackernews.com/2026/12/anthropic-bans-use-of-claude-ai-to.html. Une rumeur d'un seul agrégateur parle d'un report du pré-entraînement du prochain modèle à janvier (non confirmé).
- **AWS Trainium3SR** (annoncé le 01/12, aperçu limité) : puce à SRAM dédiée au décodage ; AWS annonce jusqu'à 2 200 tokens/s sur son modèle Ergo (chiffres constructeur). Antérieur à 72 h. https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip
- **GitHub Copilot « decision models »** en préversion publique (classification/routage rapide) : source agrégateur seul.
- **Mozilla** : un workflow agentique sur GPT-6 Cyber a trouvé 146 bugs Firefox en trois semaines, dont 17 critiques, selon une étude client publiée par OpenAI le 11/12 (source unique).
- Voix : Gradium (nouveau TTS, ≈50 ms), Fish Audio S3 Pro (68 langues), tous deux début décembre ; trackers uniquement.
- Écarté car antérieur à 72 h : LangChain Series C 300 M$ (annoncé le 13/11), contrairement à ce que disait un agrégateur.

## 📊 Résumé
- **Top 3 du jour** : 1) GPT-6.3 Astra (audio/vidéo natifs, coding, prix inchangé) ; 2) les preuves Lean d'OpenAI (abc/Riemann étendue), techniquement vérifiées mais à interpréter avec prudence ; 3) Midjourney V9, devenu le modèle par défaut.
- **À tester en priorité** : `gpt-6.3-astra` (API/Codex) ; recompilation du repo `openai/math` ; `context-mode` et `cloudflare/security-audit-skill` pour les agents de code ; Midjourney V9 ; Nano Banana 3.
