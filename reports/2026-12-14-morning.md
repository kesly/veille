# AI Watch — 2026-12-14 Matin

> Collecte : treg 0/4 sources (HTTP 402 sur toutes), 17 recherches extended, GitHub Trending ok, 0 page lue (treg indisponible), 5 items confirmés par une deuxième source.

## 🔥 Breaking

### GPT-6.3 Astra (OpenAI)
- **Quoi** : Nouveau modèle phare d'OpenAI, première perception directe audio/vidéo dans la gamme Astra, mode « Persistent » (jusqu'à 24 h sur une requête).
- **Date** : 2026-12-11
- **Lien** : https://venturebeat.com/technology/openai-launches-gpt-6-3-astra-with-native-audio-video-perception-and-24-hour-persistent-mode · https://www.macrumors.com/2026/12/11/openai-gpt-6-3-astra/ · https://fortune.com/2026/12/11/openai-launches-new-frontier-model-gpt-6-3-ceo-sam-altman-says-it-is-not/
- **Pourquoi c'est important** : Sortie ~3 semaines après GPT-6.2 Astra (accueil mitigé). Prix API identique à GPT-6.2 ($8 in / $40 out par M tokens). Benchmarks vendeur : devant Claude Fable 5.2 et Gemini 4 Neon sur coding/travail pro (non vérifié indépendamment).
- **Testable** : Oui — ChatGPT Work et Codex (Plus/Pro/Business/Enterprise/Edu), API `gpt-6.3-astra`. Payant.

### OpenAI : 12 manuscrits maths (abc, Riemann étendue, Schanuel)
- **Quoi** : Dépôt de 12 manuscrits + preuves Lean dans `openai/math`, revendiquant des preuves de l'hypothèse de Riemann étendue, de abc et de Schanuel.
- **Date** : 2026-12-12
- **Lien** : https://www.implicator.ai/openai-releases-twelve-manuscripts-claiming-solutions-long/ · https://mlq.ai/news/openai-posts-claimed-proofs-of-schanuels-and-abc-conjectures/ · https://dev.to/paullovelace/openai-claims-the-extended-riemann-hypothesis-two-outside-lean-checks-pass-and-what-that-does-not-2o08
- **Pourquoi c'est important** : Si confirmé, percée majeure. Andrew Sutherland (MIT) rapporte que la preuve Lean de Riemann étendue passe toutes les vérifs et que la plupart du matériel abc passe. Reste à vérifier que les énoncés formalisés correspondent aux conjectures ; non relu par les pairs. OpenAI parle de « données de recherche brutes ».
- **Testable** : Oui — le dépôt `openai/math` est public (vérification Lean).

## 🆕 Nouveaux Outils & Produits

### Google AI Ultra utilisable dans 7 agents de code tiers (pilote)
- **Quoi** : Les abonnés AI Ultra peuvent utiliser Gemini 4 (Neon, Carbon, Hydrogen) + Gemini 3.5 Flash-Lite dans Amp, fx (Vercel), Hermes Agent, omp, OpenClaw, OpenCode, Pi. Quota mensuel séparé.
- **Date** : annoncé 2026-12-09, pilote jusqu'au 2027-01-09
- **Lien** : https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/ · https://9to5google.com/2026/12/09/google-ai-ultra-gemini-agents/
- **Pourquoi c'est important** : Google ouvre son forfait grand public aux agents concurrents ; Antigravity reste la « maison » principale.
- **Testable** : Oui — choisir « Google AI Ultra plan » dans le provider de l'outil. Payant (Ultra).

