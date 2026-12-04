# AI Watch — 2026-12-04 Matin

> Collecte : treg 4/4 sources (Reddit vide : 0 post remonté), 17 recherches extended, GitHub Trending ok, 4 pages lues, 8 items confirmés par une deuxième source.

## 🔥 Breaking

### Qwen4-35B-A3B (Alibaba) — poids ouverts
- **Quoi** : premier modèle open-weight de la famille Qwen4. MoE multimodal (entrée image), attention hybride linéaire/sparse, contexte natif 1M tokens, ~3B paramètres actifs (total 56-57B selon les sources), licence Apache 2.0.
- **Date** : 2026-12-04 (poids publiés vers 02:00 UTC)
- **Lien** : https://huggingface.co/Qwen/Qwen4-35B-A3B
- **Pourquoi c'est important** : un modèle agentique/coding tournant en local avec 1M de contexte. Déjà dispo sur Ollama (`ollama run qwen4`, `ollama launch claude --model qwen4`). Les benchmarks (meilleur que Qwen3.8-27B) viennent de Qwen. API Qwen Cloud « bientôt », sans prix publié.
- **Testable** : Oui, open source et gratuit. Ollama, vLLM, SGLang, Transformers.

### MiniMax M4 — lancement API (poids non publiés)
- **Quoi** : MoE multimodal de 2,74T paramètres (66B actifs), contexte 1M, entraîné/optimisé pour puces chinoises (Huawei Ascend, T-Head).
- **Date** : 2026-12-03
- **Lien** : https://github.com/MiniMax-AI/MiniMax-M4 (source croisée : https://qz.com/minimax-m4-ai-model-huawei-ascend-chips-120326)
- **Pourquoi c'est important** : premier modèle chinois à plus d'un billion de paramètres depuis les nouvelles restrictions sur les puces. Le README dit « weights soon » : le titre HN « open-weight » est donc prématuré. Classement revendiqué par MiniMax, non confirmé indépendamment.
- **Testable** : Oui via API (payant : 0,8 $/M tokens en entrée, 3,1 $/M en sortie), MiniMax Code. Poids : pas encore.

### Amazon Ergo — premier modèle open-weight d'Amazon
- **Quoi** : MoE texte de ~1,1T paramètres pour le coding et les agents longs, poids sur Hugging Face et sur Bedrock (1 $/M en entrée, 3 $/M en sortie). Licence Amazon propre, usage commercial autorisé, non OSI.
- **Date** : 2026-12-01 (re:Invent), à la limite des 72 h
- **Lien** : https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/
- **Pourquoi c'est important** : alternative américaine aux modèles chinois ouverts. Amazon annonce la 1re place parmi les modèles open-weight US sur 7 benchmarks de code. Kimi K3.1 Pro reste devant sur la plupart des benchmarks publics.
- **Testable** : Oui via Bedrock ou en téléchargeant les poids (1,1T : infra lourde).

## 🆕 Nouveaux Outils & Produits

### Gemini 4 Live + Live Translate (Google) — voice AI
- **Quoi** : modèle voix temps réel, premier audio en 0,39 s (>3x plus rapide que Gemini 3.8 Live), traduction live ~70 langues, 2000+ voix preset.
- **Date** : 2026-12-02
- **Lien** : https://venturebeat.com/technology/google-unveils-gemini-4-live-and-live-translate-undercutting-elevenlabs-and-flagship-openai-voice-models-by-3x
- **Pourquoi c'est important** : moins cher qu'ElevenLabs et que les modèles voix OpenAI selon VentureBeat. Les chiffres de benchmark varient d'un média à l'autre. Cible les lunettes Google (sortie le 10 déc.).
- **Testable** : Oui, Gemini app, AI Studio, Live API (payant). Le clonage de voix est limité au Tier 3.

### FLUX 3.1 Image (Black Forest Labs)
- **Quoi** : modèle unifié génération + édition d'image, ~3 s pour 1 MP, variantes Fast et Quality.
- **Date** : 2026-12-03
- **Lien** : https://bfl.ai/blog/flux-3-1
- **Pourquoi c'est important** : 0,015 $ (Fast) et 0,03 $ (Quality) par image selon BFL, soit environ 69 % de moins que la version précédente. BFL revendique un meilleur Elo que Nano Banana 2.1 (chiffre de l'éditeur). Disponibilité des poids incertaine.
- **Testable** : Oui via API BFL, fal.ai, Vercel AI Gateway (payant).

### Cursor devient Grok Build (SpaceX/xAI)
- **Quoi** : fusion de Cursor et de l'ancien Grok Build sous le nom Grok Build : app desktop, web, CLI/TUI unifié, Agents Window en bêta ouverte, modèles open-weight, Anthropic, Google et OpenAI selon le plan.
- **Date** : 2026-11-30 (Product Hunt le 12-03)
- **Lien** : https://www.heise.de/en/news/AI-coding-Cursor-folds-into-Grok-Build-11544347.html
- **Pourquoi c'est important** : le rebranding du principal IDE IA. À partir du 7 déc., il faut utiliser @Build à la place de @Cursor dans Slack, GitHub, Linear et Jira.
- **Testable** : Oui, payant.

