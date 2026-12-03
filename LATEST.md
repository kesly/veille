# AI Watch — 2026-12-03 Matin

> Collecte : treg 4/4 sources (Reddit et X quasi vides), 15 recherches extended, GitHub Trending ok (16 repos seulement), 3 pages lues, 5 items confirmés par une deuxième source.

## 🔥 Breaking

### Amazon Ergo — modèle open-weights de coding (1,1T paramètres)
- **Quoi** : MoE de 1,1T paramètres (≈55B actifs, contexte 1M tokens, texte seul) pour agents de code, présenté à re:Invent. Poids sur Hugging Face, disponible sur Bedrock à 1 $/M tokens en entrée et 3 $/M en sortie. Amazon annonce la 1re place parmi les modèles open-weights américains sur 7 benchmarks de coding, mais Kimi K3.1 Pro le bat encore sur plusieurs (selon des tests indépendants).
- **Date** : 1-2 décembre 2026
- **Lien** : https://www.aboutamazon.com/amazon-ergo — https://www.geekwire.com/2026/amazon-shifts-ai-strategy-with-new-open-weights-ergo-model-and-faster-trainium3sr-system/
- **Pourquoi c'est important** : Amazon passe à « on donne le modèle, on vend la vitesse » (Trainium3SR). Plus de 1 700 pts sur HN. Licence non permissive : accord séparé requis pour l'hébergement commercial au-dessus d'un seuil de revenus (≈20 M$ selon un média).
- **Testable** : Oui — Bedrock (payant) ou poids HF (open-weights, licence Amazon), conteneurs vLLM/SGLang.

### Gemini 4 Live et Gemini 4 Live Translate (Google)
- **Quoi** : nouveaux modèles audio temps réel. Latence au premier audio de 0,39 s (plus de 3x plus rapide que Gemini 3.8 Live), traduction dans 70+ langues, vidéo proactive, 2 000+ voix, SynthID sur l'audio généré. Tarif d'environ 0,023 $/min cité par une seule source.
- **Date** : 2 décembre 2026
- **Lien** : https://x.com/Google/status/2128176089730257358 — https://www.androidauthority.com/gemini-4-live-and-live-translate-launch-3742277/
- **Pourquoi c'est important** : fait pression sur ElevenLabs et sur les modèles voix d'OpenAI. Sur Tau Voice v2, il est 4e selon Artificial Analysis. Les lunettes Gemini sortent le 10 décembre.
- **Testable** : Oui — Google AI Studio et Gemini Live API (payant), app Gemini, Google Translate.

### Anthropic retarde son prochain modèle et suspend les sorties frontier
- **Quoi** : annoncé le 30 novembre par Dario Amodei, le pretraining du prochain modèle passe de novembre à janvier 2027 (au moins 6 semaines) pour la sécurité des poids et l'alignement. Anthropic suspend aussi la sortie générale de nouveaux modèles frontier tant que ses classifieurs anti-abus ne sont pas meilleurs. Amodei plaide pour une pause réglementaire de 60 à 90 jours.
- **Date** : 30 novembre 2026 (débat toujours actif le 2 décembre)
- **Lien** : https://cyberscoop.com/anthropic-delays-frontier-ai-model-safety-safeguards/ — https://www.dwarkesh.com/p/no-internal-external-gap
- **Pourquoi c'est important** : le calendrier des modèles Claude glisse. Dwarkesh répond en proposant que les modèles internes soient déployés publiquement avant de servir à construire leur successeur (607 pts HN).
- **Testable** : Non

## 🆕 Nouveaux Outils & Produits

### Cursor devient Grok Build (SpaceX)
- **Quoi** : l'app Cursor est renommée Grok Build, avec une Agents Window réécrite (3x plus réactive) en bêta ouverte. Le terminal Grok Build tourne sur le système d'agents de Cursor et ajoute des modèles Anthropic, Google et open.
- **Date** : 30 novembre 2026
- **Lien** : https://9to5mac.com/2026/11/30/spacex-gives-cursor-a-new-name-and-faster-interface/
- **Pourquoi c'est important** : à partir du 7 décembre, @Cursor devient @Build dans Slack, GitHub, Linear et Jira. Impact sur les intégrations d'équipe. Rien n'est dit sur les prix.
- **Testable** : Oui — app Cursor/Grok Build (payant).

### Mistral Multimodal Embed (« Clipstral »)
- **Quoi** : modèle d'embedding open-weight de 1,2B (Apache 2.0) qui met images, vidéo et texte dans un même espace de 1 024 dimensions. Réputé en tête des modèles open jusqu'à 4B en retrieval image/vidéo. Mistral marque aussi les sorties IA des déploiements Serverless à partir du 2 décembre (AI Act).
- **Date** : 30 novembre 2026
- **Lien** : https://casrai.org/news/mistral-releases-clipstral-open-multimodal-embedding-model-research-2026
- **Pourquoi c'est important** : brique RAG multimodale open source.
- **Testable** : Oui — poids ouverts (gratuit).

