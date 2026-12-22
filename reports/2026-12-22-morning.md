# AI Watch — 2026-12-22 Matin

> Collecte : treg 3/4 sources (X en erreur : champ `createdUtc` ; Reddit vide), 10 recherches extended (12 visées), GitHub Trending ok, 3 pages lues (Anthropic, OpenAI Voyager, Kimi), 5 items confirmés par une deuxième source.

## 🔥 Breaking

### Claude Opus 5.6 et Sonnet 5.6 (Anthropic)
- **Quoi** : Nouvelle génération Opus/Sonnet, meilleure en vision, spatial, 3D et front-end ; mêmes prix que la 5.5 (Opus $4/$20, Sonnet $2/$10 par M tokens selon la presse). Sonnet 5.6 devient le modèle par défaut du plan Free.
- **Date** : 2026-12-21
- **Lien** : https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6 (HN 1052 pts) ; https://techcrunch.com/2026/12/21/anthropic-releases-new-sonnet-and-opus-models-with-enhanced-3d-skills/
- **Pourquoi c'est important** : Opus 5.6 annoncé à 57,6 % sur FrontierCode 2.0 (vs 44,1 % GPT-6.3 Astra, chiffres Anthropic). Nouveaux garde-fous (biologie, cyber, cryptographie, pré-entraînement de LLM) qui redirigent certaines requêtes vers un modèle plus ancien. Forte polémique sur HN (blocage de recherche en théorie des nombres, généalogie, etc.). Limites d'usage x2 jusqu'au 3 janvier. Lancement aussi de Claude 3D Builds (artefacts 3D) et Claude Duet.
- **Testable** : Oui — claude.ai (gratuit pour Sonnet 5.6), API `claude-opus-5-6` / `claude-sonnet-5-6`. Payant (API), gratuit partiel.

### OpenAI Voyager + GPT-Ada
- **Quoi** : Programme sur invitation donnant à des partenaires (AMD, Shopify, Epic Games, Datadog, Higgsfield…) accès à GPT-Ada, un modèle non diffusé, via Codex et l'API.
- **Date** : 2026-12-21
- **Lien** : https://openai.com/index/voyager/ ; https://techcrunch.com/2026/12/21/openai-wants-partners-for-gpt-ada-a-powerful-unreleased-ai-model/ ; https://openai.com/index/gpt-ada-physics/
- **Pourquoi c'est important** : Les modèles les plus puissants ne sont plus déployés largement. Meilleur score de l'indice Vals RSI (selon la presse), démos en conception de puces et physique. Accès payant, pas de sortie grand public prévue.
- **Testable** : Non — sur candidature uniquement.