### OpenAI Dots étendu à ChatGPT Plus
- **Quoi** : assistant « always-on » avec son propre ordinateur cloud et son navigateur, joignable via ChatGPT ou Slack. Lancé en sept. pour Pro/Business, ouvert à Plus le 12-02.
- **Date** : 2026-12-02 (extension, pas un lancement)
- **Lien** : https://winbuzzer.com/2026/12/03/openai-releases-improved-chatgpt-mobile-app-and-dots-always-on-ai-agents-for-plus-plan-users-xcxwbn/
- **Pourquoi c'est important** : agents persistants à 20 $/mois. Les achats passent par ChatGPT Wallet, avec validation de l'utilisateur.
- **Testable** : Oui avec un abonnement Plus.

### Product Hunt — agents et MCP
- **Quoi** : CreateOS Sandbox OSS (sandboxes open source pour agents, 268 votes), Rook for Agent Assurance (test d'agents, 364), athletedata MCP (Garmin/WHOOP dans Claude/ChatGPT, 205), siliXon (design de PCB depuis ChatGPT/Claude, 86), MAI Realtime 1 de Microsoft (speech-to-speech dès 0,01 $/min, 77).
- **Date** : 2026-12-03
- **Lien** : https://www.producthunt.com/products/createos
- **Pourquoi c'est important** : l'outillage autour des agents (sandbox, test, MCP) domine. MAI Realtime 1 est en preview à accès limité sur Foundry, sur demande.
- **Testable** : CreateOS (open source) oui. MAI Realtime 1 : sur candidature.

## 🧠 Mises à jour de Modèles

### Prelude 9B (OpenEuroLLM)
- **Quoi** : modèle de base dense 9B, ~10T tokens, 35-36 langues, contexte 256K. Poids, données, code et logs d'entraînement publiés sous Apache 2.0.
- **Date** : 2026-12-03
- **Lien** : https://openeurollm.eu/blog/prelude-announcement
- **Pourquoi c'est important** : modèle européen entièrement ouvert, données comprises. C'est un modèle de base sans instruction-tuning ; la version instruct est annoncée « dans les prochaines semaines ».
- **Testable** : Oui (Transformers, vLLM, SGLang), à fine-tuner.

### Mistral Crash Dynamics (« Crashtral »)
- **Quoi** : premier modèle de physique de Mistral (famille Forged), prédit la déformation d'un véhicule en choc frontal en quelques secondes. Aperçu précoce.
- **Date** : 2026-12-03
- **Lien** : https://mistral.ai/news/mistral-crash-dynamics/
- **Pourquoi c'est important** : scaling laws appliquées à la simulation industrielle. Poids ouverts annoncés pour janvier 2027 (papier : arxiv 2612.04257).
- **Testable** : Non pour l'instant.

## 🔬 Research
RAS vérifié. Un seul item repéré : un billet de Sebastian Raschka, « How far behind are open-weight models? » (573 pts HN), https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html. Je ne l'ai pas lu, il va dans « À surveiller ».

## 📝 À surveiller
- **Open-weight vs frontier** : 5 sorties ouvertes en 4 jours (Qwen4, Ergo, MiniMax M4, Prelude, DeepSeek-v4.1-Flash). Le billet de Raschka sur l'écart est à lire.
- **DeepSeek-v4.1-Flash 748B sur une seule RTX 4090** : étude d'axel-labs (254 pts HN), non vérifiée. https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090
- **Anthropic** : retard de pré-entraînement du prochain modèle (source : un agrégateur, non confirmé). Anthropic a aussi publié « Containing AI agents with honeytokens » et un déploiement de Claude dans les datacenters clients via AWS. Le fil d'actualité mentionne aussi son IPO (Nasdaq : ANT).
- **Sécurité post-quantique** : l'avis NSA (2718 pts HN) et la déclaration commune des grands labs, d'Amazon, d'Apple, de Cloudflare, de Google et de Microsoft sur le passage au post-quantique. Les articles disent que l'IA affaiblit le chiffrement actuel.
- **Mistral** : Clipstral (~1,2B, Apache 2.0, non confirmé sur le site de Mistral), Vibe Slides, Workflows SDK v4, GLM-5.4 sur Mistral Cloud.
- **Politique** : audition de Jensen Huang au Sénat US, sur l'open source IA et la Chine ; Sanders et le « Ban Artificial Superintelligence Act ».
- **Financement** : Cognition > 3 Md$ à 78 Md$ de valorisation ; Discovery Loop (Jeff Dean) 1,2 Md$ en seed. Non vérifié par une source primaire.
- **GitHub Trending** : Claude-BugHunter (+1,4k étoiles/jour), firecrawl, obra/superpowers, diagram-design, last30days-skill, CLI-Anything, google-labs-code/stitch-skills, opensre. Les skills pour agents de code dominent.

## 📊 Résumé
- **Top 3 du jour** : (1) Qwen4-35B-A3B en Apache 2.0, déjà sur Ollama ; (2) MiniMax M4, 2,74T de paramètres, avec poids encore attendus ; (3) la vague open-weight, avec Amazon Ergo en tête côté US.
- **À tester en priorité** : `ollama run qwen4` ; Gemini 4 Live (Live API) ; FLUX 3.1 Image via fal.ai ; CreateOS Sandbox OSS ; le rebranding Grok Build avant le 7 déc.
