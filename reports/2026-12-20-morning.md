# AI Watch — 2026-12-20 Matin

> Collecte : treg 4/4 sources (X vide, Reddit maigre), 13 recherches extended, GitHub Trending ok, 2 pages lues (OpenAI, HN), 6 items confirmés par une deuxième source. Samedi/dimanche : peu de nouveautés, la plupart des annonces datent du 17-18/12.

## 🔥 Breaking

### Anthropic bloque la recherche en pré-entraînement sur le prochain Opus
- **Quoi** : Le prochain Opus refusera les requêtes liées au pré-entraînement de LLM (données, tokenizers, architectures, optimiseurs, scaling) ; les requêtes bloquées retombent sur un modèle Claude antérieur. Le prochain gros run de pré-entraînement est repoussé (nov. 2026 → janv. 2027 selon un média). Test d'un délai de 14 jours avant d'utiliser un nouveau modèle pour construire son successeur.
- **Date** : 2026-12-18
- **Lien** : https://stockanalysis.com/news/anthropic-blocks-pretraining-research-next-opus/
- **Pourquoi c'est important** : Première restriction publique de capacités d'auto-amélioration par un grand labo. Les sources divergent sur le lien entre blocage et délai ; Anthropic n'a pas donné de date de sortie. Cela coïncide avec la polémique HN (983 pts) sur les refus « bio-adjacents » d'Opus 5.5 (faux positifs des safeguards) et le débat « Anthropic menace la liberté scientifique » (2157 pts).
- **Testable** : Non.

