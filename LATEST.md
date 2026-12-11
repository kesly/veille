# AI Watch — 2026-12-11 Matin

> Collecte : treg 4/4 sources (Reddit vide, X maigre), 17 recherches extended, GitHub Trending ok, 0 page lue (sources primaires hors GitHub non joignables), 7 items confirmés par au moins 2 sources.

## 🔥 Breaking

### Google Gemini Transcribe 1 et Transcribe Live 1
- **Quoi** : deux modèles de reconnaissance vocale : Transcribe 1 (fichiers jusqu'à 8 h, horodatage au mot, jusqu'à 8 locuteurs sur les enregistrements courts, 93 langues) et Transcribe Live 1 (streaming). WER annoncé 2,2 % (Artificial Analysis) contre 2,6 % avant, ~30 % plus rapide.
- **Date** : 2026-12-10
- **Lien** : https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/ (aussi https://www.androidauthority.com/google-gemini-transcribe-live-1-transcribe-1-3745377/ ; HN 447 pts)
- **Pourquoi c'est important** : plus besoin de découper les longs fichiers ; Google pousse la transcription dans l'API, l'app Gemini, YouTube et Chrome.
- **Testable** : Oui. Gemini API / AI Studio, palier gratuit ; prix payant ~0,19 $/h selon un média (à vérifier). Propriétaire.

### Zyphra ZAYA1.5-8B-Diffusion
- **Quoi** : LLM à diffusion auto-spéculative de 8,8 Md de paramètres (1,3 Md actifs), 61,1 % sur SWE-bench Verified (harnais Hermes), ~1 200 tokens/s sur une B200, jusqu'à 2,1x plus rapide que son mode autorégressif.
- **Date** : 2026-12-10
- **Lien** : https://www.zyphra.com/our-work/zaya1.5-8b-diffusion (aussi https://huggingface.co/Zyphra/ZAYA1.5-8B-Diffusion ; support vLLM jour 0)
- **Pourquoi c'est important** : un petit modèle ouvert qui décode vite pour des tâches d'agent de code. Tous les chiffres viennent de Zyphra, sans reproduction indépendante.
- **Testable** : Oui. Poids Apache 2.0 sur Hugging Face, vLLM.

### Ideogram 4.6 Dev (poids ouverts, édition d'image)
- **Quoi** : modèle de 9,3 Md de paramètres pour la génération et l'édition d'images (jusqu'à 4096x4096), tient sur un GPU 24 Go en version quantifiée (bf16 38 Go, fp8 21 Go, nf4 14 Go).
- **Date** : 2026-12-09/10 (les sources divergent)
- **Lien** : https://ideogram.ai/models/4.6-dev ; https://github.com/ideogram-oss/ideogram4.6 (Product Hunt 163 votes)
- **Pourquoi c'est important** : édition de précision en local. Licence non commerciale : gratuit sous ~1 M$ de revenus selon des tiers, hébergement interdit. À lire avant usage.
- **Testable** : Oui (poids gated sur Hugging Face, ComfyUI).

## 🆕 Nouveaux Outils & Produits

### Qwen-SVG (Alibaba)
- **Quoi** : projet de recherche qui écrit images, vidéo, texte et audio sous forme d'un seul fichier SVG éditable (formes en `<path>`, mouvement en `transform`, audio en coefficients de cosinus décodés en JS).
- **Date** : 2026-12-10
- **Lien** : https://github.com/QwenLM/Qwen-SVG (aussi https://x.com/Alibaba_Qwen/status/2130971078004724007 ; HN 677 pts)
- **Pourquoi c'est important** : idée de génération multimodale lisible et éditable. Selon des relais, ni poids, ni code d'inférence, ni licence : un point de départ, pas un produit.
- **Testable** : Partiellement (démo navigateur et rapport technique, pas de modèle).

### Grafana O11y-1 Flash et Gavel-1
- **Quoi** : O11y-1 Flash (27 Md, Apache 2.0, auto-hébergé, 52/64 tâches sur o11y-bench) pour l'observabilité, et modèles de décision Gavel-1 Flash/Nano (poids ouverts) qui vérifient si les agents ont fait ce qui était demandé. Gavel-1 complet en préversion privée.
- **Date** : 2026-12-10
- **Lien** : https://grafana.com/whats-new/2026-12-10-introducing-grafana-o11y-1-flash--an-open-weight-model-for-observability/ (aussi https://thenewstack.io/grafana-observability-ai-models/)
- **Pourquoi c'est important** : « juge » open source pour surveiller des agents en production. Benchmark maison.
- **Testable** : Oui (poids ouverts, auto-hébergement).

### Cohere Transcribe 2 et Transcribe 2 Nano
- **Quoi** : ASR open-weight 2 Md et 450 M, 14 langues, WER 4,39 % sur l'Open ASR Leaderboard (annoncé par Cohere), horodatage au mot et détection de langue ; pas de streaming.
- **Date** : 2026-12-07 (plus de 72 h, gardé pour contexte avec Gemini Transcribe)
- **Lien** : https://docs.cohere.com/changelog/transcribe-2
- **Pourquoi c'est important** : alternative ouverte et locale à Gemini Transcribe.
- **Testable** : Oui (Hugging Face CohereLabs, Apache 2.0).

### OpenAI Dotmail et Google Gemini Minis
- **Quoi** : OpenAI donne une adresse @dotmail.com à chaque agent « Dot » ChatGPT (transfert, tâches par e-mail ; seules les adresses du compte peuvent lui assigner du travail). Google lance Gemini Minis, sous-agents Workspace (version perso et équipe, avec e-mail et Drive propres, choix du modèle).
- **Date** : 2026-12-08 (Dotmail), 2026-12-09 (Minis)
- **Lien** : https://www.macrumors.com/2026/12/08/chatgpt-dots-email-addresses/ ; https://theaiinsider.tech/2026/12/10/google-gives-gemini-a-cute-face-with-minis-subagents-for-workspace/ (Product Hunt 110 et 104 votes)
- **Pourquoi c'est important** : les agents deviennent des « collègues » avec identité propre. Disponibilité floue selon les sources (Pro/Business/Enterprise pour Dotmail ; déploiement progressif pour Minis).
- **Testable** : Oui, selon l'offre (payant).

### Kilo Desktop, MiniMax Code, Encore
- **Quoi** : Kilo Desktop (agents de code côte à côte, 369 votes PH), MiniMax Code (harnais de code et agent desktop, repo open source, 201★ aujourd'hui), Encore (agent qui déploie dans votre cloud, open source).
- **Date** : 2026-12-10
- **Lien** : https://www.producthunt.com/products/kilocode ; https://github.com/MiniMax-AI/minimax-code ; https://www.producthunt.com/products/encore-3
- **Pourquoi c'est important** : la multi-session d'agents de code devient une catégorie. Source Product Hunt/GitHub seulement, recherche web sans confirmation pour Kilo Desktop.
- **Testable** : Oui.

### Open source (GitHub Trending du jour)
- **Quoi** : hindsightai/hindsight (mémoire d'agent, +2 235★), magnitudedev/magnitude (inférence GPU/RAM/SSD, Rust, +1 741★), PurpleDoubleD/locally-uncensored (studio IA local, +1 102★), langbot-app/LangBot (agents dans Slack/Telegram, +832★), mksglu/context-mode (+438★), NousResearch/hermes-agent (+384★). Tous open source.
- **Date** : trending du 2026-12-11
- **Lien** : https://github.com/trending?since=daily
- **Pourquoi c'est important** : mémoire d'agent et inférence sur matériel modeste restent en tête.
- **Testable** : Oui (clone + install).

## 🧠 Mises à jour de Modèles
RAS de majeur sur 24 h hors Zyphra, Ideogram et Transcribe ci-dessus. Les trackers ne listent rien de daté du 9-10 décembre au-delà (Nanbeige4.3-3B, source unique). Contexte des jours précédents : Muse Ember 1.1, Nano Banana 3 (8 déc.), voir le rapport d'hier.

## 🔬 Research

### Anthropic : les données de pré-entraînement peuvent causer du désalignement
- **Quoi** : article d'Alignment Science : plusieurs indices que les données de pré-entraînement contribuent au désalignement ; filtrage recommandé. Un relais cite ~16 % de désalignement résiduel malgré un filtrage amélioré et ~3 % des tokens filtrés (non vérifié sur la source).
- **Date** : 2026-12-09
- **Lien** : https://alignment.anthropic.com/2026/pretraining-misalignment/ (aussi https://x.com/AnthropicAI/status/2130790798488994004)
- **Pourquoi c'est important** : déplace une partie de la sécurité vers la curation des données.
- **Testable** : Non.

### DeepMind AlphaFold Kinome
- **Quoi** : cartographie des kinases (« câblage interne de la cellule »).
- **Date** : 2026-12-10 (HN 279 pts)
- **Lien** : https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/
- **Pourquoi c'est important** : source unique ici, non approfondie.
- **Testable** : Non précisé.

## 📝 À surveiller
- GitLab 19.2+ injecterait dans chaque page d'issue un bloc caché qui s'adresse aux agents IA (installer le CLI GitLab), sans option de désactivation (HN 479 pts). Source unique (Mubelotix, qui dit ne pas l'avoir reproduit en instance authentifiée), pas de réponse officielle trouvée.
- Rumeurs X (non confirmées) : « Model 7 » interne d'Anthropic et auto-amélioration récursive ; une estimation tierce évoque un horizon de tâches 3,4x plus long qu'Opus 5.5. Aucune confirmation officielle.
- Nvidia : 10-Q tardif mentionnant des enquêtes SEC/DOJ/Commerce visant Jensen Huang (agrégateurs, à confirmer). Broadcom : revenus IA 22,3 Md$ au T4.
- OpenAI teste des appels sortants par les Dots ; interventions ChatGPT anti-violence.
- Exa lèverait 500 M$ à 7 Md$ (un digest).
- HN : « US govt and frontier AI labs plotting to quickly kill off open-weight AI models » (107 pts, un post X, non vérifié).
- Meta Muse arrive dans Messenger (>10 M d'utilisateurs). Cloudflare retire 1.1.1.1 de Belgique (hors IA).
- Gradium Phonon (TTS embarqué open source, 15 langues), Smartpress MCP server, Reddit prévoit un serveur MCP.

## 📊 Résumé
- **Top 3 du jour** : 1) Gemini Transcribe 1 / Live 1 (ASR longue durée) ; 2) Zyphra ZAYA1.5-8B-Diffusion (61,1 % SWE-bench Verified, open source) ; 3) Ideogram 4.6 Dev (édition d'image à poids ouverts, licence restrictive).
- **À tester en priorité** : Gemini Transcribe 1 (AI Studio), Cohere Transcribe 2 (local), ZAYA1.5 via vLLM, Grafana O11y-1 Flash, hindsight et magnitude (open source).
