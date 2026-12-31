# AI Watch — 2026-12-31 Matin

> Collecte : treg 0/4 sources (HTTP 402 sur toutes), 16 recherches extended, GitHub Trending ok, 0 pages lues (lecture treg indisponible), 4 items confirmés par une deuxième source.

## 🔥 Breaking

### Google : code de Gemini 4 volé, 8-K « material »
- **Quoi** : Alphabet déclare à la SEC qu'un attaquant a copié le code de deux modèles Gemini (Gemini 4 Hydrogen et Carbon) via un identifiant d'employé, dans un environnement cloud de test, les 24-25 décembre. Pas de précision sur d'éventuels poids de modèles.
- **Date** : 29-30 décembre 2026
- **Lien** : https://www.cnbc.com/2026/12/29/google-says-attacker-stole-code-of-gemini-ai-models-in-cyber-breach.html ; https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach/ ; https://cyberscoop.com/google-sec-disclosure-gemini-4-carbon-hydrogen-code-theft-breach/
- **Pourquoi c'est important** : première fuite de code d'un modèle frontier déclarée comme incident matériel. Risque de propagation (Anthropic aurait repoussé des tentatives d'intrusion en parallèle, selon Reuters via SiliconANGLE, non confirmé par Anthropic).
- **Testable** : Non

### Anthropic retire un test « anti-fraude » de Claude Desktop après un tollé
- **Quoi** : un test non annoncé (15-27 déc., <10 % des comptes Free/Pro/Max/Ultra) collectait des infos appareil (réglages de sécurité, matériel, usage VPN). Anthropic l'arrête, supprime les données et admet que le code était « plus large que nécessaire ». Correctif dans le build 20.3155.2.
- **Date** : 29-30 décembre 2026
- **Lien** : https://www.bloomberg.com/news/articles/2026-12-30/anthropic-pulls-hidden-tracking-code-after-user-backlash ; https://www.cnbc.com/2026/12/30/anthropic-claude-privacy-backlash.html ; https://www.macrumors.com/2026/12/29/anthropic-removes-claude-spyware/
- **Pourquoi c'est important** : deuxième retrait de code de collecte en six mois, impact sur la confiance. Team, Enterprise, API et Claude Code non concernés.
- **Testable** : Oui — mettre à jour Claude Desktop vers le build corrigé.

## 🆕 Nouveaux Outils & Produits

### Qwen-Audio-4 (Alibaba) — voix
- **Quoi** : trois modèles : Live (full-duplex, dès ¥0,18/min ≈ 0,027 $), TTS (138 langues, annoncé n°1 au classement Artificial Analysis synthèse et clonage vocal), ASR (153 langues, séparation des locuteurs). Post-entraînement en partie sur puces T-Head Zhenwu.
- **Date** : 30 décembre 2026
- **Lien** : https://businessupturn.com/technology/alibaba-releases-qwen-audio-4-voice-models-and-runs-part-of-the-training-on-its-own-chips/ ; https://dev.to/paullovelace/qwen-audio-4-live-costs-27-cents-a-minute-full-duplex-voice-tops-tts-boards-but-tts-and-asr-prices-stay-unpublished
- **Pourquoi c'est important** : concurrent direct des TTS/voice agents occidentaux. Prix TTS/ASR non publiés, pas d'API accessible aux US pour le TTS, API seulement (pas open source).
- **Testable** : Oui — via l'API Qwen (payant), selon disponibilité régionale.

### Open source trending (GitHub, jour)
- **Quoi** : cursor/plugins (spec de plugins Cursor), 0x0funky/agent-sprite-forge (skills d'agents pour générer de l'art 2D de jeu), mattpocock/skills, OpenBMB/VoxCPM (TTS multilingue sans tokenizer, clonage de voix), pbakaus/impeccable (vocabulaire de design pour agents), BitterSecurity/Decepticon (agent de red team autonome, usage offensif : à manier avec précaution), NousResearch/hermes-agent, firecrawl, MinerU, ragflow.
- **Date** : 30-31 décembre 2026
- **Lien** : https://github.com/trending?since=daily
- **Pourquoi c'est important** : forte dynamique « skills/plugins pour agents de code » et TTS open source.
- **Testable** : Oui — repos open source sur GitHub.

## 🧠 Mises à jour de Modèles
RAS de majeur daté du 30 décembre côté labs principaux. Agrégateurs (non vérifiés) : LLaDA3.0-Air-Preview (inclusionAI), Xing4.1-flash (China Telecom AI), Qwen-Image-3.5 (Alibaba, édition d'image, date incertaine). Sources : https://thehype.news/calendar/releases/ ; https://www.benchleader.com/releases

## 🔬 Research
RAS (rien de vérifié sur la période).

## 📝 À surveiller
- **Oracle / OpenAI Jalapeño** : Oracle emprunterait jusqu'à ~16 Md$ (15,7 Md$ selon d'autres sources, Broadcom en soutien) pour acheter les puces d'inférence Jalapeño d'OpenAI. Rapporté par The Information, non confirmé par les entreprises. https://www.theinformation.com/articles/oracle-borrowing-16-billion-buy-openais-jalapeno-chips
- **Mistral** : intrusion dans des workspaces cloud Vibe, impact sur les fichiers clients inconnu (source unique, winbuzzer). https://winbuzzer.com/2026/12/30/mistral-vibe-ai-workspace-breach-customer-code-xcxwbn/
- **Anthropic / AMD** : Claude Mythos aurait porté une partie d'une charge de travail (traitement de prompt) sur AMD MI355X en ~3 jours (via newsletters).
- **xAI** : Grok 4.8 encore en bêta interne selon Musk (28 déc.).
- **Audience IA** : audition de la commission Énergie et Commerce de la Chambre sur la sécurité de l'IA attendue ; deux tribunaux fédéraux divergent sur la divulgation des prompts d'experts.
- **Contexte décembre (hors 72 h)** : Claude Opus 5.6 / Sonnet 5.6 (21 déc.), GPT-6.3 Astra (11 déc.), Voxtral 3.1 de Mistral (21 déc.), Meta Muse Video 2 / Muse Image 2, Gemini Helium.

## 📊 Résumé
- **Top 3 du jour** : 1) vol de code Gemini 4 chez Google (8-K), 2) retrait du test de collecte dans Claude Desktop, 3) Qwen-Audio-4 d'Alibaba.
- **À tester en priorité** : mise à jour de Claude Desktop ; Qwen-Audio-4 via API ; OpenBMB/VoxCPM (open source, TTS).

> Note : treg a répondu HTTP 402 sur HN, Product Hunt, X et Reddit, donc ces sources manquent. Journée de fin d'année calme côté lancements.
