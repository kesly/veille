# AI Watch — 2026-12-16 Matin

> Collecte : treg 4/4 sources (Reddit : 0 post exploitable), 13 recherches extended, GitHub Trending ok, 4 pages lues, 4 items confirmés par une deuxième source (Skydive, Gemini Decision 2, Lyria 4, Kling 4.5 Preview).

## 🔥 Breaking

### OpenAI Skydive (ChatGPT pour Mac)
- **Quoi** : mode de l'app ChatGPT Mac qui pilote l'ordinateur à la voix ou au texte, annoncé 17x plus rapide (jusqu'à 26x en mode Fastest) que le computer use existant, sur GPT-6.1 Terra. Chiffres de vitesse = revendications OpenAI.
- **Date** : 2026-12-14 (Product Hunt le 15)
- **Lien** : https://www.macrumors.com/2026/12/14/openai-skydive-real-time-mac-control/ · https://9to5mac.com/2026/12/14/openai-launches-skydive-a-new-way-to-control-your-mac-by-voice-with-chatgpt/ · https://www.producthunt.com/products/openai
- **Pourquoi c'est important** : le contrôle d'ordinateur devient interactif (temps réel, intervention possible), ce qui rapproche l'agent desktop d'un usage quotidien.
- **Testable** : Oui, si Pro hors EEE/UK/Suisse ou Business Premium. Mettre à jour l'app Mac, icône Skydive. Payant, consomme les limites ChatGPT/Codex. Windows prévu, sans date.

### Google Gemini Decision 2
- **Quoi** : « decision model » : au lieu de générer du texte, il renvoie des probabilités pour 1 à 1000 questions oui/non, choix multiples ou grilles, sur texte, image, audio, vidéo et PDF. Indice Artificial Analysis Decision : 79 (+13), 120-170 ms, 0,10 $/M tokens en entrée, sortie gratuite.
- **Date** : 2026-12-15
- **Lien** : https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/ (source primaire lue, confirmée par plusieurs médias)
- **Pourquoi c'est important** : un format de modèle différent (classification/scoring massif sans coût de sortie), utile pour modération, tri et évals LLM-as-judge.
- **Testable** : Oui, Google AI Studio (Gemini Decisions API, palier gratuit), modèle `gemini-decision-2`, en Preview. Payant sinon.

## 🆕 Nouveaux Outils & Produits

### Lyria 4 (Google DeepMind), musique
- **Quoi** : génération de morceaux jusqu'à 5 min (48 kHz stéréo), plan de chanson avant rendu, édition par section ou stem, génération à partir de ses propres enregistrements. SynthID. Prix API incertain (0,10 $/morceau selon une doc, non confirmé).
- **Date** : 2026-12-15
- **Lien** : https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/
- **Pourquoi c'est important** : passe de « prompt → clip » à un workflow de co-production éditable.
- **Testable** : Oui, Flow Music, AI Studio, API Gemini, app Gemini (Ultra pour l'accès complet). Payant.

### Kling 4.5 Preview (vidéo)
- **Quoi** : clips de 3 à 45 s en une passe, mode brouillon 480p puis rendu 1080p, audio synchronisé (18+ langues), accès site, MCP et API.
- **Date** : 2026-12-14 (dates variables selon les sources)
- **Lien** : https://www.accessnewswire.com/newsroom/en/sports-leisure-and-entertainment/kling-ai-launches-kling-4.5-preview-bringing-45-second-video-gener-1553326
- **Pourquoi c'est important** : durée unitaire record et brouillon pas cher pour itérer.
- **Testable** : Oui (abonnement Kling), preview, reference-to-video pas encore ouvert.

### Product Hunt du jour (agents / voix)
- **Quoi** : Krisp Voice Isolation API (273 votes, voice agents), SciSpace API (agent de recherche en un appel, 211), Claude Widgets iOS (151), Cloudflare Clef 2 (modèle de décision sur Workers AI, 123), Stack Overflow for Agents (109), Sakana Code (open source, 87), AgentJam (open source, 75).
- **Date** : 2026-12-15/16
- **Lien** : https://www.producthunt.com/products/krisp · https://www.producthunt.com/products/cloudflare · https://www.producthunt.com/products/stack-overflow
- **Pourquoi c'est important** : confirme la montée de l'infrastructure pour agents (isolation voix, annuaire, mémoire).
- **Testable** : Oui, selon l'outil (détails non vérifiés, source unique Product Hunt).

### Voice AI : Gradium Phonon
- **Quoi** : TTS open source de 31M/40M paramètres, tourne sur appareil, modèles anglais de 11,5 Mo.
- **Date** : ~2026-12-14/15 (âge indiqué par un agrégateur, non vérifié)
- **Lien** : https://gradium.ai/blog/phonon-gets-smaller-dec-2026
- **Pourquoi c'est important** : TTS embarqué ultra léger.
- **Testable** : Oui (open source).

## 🧠 Mises à jour de Modèles
- Gemini Decision 2 et Lyria 4 : voir ci-dessus.
- DeepSeek V4.1 Flash 1214 (14/12) et GPT-6.3 Astra (11/12) apparaissent dans des agrégateurs seulement, non confirmés : voir « À surveiller ».

## 🔬 Research
- OpenAI aurait publié le 14/12 un manuscrit de preuve de la conjecture de Beal avec formalisation Lean. Non évalué par des pairs, source unique : https://www.ai-news-brief.info/ai-news-brief-roundup-2026-12-15-openai-beals-conjecture-proof-anthropic-agent-teams-renesas-fab/
- HarnessKG (mémoire hypergraphe pour le context engineering) : https://arxiv.org/abs/2612.19018 (arXiv, 53 pts HN).
- Voyage AI, compression sans perte avec LLM « bien plus rapide » : https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/

## 📝 À surveiller
- **GitHub Trending** : heygen-com/hyperframes (éditeur vidéo open source HTML→MP4, +3193 étoiles), BitterSecurity/Decepticon (agent offensif pour red teams, +1685), NousResearch/hermes-agent (+672), mksglu/context-mode (garde les sorties d'outils hors du contexte, +968), obra/superpowers, mattpocock/skills.
- **Talos Engine** : moteur de jeu en Rust pour le « vibe coding » (post X, 10,7k likes, source unique) : https://x.com/SeanPinnock/status/2132888284900606079
- **Perplexity « Browser in the Agent API »** (page lue : exemple de run à 0,14 $) : https://www.perplexity.ai/hub/blog/introducing-the-browser-in-the-agent-api
- **Politique** : lettre ouverte pour protéger l'open-weight (TRACE Act H.R. 11301) https://openintelligence.foundation/protect-open-models/ ; OpenAI demande une agence fédérale de l'IA ; fin du fine-tuning self-serve d'OpenAI (15/12, source unique).
- **Anthropic** (agrégateurs, non vérifié) : Amodei dans 60 Minutes, entrée annoncée au Nasdaq-100 le 21/12, litige avec un comité parlementaire britannique.
- **Sécurité** : rapports de piratages assistés par IA (Mythos 5, Meta) et lettre de 500 chercheurs, source unique par item.
- **Gemini** : nouvel onglet Agent dans l'app (14/12), Gemini 4 ouvert à 7 outils de code tiers jusqu'au 9/01/2027 (Ultra).
- Fly.io Sprites 2 (121 pts HN), « Principles of Loop Engineering » (545 pts HN), Manifest (60 M$ seed, évaluation d'agents/Harbor).

## 📊 Résumé
- **Top 3 du jour** : 1) OpenAI Skydive, 2) Gemini Decision 2, 3) Lyria 4.
- **À tester en priorité** : Gemini Decision 2 (AI Studio, gratuit pour prototyper), Lyria 4 (AI Studio / Gemini API), Gradium Phonon (open source), hyperframes (open source, GitHub).