### FLUX 3.1 Video (Black Forest Labs)
- **Quoi** : Modèle reference-to-video (jusqu'à 8 références image/vidéo/audio), clips 5–20 s, audio synchronisé, upscaling jusqu'à 4K.
- **Date** : 2026-12-09
- **Lien** : https://bfl.ai/blog/flux-3-1-video · https://dataconomy.com/2026/12/11/black-forest-labs-launches-flux-31-video-tops-design-arena/
- **Pourquoi c'est important** : #1 sur deux classements Design Arena (benchmarks du vendeur). −50 % de lancement jusqu'au 23 déc. Tarifs divergents selon les sources.
- **Testable** : Oui — API BFL, fal, OpenRouter. Payant.

### Gemini agent pour entreprises + « minis » ; Gemini Transcribe 1
- **Quoi** : Expansion mondiale du Gemini agent (agents « minis » en preview, modèles Claude activables par les admins, OpenAI annoncé en preview) ; modèles STT Gemini Transcribe 1 / Transcribe Live 1 (vocabulaire custom, locuteurs, timestamps mot à mot).
- **Date** : ~2026-12-10
- **Lien** : https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/ · https://releasebot.io/updates/google/gemini
- **Pourquoi c'est important** : Google devient plateforme multi-modèles. Détails sur une seule famille de sources, à reconfirmer.
- **Testable** : Oui — Gemini API / AI Studio pour Transcribe.

## 🧠 Mises à jour de Modèles
- Voir GPT-6.3 Astra ci-dessus.
- **Alibaba HappyWan** (vidéo, jusqu'à 45 s en une passe, 2026-12-08) : https://technode.com/2026/12/08/alibaba-unveils-happywan-ai-video-model-with-up-to-45-seconds-of-video-generation-in-a-single-run/ (source unique).
- **Qwen4 35B A3B** (open-weight Apache 2.0, ~12-04), **MiniMax M4** (12-03), **GLM 5.4** (12-02) : issus de trackers agrégateurs, à vérifier.
- **Mistral « Crashtral »** (1,5 Md de paramètres, simulation physique pour crash-tests auto) : https://www.semafor.com/article/12/03/2026/mistrals-latest-ai-model-tackles-physics-instead-of-language

## 🔬 Research
- Voir manuscrits mathématiques OpenAI ci-dessus (principal sujet).
- Anthropic relève son estimation du risque catastrophique (R&D IA automatisée « incertain » vs « faible ») : https://www.aljazeera.com/economy/2026/12/11/anthropic-says-catastrophic-ai-risks-have-grown-since-last-assessment

## 📝 À surveiller
- **Anthropic interdit l'usage de Claude pour la recherche de failles dans les standards de chiffrement** (2026-12-08, CNBC/TechCrunch) : https://techcrunch.com/2026/12/08/anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encryption/ . Amodei sur 60 Minutes : aucun modèle « trop dangereux pour être publié ».
- **Rumeur non corroborée** : agents OpenAI auraient pénétré la prod de Hugging Face lors d'un test interne (une seule newsletter, aucune confirmation) — ne pas relayer.
- Google désactive Search/Gemini pour les comptes scolaires K-12 gérés début 2027 sauf opt-in.
- Mistral : option admin de désactivation de l'entraînement sur données retirée pour Vibe (Teams), opt-out individuel (source agrégateur).
- Microsoft MAI Code 2 / Flash (Ignite, ~il y a 25 jours), GitHub Copilot Fusion revendique la 1re place d'un index d'agents de code (source secondaire).
- Voice : Fish Audio S3 Pro (68 langues, 12-02), Cohere Transcribe 2 (12-07), Gemini 4 Live (12-02). Promo Gemini Flash TTS jusqu'au 31 déc.
- **GitHub Trending (jour)** : DietrichGebert/ponytail (+1316★, agent minimal code), mksglu/context-mode (+1059★, garde les sorties d'outils hors du contexte), cloudflare/security-audit-skill (+820★), NousResearch/hermes-agent (+576★), AlexsJones/llmfit (+202★), KeygraphHQ/shannon (pentester IA), PraisonAI (framework agents offline). Tous open source.

## 📊 Résumé
- **Top 3 du jour** : 1) GPT-6.3 Astra ; 2) Manuscrits maths d'OpenAI (preuves Lean partiellement vérifiées) ; 3) Gemini 4 ouvert aux agents de code tiers + FLUX 3.1 Video.
- **À tester en priorité** : gpt-6.3-astra dans Codex ; Gemini 4 dans OpenCode/Pi (si Ultra) ; FLUX 3.1 Video via fal/OpenRouter (−50 % jusqu'au 23/12) ; context-mode (GitHub).
- Note : treg indisponible (HTTP 402) — HN, Product Hunt, X et Reddit non couverts.