### AWS Greenlight
- **Quoi** : règles en langage naturel transformées en politiques formellement vérifiées pour contraindre les agents IA.
- **Date** : 1-2 décembre 2026 (re:Invent)
- **Lien** : https://www.ai-news-brief.info/ai-news-brief-roundup-2026-12-01-anthropic-pauses-frontier-releases-openai-apple-feud-eon-raises-250m/
- **Pourquoi c'est important** : garde-fous vérifiables pour les agents. Un seul agrégateur et pas de page produit lue, donc à confirmer.
- **Testable** : Non (détails inconnus).

### Product Hunt / Open source notables
- **Quoi** : Amazon Ergo (136 votes), Friday (Claude Code écrit, Codex relit, 76 votes, open source), HRun (sessions de coding IA Mac/SSH, open source), Keynod (agents qui utilisent des clés API sans les voir, open source), Phanera (personas IA de test d'usabilité, open source), Software Factory Security (contrôle d'accès pour flottes d'agents de code), Atelier Social MCP. Hacker News : Truss (langage pensé pour le code écrit par des agents, https://github.com/finiteloop/truss, 111 pts).
- **Date** : 2 décembre 2026
- **Lien** : https://www.producthunt.com/products/friday-work — https://www.producthunt.com/products/keynod
- **Pourquoi c'est important** : l'outillage agents se concentre sur la sécurité, les secrets et l'orchestration multi-modèles.
- **Testable** : Oui (open source pour Friday, HRun, Keynod, Phanera).

### GitHub Trending (AI)
- **Quoi** : Claude-BugHunter (1 595 étoiles/jour), obra/superpowers (973), firecrawl/firecrawl (839), diagram-design (809), autoclip (790), last30days-skill (693), HKUDS/CLI-Anything (577), minimind (557, LLM 64M entraîné en ~2 h), google-labs-code/stitch-skills (400). Les « skills » pour agents de code dominent.
- **Date** : 3 décembre 2026
- **Lien** : https://github.com/trending?since=daily
- **Pourquoi c'est important** : l'écosystème skills/plugins pour agents est en pleine croissance.
- **Testable** : Oui — repos open source.

## 🧠 Mises à jour de Modèles

### CellGemma (Google DeepMind)
- **Quoi** : modèle biologique ouvert basé sur Gemma 4 E4B (~4,5B), Apache 2.0, qui prédit la réponse de cellules à des médicaments, cytokines et éditions CRISPR. Annonce ~50 % de signal biologique en plus qu'une moyenne statistique, résultats de l'éditeur ou précoces.
- **Date** : 1er décembre 2026 (une source dit le 2)
- **Lien** : https://deepmind.google/models/gemma/cellgemma/ — https://www.marktechpost.com/2026/12/01/google-deepmind-cellgemma-open-model-cell-response/
- **Pourquoi c'est important** : tourne sur un seul GPU de station de travail, criblage virtuel pour la recherche sur le cancer. 568 pts sur HN.
- **Testable** : Oui — Hugging Face, Colab, AI Studio (gratuit).

### Autres modèles
- **Quoi** : Nvidia Nemotron 4 (famille pour agents de longue durée ; Super prévu début 2027, Nemotron 3.5 Decision plus tard en décembre) ; Ai2 DR Tulu 2 (agent de deep research open, 4B) ; Kling Image 4.0 (8K natif) ; OpenAI : GPT-6 Cyber, Sol et Luna sur Bedrock, agent Dots ouvert aux utilisateurs Plus.
- **Date** : 1-2 décembre 2026
- **Lien** : https://aienews.org/digest/2026-12-02/ — https://itbrief.com.au/story/kling-launches-image-4-0-with-native-8k-generation
- **Pourquoi c'est important** : surtout des annonces d'agrégateurs, donc à vérifier avant usage.
- **Testable** : Partiellement.

## 🔬 Research
- DeepMind : algorithmes quantiques plus rapides trouvés avec des agents et de la vérification formelle (https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/, 112 pts HN).
- Papier : les agents de code à contexte compacté ne gardent que ~6 % des réponses exactes contre 40 % des réponses « gist ». Une seule source, donc à confirmer.
- OpenAI aurait publié un résultat sur l'exposant de la multiplication matricielle (2,25), selon un agrégateur seulement : à vérifier.

## 📝 À surveiller
- OpenAI : difficulté à boucler un tour de 20 Md$, procès Apple (481 secrets commerciaux allégués). Agrégateurs seulement.
- NSA : recommandation de passer à la cryptographie post-quantique tout de suite (1 758 pts HN), WireGuard v2 post-quantique, OpenSSH PQ.
- Nvidia et SpaceX : datacenters en orbite, premier système prévu l'an prochain.
- Meta : app IRL et wearables Muse Charm, titres seulement.
- Google : Search en agent personnel (rumeur de presse), « Gemini 4 Neon » (une seule source, non confirmé).
- Apple et OpenAI : escalade juridique avant la concurrence sur le matériel.

## 📊 Résumé
- **Top 3 du jour** : 1) Amazon Ergo (open-weights 1,1T), 2) Gemini 4 Live / Live Translate, 3) le report du prochain modèle d'Anthropic et la pause des sorties frontier.
- **À tester en priorité** : Ergo (Bedrock ou HF), Gemini 4 Live via AI Studio, CellGemma (Colab), Mistral Multimodal Embed, le Grok Build en bêta (avant le passage @Build du 7 décembre).
