# AI Watch — 2026-12-17 Matin

> Collecte : treg 4/4 sources (X et Reddit sont revenus vides malgré « ok »), 13 recherches extended, GitHub Trending ok, 4 pages lues, 5 items confirmés par une deuxième source.

## 🔥 Breaking

### Gemini Live 1 + Gemini Live Duplex 1 (Google)
- **Quoi** : Live Duplex 1 est le premier modèle full-duplex de Google (voit, écoute et parle en même temps, interruptions naturelles). Live 1 remplace Gemini 4 Live comme moteur de production (70+ langues, 2000+ voix).
- **Date** : 2026-12-16
- **Lien** : https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/ (aussi https://9to5google.com/2026/12/16/gemini-live-duplex-1/)
- **Pourquoi c'est important** : Google annonce la 1re place de Duplex 1 sur l'Artificial Analysis Speech-to-Speech Index (chiffre rapporté par Google, non vérifié indépendamment). Concurrence directe des voice agents OpenAI/ElevenLabs.
- **Testable** : Oui — Google AI Studio (modèle `gemini-live-duplex-1`), Live 1 en déploiement dans l'app Gemini. Prix non communiqués.

### Gemini Titanium (Google DeepMind)
- **Quoi** : modèle frontier dédié à la cyberdéfense (découverte de vulnérabilités, patchs, red teaming).
- **Date** : 2026-12-16
- **Lien** : https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/ (aussi https://www.cnbc.com/2026/12/16/google-gemini-titanium-cybersecurity-ai-wiz.html)
- **Pourquoi c'est important** : modèle volontairement non public, réservé aux partenaires via le nouveau tier « Fairwind Beacon ». Illustre la tendance des modèles cyber à accès restreint.
- **Testable** : Non — partenaires vétés uniquement (Wiz Red Agent en préversion privée).

### OpenAI Skydive (agent vocal de contrôle du Mac)
- **Quoi** : contrôle du Mac par la voix dans l'app ChatGPT desktop (voit l'écran, clique, tape).
- **Date** : 2026-12-14 (les sources divergent sur le jour : 14 ou 15)
- **Lien** : https://releasebot.io/updates/openai
- **Pourquoi c'est important** : a immédiatement généré une vague de clones open source (voir ci-dessous). Dépasse un peu la fenêtre de 24 h mais reste dans les 72 h.
- **Testable** : Oui — payant : Pro hors EEE/UK/Suisse, et Business Premium.

## 🆕 Nouveaux Outils & Produits

### Alternatives open source à Skydive (Opensky, OpenDive, Freefall, open-skydive…)
- **Quoi** : une dizaine de projets homonymes ou proches ; Opensky (saadkamal) approche 460 pts sur HN, OpenDive 79 votes sur Product Hunt.
- **Date** : 2026-12-15 à 17
- **Lien** : https://github.com/saadkamal/opensky · https://saadkamal.github.io/opensky/
- **Pourquoi c'est important** : agents voix + écran multi-modèles (Gemini Live, OpenAI Realtime, Ollama). Projets expérimentaux, noms ambigus : vérifier le propriétaire du repo avant d'installer.
- **Testable** : Oui — open source (MIT/Apache selon le projet), clé API à fournir.

### Lyria 4 (Google) — musique
- **Quoi** : génération/édition de morceaux de 45 s à 5 min avec « song plan » horodaté, édition par stems/sections, SynthID.
- **Date** : 2026-12-15
- **Lien** : https://siliconangle.com/2026/12/15/google-launches-lyria-4-an-ai-music-model-that-plans-a-song-before-producing-any-audio/
- **Pourquoi c'est important** : édition ciblée d'une section sans régénérer le tout. Données d'entraînement non précisées. Prix (~0,10 $/morceau) rapporté par une seule source.
- **Testable** : Oui — Flow Music, Gemini API, AI Studio ; app Gemini en préversion Ultra. Payant.

### HyperFrames (HeyGen) — GitHub Trending
- **Quoi** : éditeur vidéo open source : on écrit du HTML, rendu en MP4, pensé pour Claude Code / Codex.
- **Date** : trending 2026-12-17 (+2118 étoiles/jour)
- **Lien** : https://github.com/heygen-com/hyperframes
- **Pourquoi c'est important** : vidéo programmable pilotée par agents de code.
- **Testable** : Oui — open source.

### Autres (Product Hunt, source unique, non confirmés)
- Kea (agents qui rejoignent vos appels, 285 votes), Paradev Cloud (coding agents en cloud, 183), Gleap 2 (tickets → code mergé, 160), Zots (couche agent-à-agent, 115), viewtower.ai (sync de skills d'agents, open source, 130). Liens : https://www.producthunt.com/products/kea-by-heard-labs · https://www.producthunt.com/products/superset-5 · https://www.producthunt.com/products/gleap

## 🧠 Mises à jour de Modèles

### Nemotron 3.5 Decision (NVIDIA)
- **Quoi** : modèle ouvert ~8B qui choisit parmi des options données (choix d'outil, vérif de sécurité, triage), pour agents.
- **Date** : 2026-12-15
- **Lien** : https://www.artificialintelligence-news.com/news/nvidia-launches-nemotron-3-5-decision-model-for-agents/
- **Pourquoi c'est important** : brique de routage légère tournant sur un seul GPU ; poids, checkpoints et recettes sous licence OpenMDW 1.1. Benchmarks non vérifiés.
- **Testable** : Oui — Hugging Face, OpenRouter, build.nvidia.com.

### Muse Ember 1.1 (Meta)
- **Quoi** : petit modèle multimodal efficace pour sous-agents (≈ moitié du coût par tâche vs 1.0, contexte 1M tokens).
- **Date** : 2026-12-08 (hors fenêtre 72 h, mais en tête de HN aujourd'hui)
- **Lien** : https://dev.meta.ai/models/muse-ember
- **Pourquoi c'est important** : option bon marché pour les harnesses d'agents.
- **Testable** : Oui — API Meta (payant).

### Autres modèles récents (> 24 h, pour mémoire)
- GPT-6.3 Astra (OpenAI, 2026-12-11, une seule source) ; DeepSeek-V4.1-Flash-1214 (open weights, 2026-12-14, une seule source).

## 🔬 Research
- Alpöge–Anon–Claude : théorèmes supplémentaires après les 41 déjà publiés : https://math.mit.edu/~drew/alpoge-anon-claude/further/index.html (HN, non revérifié).
- Anthropic Economic Index (décembre) : productivité plus forte dans les secteurs les plus exposés à l'IA, causalité non établie (via digests, non vérifié sur la source primaire).
- OpenAI revendique une preuve de la conjecture de Beal : une seule source, à traiter avec prudence.

## 📝 À surveiller
- « Fable Next » : des utilisateurs de Claude Code rapportent un routage vers un modèle Anthropic non annoncé. Rumeur non confirmée : https://www.testingcatalog.com/testers-say-anthropic-is-routing-fable-5-2-to-fable-next/
- Anthropic : « Sign in with Claude » (bêta), restrictions cryptographie (début déc.), 43 000 agents internes.
- Google : règlement FTC à 1 Md$ avec option de désactivation d'AI Mode pour les écoles (Reuters via HN).
- Nvidia suspend des expéditions de puces vers la Chine ; Cyera lève 1 Md$ (Série H, 20 Md$) ; Instinct 1 Md$ (Série C, 10 Md$).
- MCP : prochaine spec repoussée au 30 mars 2027 (source secondaire).
- Sécurité : agents IA exploitant des failles fraîchement patchées (Citrix NetScaler) ; HN : Allstate attaqué en continu par des outils IA.
- Microsoft MAI Code 2, pilote Gemini 4 dans 7 outils de code tiers jusqu'au 9 janvier 2027.

## 📊 Résumé
- **Top 3 du jour** : 1) Gemini Live Duplex 1 / Live 1 ; 2) Gemini Titanium (cyber, accès restreint) ; 3) Skydive d'OpenAI et l'explosion de clones open source.
- **À tester en priorité** : Gemini Live Duplex 1 dans AI Studio ; Nemotron 3.5 Decision (open, 1 GPU) ; Lyria 4 via Gemini API ; HyperFrames (open source).