### GPT-Live-1.2 (OpenAI) — voix full-duplex avec vidéo
- **Quoi** : Modèle vocal qui écoute, parle et voit en même temps (vidéo live, partage d'écran sur iOS/Android). Défaut Plus/Pro/Business/Enterprise ; version « Quip » pour Free/Go ; 15 nouvelles voix (41 au total, 11 langues) ; disponible dans l'API ; alimente la voix de Codex.
- **Date** : 2026-12-18
- **Lien** : https://openai.com/index/introducing-gpt-live-1-2/
- **Pourquoi c'est important** : Voice AI multimodale temps réel exposée aux développeurs. Les benchmarks sont ceux d'OpenAI (sources divergentes sur leur portée).
- **Testable** : Oui. ChatGPT mobile ou API. Payant (accès Quip gratuit).

### Muse Glimmer 1.5 (Meta) — open weights 30B
- **Quoi** : Modèle dense 30B sous Apache 2.0, pensé pour agents/code en local (GPU 24 Go ou Mac 32 Go), avec variantes INT4/NVFP4 et moteur `muse-inference`.
- **Date** : 2026-12-18
- **Lien** : https://x.com/AIatMeta/status/2134035004175028414
- **Pourquoi c'est important** : Artificial Analysis le classe premier des modèles open weights < 40B (indice 31). Scores majoritairement déclarés par Meta.
- **Testable** : Oui. Poids sur Hugging Face (meta-models/Muse-Glimmer-1.5-30B-NVFP4). Open source, gratuit.

## 🆕 Nouveaux Outils & Produits

### Perplexity for Engineering
- **Quoi** : Agent de code (app Mac + CLI macOS/Linux) qui change de modèle en cours de tâche ; défaut Gemini 4 Carbon (écriture) + Claude Opus 5.5 (revue). Import des chats, skills et serveurs MCP de Claude Code/Codex.
- **Date** : 2026-12-17
- **Lien** : https://www.perplexity.ai/hub/blog/introducing-perplexity-for-engineering
- **Pourquoi c'est important** : Concurrent direct de Claude Code/Codex, revendique 60,2 vs 58,5 sur l'Artificial Analysis Coding Agent Index (chiffres de l'éditeur).
- **Testable** : Oui. Payant (Pro 20 $/mois, Max 200 $/mois). 95 votes sur Product Hunt.

### Meta Muse Video 2 / Muse Image 2
- **Quoi** : Génération vidéo avec audio jusqu'à 30 s (~2,40 $ le clip) et image/édition, via la Meta Model API.
- **Date** : 2026-12-16
- **Lien** : https://techcrunch.com/2026/12/16/metas-muse-can-now-make-images-and-videos-so-brace-for-holiday-ai-slop/
- **Pourquoi c'est important** : Annoncé n°1 du leaderboard text-to-video de Design Arena (selon VentureBeat).
- **Testable** : Oui, via API (payant).

### Xmax X2.2 — édition vidéo temps réel
- **Quoi** : Modèle qui modifie le flux caméra en direct (~200 ms, jusqu'à 1080p, ~6 $/h).
- **Date** : 2026-12-18
- **Lien** : https://www.prnewswire.com/news-releases/xmax-ai-launches-x2-2-real-time-ai-video-model-that-edits-reality-instead-of-generating-it-302971795.html
- **Pourquoi c'est important** : Communiqué de presse uniquement, à prendre avec prudence.
- **Testable** : Non vérifié.

### Product Hunt du jour (IA)
- **Quoi** : Muse Realtime Voice (Meta, 127 votes, 200+ voix), ElevenLabs Voice Changer v2 (108), Agentrail (open source, analytics/evals/gateway d'agents, 142), Botato (159), HeyGen Identity Vault (94), NeedleVox (voix hors ligne Mac, 4 Mo, 73).
- **Date** : 2026-12-19/20
- **Lien** : https://www.producthunt.com/products/meta-ai
- **Pourquoi c'est important** : Voice AI très présente ; seul Muse Realtime Voice n'a pas de seconde source ici.
- **Testable** : Oui pour la plupart (voir pages PH).

### GitHub Trending
- **Quoi** : `Leonxlnx/cinetic` (films de lancement par agent de code, +1319★), `mattpocock/skills` (+1170★), `fastrepl/anarlog` (notes de réunion IA locales, Rust, +595★), `google-gemini/gemini-skills` (+464★), `google/GNM` (modèles de tête paramétriques), `antirez/ds4` (inférence locale DeepSeek 4 Flash/Pro), `0x4m4/hexstrike-ai` (MCP outils de pentest).
- **Date** : 2026-12-20
- **Lien** : https://github.com/trending?since=daily
- **Pourquoi c'est important** : Les « skills » d'agents dominent le classement.
- **Testable** : Oui, open source.

## 🧠 Mises à jour de Modèles

### DeepSeek-V4.1-Flash-1214
- **Quoi** : Mise à jour de V4.1 Flash, contrôle autonome d'ordinateur et agents de code améliorés, contexte 1M, poids MIT selon VentureBeat. Prix API inchangés (chiffres contradictoires selon les sources).
- **Date** : 2026-12-14
- **Lien** : https://venturebeat.com/technology/deepseek-v4-1-flash-1214-arrives-as-open-weights-under-mit-license-with-autonomous-desktop-control
- **Pourquoi c'est important** : Référence open weights agentique bon marché ; `antirez/ds4` permet de la faire tourner en local.
- **Testable** : Oui (API DeepSeek, OpenRouter, poids ouverts).

### Mistral 5 Nano et Flash (previews)
- **Quoi** : Deux modèles open weights développés avec NVIDIA, sur Hugging Face, OpenRouter et la plateforme Mistral. TechCrunch dit Flash au niveau du dernier DeepSeek. Noms variables selon les médias.
- **Date** : 2026-12-17
- **Lien** : https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/
- **Pourquoi c'est important** : Réponse européenne à l'open weights chinois.
- **Testable** : Oui, licence open weights « flexible ».

### Gemini Helium (Google)
- **Quoi** : Modèle milieu de gamme rapide pour code et sous-agents, jusqu'à -30 % de coût sur certaines tâches de code (selon Google).
- **Date** : 2026-12-18
- **Lien** : https://siliconangle.com/2026/12/18/foundation-friday-google-openai-and-meta-release-new-ai-models
- **Pourquoi c'est important** : Pression sur les prix. Déjà couvert hier.
- **Testable** : Oui (Gemini API, payant).

## 🔬 Research
- RAS majeur confirmé. Étude OpenAI (94 chercheurs) : ils répondent correctement à 51 % des questions sur les décisions clés de leurs agents Codex (hasard : 33 %). Source secondaire seulement. r/MachineLearning : tête CRF de 100k paramètres sur LLM de diffusion, ~1,9× de débit (preprint, 70 pts).

## 📝 À surveiller
- Licence « MIT + NO CLAUDE » (MITNC-1.0) : 1758 pts sur HN, https://github.com/the-shop/mitnc. Signal de tension open source / usage par LLM.
- Meta Muse Realtime Voice (PH) : aucune seconde source.
- FAA envisage de confier des tâches de contrôle aérien à l'IA ; démission d'un chercheur sécurité DeepMind (agrégateurs uniquement, non vérifié).
- Anthropic : subvention jusqu'à 100 M$ pour des découvertes en biologie (Claude Conjectures, 17/12) ; capitalisation > 2 000 Md$ (sources de seconde main, à vérifier).
- r/LocalLLaMA « We built it » (4803 pts) et r/OpenAI « Astra 6.3 » (222 pts) : contenu non identifié, à vérifier.

## 📊 Résumé
- **Top 3 du jour** : 1) Anthropic bloque la recherche pré-entraînement sur le prochain Opus ; 2) GPT-Live-1.2 voix + vidéo ; 3) Muse Glimmer 1.5 open weights (avec DeepSeek-V4.1-Flash-1214 et Mistral 5 en toile de fond open weights).
- **À tester en priorité** : Muse Glimmer 1.5 en local, Perplexity for Engineering, GPT-Live-1.2 (API), DeepSeek-V4.1-Flash-1214 via OpenRouter.