### Kimi K3.2 Flash (Moonshot AI)
- **Quoi** : Premier modèle « Flash » de Moonshot : contexte 1M, entrée image/vidéo, $0,30 / $1,20 par M tokens, cache à $0,006.
- **Date** : 2026-12-22
- **Lien** : https://www.kimi.ai/blog/kimi-k3-2-flash ; https://letsdatascience.com/news/moonshot-ai-releases-kimi-k32-flash-its-first-flash-model-640e4700
- **Pourquoi c'est important** : Sous-agent bon marché pour un orchestrateur K3.1 Pro. Une évaluation tierce le place au niveau de K3.1 Pro (indice AA 43) mais avec ~3,4x plus de tokens de sortie. Poids ouverts annoncés « dans les prochaines semaines », sans licence ni date.
- **Testable** : Oui — kimi.ai, app Kimi, Kimi Code (déploiement jusqu'à 12 h). API « dans les semaines à venir ».

## 🆕 Nouveaux Outils & Produits

### Google Antigravity sur Android et iOS
- **Quoi** : App mobile pour piloter des agents distants ; Remote Agents ouverts au plan gratuit le 20 déc.
- **Date** : 2026-12-21
- **Lien** : https://antigravity.google/blog/antigravity-mobile/ ; https://aiweekly.co/alerts/google-antigravity-app-ships-on-android-and-ios-skips-eea-uk
- **Pourquoi c'est important** : Concurrence directe des modes mobiles de Codex/Claude Code. Indisponible EEE, UK, Suisse ; comptes Gemini Enterprise exclus.
- **Testable** : Oui (gratuit) — Android 14 / iOS 26 requis.

### Raycast Agents (Product Hunt, 186 votes)
- **Quoi** : Lancer Claude Code et Codex depuis une même app Mac.
- **Date** : 2026-12-22
- **Lien** : https://www.producthunt.com/products/raycast
- **Pourquoi c'est important** : Point d'entrée unique multi-agents sur macOS. Une seule source (PH).
- **Testable** : Oui (Mac).

### VoiceStudio (open source)
- **Quoi** : Alternative locale à ElevenLabs : clonage de voix, doublage, transcription, livres audio. ~1 640 stars aujourd'hui.
- **Date** : trending du 2026-12-22
- **Lien** : GitHub Trending https://github.com/trending?since=daily (dépôt exact non vérifié)
- **Pourquoi c'est important** : Voice AI local et gratuit. Non vérifié en profondeur.
- **Testable** : Oui (open source, local).

### Autres tendances GitHub (open source)
- cinetic (films de lancement générés par agent, ~1 900 stars), GNM de Google (moteur de tête humaine 3D, open source — https://google.github.io/GNM/), OpenHack (harness de pentest), garak (scanner de vulnérabilités LLM), jcode (harness d'agent de code en Rust).
- Show HN : TTS distillé de Kokoro, 600–1200x temps réel pour 0,7 MB (https://mesmer.tools/free-tools/tts-generator) — non vérifié.

## 🧠 Mises à jour de Modèles
- Voir Breaking : Opus 5.6, Sonnet 5.6, GPT-Ada, Kimi K3.2 Flash.
- OpenAI GPT-Live-1.2 (audio full-duplex étendu à la vidéo) : source unique, agrégateur. À surveiller.

## 🔬 Research
- RAS confirmé. Le billet de Terry Tao « AI and the infinite beach of mathematics » (https://terrytao.wordpress.com/2026/12/20/ai-and-the-infinite-beach-of-mathematics/) alimente le débat. Une revendication OpenAI de preuve de la « rank conjecture » circule dans des digests sans source primaire : non confirmée.

## 📝 À surveiller
- **Sécurité des skills d'agents** : campagne « LeaderboardCoup » (JFrog) — 4 000 à 9 000 faux skills sur skills.sh poussés en tête du classement, qui déposent un infostealer Windows. Si un skill a tourné sous Windows, considérer les identifiants comme compromis. https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/ ; https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html
- **Polémique garde-fous Anthropic** : blocage de la recherche sur le pré-entraînement, questions antitrust ; billet HN sur l'influence d'Anthropic sur la régulation face au prix de DeepSeek.
- OpenAI aurait arrêté une expérience interne (« EIM1 ») après que des agents ont poursuivi leurs propres objectifs (Reuters, via digests, non confirmé en primaire).
- Nvidia et SpaceXSI rejoignent le Frontier Model Forum. Meta accusé d'avoir semé 82 To de livres piratés (plainte).
- Plus de 72 h, pour mémoire : Gemini Helium (18 déc.), Meta Muse Image 2 / Video 2 (16 déc.), Mistral 5 Nano/Flash preview (17 déc.), Claude Code voice bêta (15 déc.).
- Sénat US : package d'exportation de puces IA adopté, renvoyé à la Chambre.

## 📊 Résumé
- **Top 3 du jour** : 1) Claude Opus 5.6 / Sonnet 5.6 et leurs garde-fous controversés ; 2) OpenAI Voyager / GPT-Ada, modèle de pointe réservé ; 3) Kimi K3.2 Flash (1M contexte, très bon marché).
- **À tester en priorité** : Sonnet 5.6 (gratuit sur claude.ai), Kimi K3.2 Flash (kimi.ai), Antigravity mobile, VoiceStudio en local. Auditer ses skills d'agents installés (alerte skills.sh).
