# AI Watch — 2027-01-02 Matin

> Collecte : treg 3/4 sources (X en erreur, Reddit vide), 15 recherches extended, GitHub Trending ok, 2 pages lues, 4 items confirmés par une deuxième source.

## 🔥 Breaking

### River-1-Base (River AI)
- **Quoi** : modèle de base open-weight de 2,66T de paramètres (52,8B actifs, MoE 1 536 experts/couche, contexte 1M), pré-entraîné par 4 personnes en ~60 jours sur 2 304 GB300.
- **Date** : 31 déc. 2026 (billet officiel), forte traction HN le 1er janv. (~1 090 pts)
- **Lien** : https://river.ai/river-1-base — poids : https://huggingface.co/riverai-org/River-1-Base
- **Pourquoi c'est important** : plus gros modèle open-weight américain, claim d'efficacité d'entraînement (57 % MFU) et de performance supérieure à des modèles ayant 2 à 10× plus de compute. Benchmarks auto-déclarés ; modèle de base, pas un chatbot ; licence personnalisée (sources divergentes, vérifier le texte sur HF).
- **Testable** : Oui en théorie (poids ~5 To), mais il faut un gros cluster GPU. Open-weight, gratuit.

### Grok 5 bêta (SpaceX Super Intelligence, ex-xAI)
- **Quoi** : bêta fermée de Grok 5 (≈1,8T paramètres, contexte 576K), orientée code/ingénierie ; API à 2 $/6 $ par M tokens (−50 % en bêta) selon la presse secondaire.
- **Date** : 31 déc. 2026
- **Lien** : https://www.datacamp.com/blog/grok-5 ; https://www.techeblog.com/grok-5-beta-release-demo-features/
- **Pourquoi c'est important** : nouveau modèle frontier concurrent ; Artificial Analysis le placerait 4e (indice 60) derrière Anthropic et OpenAI. Détails issus de sources secondaires, pas de confirmation officielle lue.
- **Testable** : Oui, sur candidature via grok.com (payant / bêta, API limitée).

### Anthropic : titres de chats et localisation envoyés au vendeur antifraude Sift
- **Quoi** : Anthropic reconnaît avoir envoyé « par erreur » titres de chats/projets/artifacts (web et Desktop, juin 2024 à déc. 2026) et, pour certains, la localisation mobile (sept. 2025 à juil. 2026) à Sift. Pas de conversations complètes ni d'API. Suppression des données en cours.
- **Date** : 31 déc. 2026 – 1er janv. 2027
- **Lien** : https://www.engadget.com/2361715/anthropic-claude-user-data-unintentionally-sent-to-a-fraud-detection-vendor/ ; https://www.forbes.com/sites/joetoscano1/2027/01/01/anthropic-says-it-sent-chat-titles-other-data-to-fraud-vendor-sift/
- **Pourquoi c'est important** : second incident vie privée en quelques semaines (après le contrôle d'appareil dans Claude Desktop, objet d'une plainte en Californie). Point de vigilance pour les utilisateurs de Claude.
- **Testable** : Non.

## 🆕 Nouveaux Outils & Produits

### TRELLIS.3 (Microsoft Research)
- **Quoi** : générateur 3D unifié sans VAE (3,88B paramètres, flow matching) : génération complète, édition de région, création de parties.
- **Date** : rapport arXiv 30 déc. 2026, HN ~730 pts
- **Lien** : https://microsoft.github.io/TRELLIS.3/ ; https://github.com/microsoft/TRELLIS.3
- **Pourquoi c'est important** : une seule famille de poids pour plusieurs tâches 3D, revendique l'état de l'art en image-vers-3D (auto-déclaré).
- **Testable** : Partiellement. Code d'inférence (open-source) publié, entraînement non publié, statut des poids non confirmé.

### Lancements Product Hunt du jour
- **Quoi** : Skope (design pour agents IA, 242 votes), Metal (agents de code en parallèle sur Mac, 148), Graphify (contexte partagé équipe/agents, open source, 110), Lucebox (agents de code en local, open source, 67), StarVessel (agent de code qui expose chaque requête modèle, open source, 67), Autumn (contrôle Windows à la voix, open source, 78).
- **Date** : 1–2 janv. 2027
- **Lien** : https://www.producthunt.com/products/skope-4 ; https://www.producthunt.com/products/metal-3 ; https://www.producthunt.com/products/graphify-4
- **Pourquoi c'est important** : forte densité d'outils autour des agents de code ; non vérifiés par une seconde source.
- **Testable** : Oui (voir liens ; les mentions « Open Source » sont celles de Product Hunt).

### GitHub Trending (IA)
- **Quoi** : mattpocock/skills (+1 051 ★), firecrawl/firecrawl (+909), KeygraphHQ/shannon (pentester IA, +444), OpenBMB/MiniCPM-o (+362), huggingface/speech-to-speech (+195), NVIDIA/SkillEvaluator (+177), unsloth (+200), llmfit (+45).
- **Date** : 2 janv. 2027
- **Lien** : https://github.com/trending?since=daily
- **Pourquoi c'est important** : les « skills » d'agents et les outils voix open source dominent.
- **Testable** : Oui, open source.

## 🧠 Mises à jour de Modèles
- Grok 5 et River-1-Base : voir Breaking.
- China Telecom aurait publié les poids de Xing4.1-Flash (285B), source unique (agrégateur) : non confirmé.

## 🔬 Research
- TRELLIS.3 (voir ci-dessus).
- Arxiv 2612.49265 : détection de parole sans IA en 18 KiB de C (HN 172 pts), non lu. https://arxiv.org/abs/2612.49265

## 📝 À surveiller
- **Claude Live Translation** : annoncé le 17 déc. 2026 (bêta mobile, Pro/Max/Ultra, ~50 langues), n°1 Product Hunt le 1er janv. Trop ancien pour Breaking. https://www.macrumors.com/2026/12/17/anthropic-claude-quick-write/
- **Échéances API OpenAI** : 6 janv. arrêt de tts-1, tts-1-hd, gpt-4o-mini-tts (remplaçant gpt-realtime-2.1-mini) ; 14 janv. retrait de GPT-4o/4.1 (détails divergents selon les sources, vérifier la page officielle) ; 20 janv. anciens modèles realtime/audio. https://tech.yahoo.com/ai/chatgpt/articles/openai-schedules-jan-14-shutdown-160535685.html
- **Tarifs** : Google Gemini Flash et TTS doublent au 1er janv. ; Zapier MCP facture par appel dès le 5 janv. ; Google Workspace via MCP/CLI obligatoire dès le 1er févr.
- **Anthropic** : Opus 5.6 / Sonnet 5.6 (21 déc.) ; une source évoque un pré-entraînement du prochain modèle en janvier (non vérifié).
- HN : « Newer Claude seems more willing to implement user tracking » (LessWrong), débat sur les conditions d'utilisation de Grok, « 2026 in LLMs » de Simon Willison.
- Bruit d'aggrégateurs non confirmé : outage ChatGPT, Meta louant de la capacité TPU Google.
- Reddit vide et X en erreur côté treg : couverture communautaire partielle.

## 📊 Résumé
- **Top 3 du jour** : 1) River-1-Base (open-weight 2,66T) ; 2) Grok 5 en bêta ; 3) Anthropic / Sift, fuite de titres de chats.
- **À tester en priorité** : dépôt TRELLIS.3 (code d'inférence), huggingface/speech-to-speech, firecrawl, migration avant le 6 janv. des voix OpenAI si vous utilisez tts-1.
