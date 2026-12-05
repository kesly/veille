# AI Watch — 2026-12-05 Matin

> Collecte : treg 4/4 sources (Reddit : liste vide), 15 recherches extended, GitHub Trending ok, 4 pages lues (3 exploitables), 4 items confirmés par une deuxième source.

## 🔥 Breaking

### OpenAI : réfutation revendiquée de la conjecture de Poincaré lisse en dimension 4
- **Quoi** : OpenAI a publié sur GitHub un manuscrit de 177 pages, signé « OpenAI » et produit par un modèle interne. Il construit des 4-sphères exotiques. Six manuscrits au total, avec des preuves Lean 4.
- **Date** : 2026-12-04 (une source dit le 5)
- **Lien** : https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf — couverture : https://fourweekmba.com/ai-openai-says-it-disproved-the-smooth-4d-poincare-conjecture/
- **Pourquoi c'est important** : si c'est confirmé, un modèle aurait résolu un problème ouvert majeur de topologie. Aucun mathématicien externe n'a encore vérifié, la formalisation Lean n'est pas relue. Le démenti de OpenAI sur « P=BQP » le même jour rappelle que les rumeurs circulent.
- **Testable** : Non (preprints et code Lean publics, lecture seule)

### Google : Gemini 4 Live et Gemini 4 Live Translate
- **Quoi** : nouveaux modèles audio natifs. Plus de 3x plus rapides que Gemini 3.8 Live, 70+ langues, plus de 2 000 voix. Preview via AI Studio et Live API. Lunettes prévues le 10 décembre.
- **Date** : 2026-12-02 (source primaire lue)
- **Lien** : https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/
- **Pourquoi c'est important** : référence Voice AI temps réel. Un tarif de 3,50 $ / 21 $ par M de tokens audio est rapporté, non confirmé.
- **Testable** : Oui (Gemini app, Google Translate, AI Studio, Live API ; payant à l'usage)

### DeepSeek : politique de risque qui peut garder les modèles frontière fermés
- **Quoi** : classification L1 à L3 sur 4 risques (cyber, CBRN, manipulation, perte de contrôle). Un modèle L3 ne sort pas en open weights sans revue « red line ».
- **Date** : 2026-12-03/04
- **Lien** : https://technology.org/2026/12/04/deepseek-risk-policy-l1-l2-l3-open-weight-release-limits
- **Pourquoi c'est important** : fin possible de l'open weights au niveau frontière côté Chine. MiniMax M4 suit la même logique (poids promis plus tard).
- **Testable** : Non

## 🆕 Nouveaux Outils & Produits

### Otari par Mozilla AI
- **Quoi** : passerelle IA open source, auto-hébergeable. Un endpoint pour 40+ fournisseurs, clés virtuelles, budgets, web search, exécution de code, MCP.
- **Date** : lancement Product Hunt le 2026-12-04 (247 votes). Date exacte non vérifiée.
- **Lien** : https://github.com/mozilla-ai/otari
- **Pourquoi c'est important** : couche de gouvernance et de coût pour agents, alternative aux passerelles propriétaires.
- **Testable** : Oui (open source, auto-hébergé, ou hébergé sur otari.ai)

### Spero TTS
- **Quoi** : annonce d'une voix IA classée #1 en réalisme sur Design Arena, API gratuite pendant la semaine de lancement. Déclaration du fondateur, un seul post X, non vérifié.
- **Date** : 2026-12-04
- **Lien** : https://x.com/ozgul_oncel/status/2128912224131465340
- **Pourquoi c'est important** : à confirmer. Candidat Voice AI.
- **Testable** : Oui (API gratuite en semaine de lancement)

### MAI Transcribe 2.5 (Microsoft)
- **Quoi** : speech-to-text, 65 langues, 0,10 $ par heure d'audio.
- **Date** : 2026-12-04 (Product Hunt, 122 votes)
- **Lien** : https://www.producthunt.com/products/mai-image-2-3
- **Pourquoi c'est important** : prix très bas pour la STT. Le nom de l'URL est incohérent, à vérifier.
- **Testable** : Oui (payant, API)

### Autres lancements Product Hunt à noter
- Propello (transforme un abonnement Claude/Codex en app builder), Loupe (agent qui corrige une app Mac), Trotta Mail (e-mail filtré pour agents IA), sploithound (détection de faux exploits et malwares dans des repos GitHub). Liens sur https://www.producthunt.com/ (voir les noms). Aucun n'est confirmé par une seconde source.

### GitHub Trending (open source)
- mattpocock/skills (+694 étoiles/jour) : https://github.com/mattpocock/skills
- andrewyng/openworker (+297) : https://github.com/andrewyng/openworker
- cursor/plugins (+279) : https://github.com/cursor/plugins
- thesysdev/openui (+231), standard ouvert pour l'UI générative : https://github.com/thesysdev/openui
- ChromeDevTools/chrome-devtools-mcp (+158) : https://github.com/ChromeDevTools/chrome-devtools-mcp

## 🧠 Mises à jour de Modèles

### MiniMax M4
- **Quoi** : MoE de 2,74T de paramètres (66B actifs), contexte 1M tokens, 0,80 $ / 3,10 $ par M de tokens. API uniquement, poids promis après évaluations de sécurité.
- **Date** : 2026-12-03
- **Lien** : https://betanews.com/article/minimax-m4-model-api-launch/ (benchmarks : https://artificialanalysis.ai/models/minimax-m4)
- **Pourquoi c'est important** : modèle chinois frontière, pensé pour puces chinoises. Chiffres issus de sources secondaires.
- **Testable** : Oui (API payante, M Plan)

### Google Gemini 4 Neon dans AI Mode (Search)
- **Quoi** : Neon et Carbon accessibles aux abonnés AI Pro/Ultra. API Interactions : modification des instructions et outils en cours de conversation (preview). Palier « deferred » Gemini à -50 % en GA.
- **Date** : 2026-12-04
- **Lien** : https://9to5google.com/2026/12/04/gemini-4-neon-now-available-for-ai-mode-in-google-search/
- **Pourquoi c'est important** : Pichai annonce 100T de tokens API en deux semaines (déclaration, secondaire).
- **Testable** : Oui

### Autres modèles (sources uniques, à vérifier)
- Amazon Ergo (1,1T, 55B actifs, open weights, 2026-12-01), GLM-5.4 (Z.AI, 12-02), DeepSeek V4.1 Flash (12-03), Qwen4-35B-A3B (Alibaba), MedGemma 2 (Google), Step 5 (StepFun). Source : https://llmgateway.io/timeline

## 🔬 Research

- Anthropic, « Measuring model capabilities for pacing the frontier » (Jared Kaplan). Répond à la proposition de Jakub Pachocki d'utiliser la perte de pré-entraînement. Kaplan montre ses limites (ignore le RL, facile à tricher) et publie la courbe d'Anthropic. https://www.anthropic.com/research/measuring-capabilities-pacing-frontier
- Débat sur l'ECC et la crypto : HN (808 pts) sur une attaque que l'IA aurait redécouverte, et rapport de la NSA qui aurait demandé à OpenAI et Anthropic de suspendre des recherches (non confirmé par les parties). https://an.dywa.ng/ecc.html — https://cybernews.com/ai-news/openai-anthropic-encryption-research/
- OpenAI, papier sur la multiplication matricielle : 111 pts sur HN. https://www.newscientist.com/article/2602472-openai-solved-a-huge-problem-in-computer-science-and-didnt-even-notice/

## 📝 À surveiller

- OpenAI : fin novembre à environ 20 % sous l'objectif trimestriel (WSJ/Bloomberg), lié à un lancement faible de GPT-6.2. Source secondaire. https://www.bloomberg.com/news/newsletters/2026-12-04/openai-s-dour-revenue-report-sours-nascent-ai-recovery
- Anthropic : cotée en bourse depuis environ deux semaines, entrée annoncée au Nasdaq-100 ; HN 325 pts sur « Claude tombe encore dans d'anciens jailbreaks » (IEEE Spectrum). https://spectrum.ieee.org/anthropic-ipo-security
- Cognition : levée de plus de 3 Md$ à 78 Md$ de valorisation (un seul agrégateur).
- Sécurité offensive IA : outil « Artex » soupçonné dans des intrusions visant des agences américaines (post X, non vérifié) ; agents réalisant des intrusions en quelques minutes (AWS, Perplexity, agrégateurs).
- Nvidia retarde son rapport trimestriel (faiblesses de contrôle interne, WSJ). https://www.wsj.com/finance/regulation/nvidia-delays-quarterly-report-due-to-material-weaknesses-in-internal-controls-4543b645
- Cursor rebaptisé Grok Build après rachat par SpaceX (source unique du 30/11).
- Vélo MCP : Vercel MCP ajoute AI Gateway ; Salesforce MCP Server en GA prévu en décembre.
- Rien d'exploitable sur Reddit (collecte vide) ni de nouveauté vérifiée pour Meta, xAI, Mistral (un « Crashtral » listé par un agrégateur seulement).

## 📊 Résumé

- **Top 3 du jour** : 1) OpenAI revendique la réfutation de la conjecture de Poincaré lisse 4D (non vérifiée). 2) Gemini 4 Live / Live Translate (Voice AI temps réel). 3) La politique de DeepSeek sur les poids ouverts, avec MiniMax M4 en API seule.
- **À tester en priorité** : Otari (open source), Gemini 4 Live en preview (AI Studio), MAI Transcribe 2.5 (STT à bas prix), Spero TTS pendant la semaine gratuite, mattpocock/skills pour agents de code.
