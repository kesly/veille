# AI Watch — 2026-12-28 Matin

> Collecte : treg 3/4 sources (X en erreur, Reddit vide), 12 recherches extended, GitHub Trending ok, 2 pages lues, 3 items confirmés par une deuxième source. Dimanche creux : aucune release majeure datée du 26-27/12.

## 🔥 Breaking
### Claude Desktop : test « umber-finch » de device check (controverse)
- **Quoi** : Un teardown (LiteLoaderCC) a révélé un module WASM déclenché par le serveur dans Claude Desktop Windows (136 champs, ~153 requêtes système natives). Selon un ingénieur Anthropic (Addy Osmani, via X), c'était un test limité visant les fermes de comptes/revendeurs ; il est désactivé et ne lisait pas les chats.
- **Date** : analyse du 25/12, buzz HN le 27-28/12 (312 pts)
- **Lien** : https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/docs/device-check-umber-finch-conclusions.md · https://mlq.ai/news/anthropic-disables-hidden-claude-desktop-umber-finch-device-check/
- **Pourquoi c'est important** : Enjeu confiance/vie privée sur un client desktop d'IA ; Anthropic n'a pas dit s'il réutiliserait le mécanisme. Le titre HN « trojan » est sensationnaliste.
- **Testable** : Non (analyse statique à lire ; confirmé par 2 sources, mais l'analyse est en chinois et émane d'un tiers)

## 🆕 Nouveaux Outils & Produits
### T3 Code v0.1.18 (open source)
- **Quoi** : App open source pour piloter plusieurs agents de code depuis une seule interface.
- **Date** : Product Hunt du jour (198 votes)
- **Lien** : https://www.producthunt.com/products/t3-code
- **Pourquoi c'est important** : Orchestration multi-agents côté dev, gratuit.
- **Testable** : Oui, install depuis la page.

### ElevenLabs Voice Design v4
- **Quoi** : Création de voix à partir d'une description, pour Eleven v4 ; accents régionaux améliorés. API `eleven_ttv_v4` dispo depuis le 21/12 (annonce le 16/12). Payant.
- **Lien** : https://elevenlabs.io/docs/changelog/2026/12/21
- **Pourquoi c'est important** : Voice AI ; attention, l'endpoint par défaut serait encore v2 et les 19 voix par défaut expirent le 31/12 (DEV Community).
- **Testable** : Oui, via API/ElevenCreative.

### Reverse API Engineer (open source) / Canva Dream Lab
- **Quoi** : Transforme des sites en clients API typés (114 votes) ; Canva reconstruit son studio IA image/vidéo/audio (95 votes).
- **Lien** : https://www.producthunt.com/products/reverse-api-engineer · https://www.producthunt.com/products/canva
- **Testable** : Oui

### Meta Muse Realtime Voice / Muse Video 2 & Image 2
- **Quoi** : Speech-to-speech ouvert aux développeurs (0,02 $/min) ; Muse Video 2 (clips 30 s avec audio, 0,08 $/s, n°1 sur 5 classements Artificial Analysis selon Meta) et Image 2 (0,01 $/image), annoncés le 16/12.
- **Lien** : https://techcrunch.com/2026/12/16/metas-muse-can-now-make-images-and-videos-so-brace-for-holiday-ai-slop/
- **Pourquoi c'est important** : Plus de 72 h, mis en contexte. Payant via Meta Model API.
- **Testable** : Oui (API)

## 🧠 Mises à jour de Modèles
### Tencent Hy4.1-flash (open weights)
- **Quoi** : MoE 220B (12B actifs), 1M de contexte, vision, 74,9 % sur OSWorld 2.1 (chiffre Tencent). Poids BF16 + INT4/GGUF ; licence Tencent Hy (accord requis au-delà de 50 M$ de revenu ou 100 M MAU). API ~0,07 $/M tokens en entrée.
- **Date** : 23-24/12/2026
- **Lien** : https://huggingface.co/tencent/Hy4.1-flash
- **Pourquoi c'est important** : Modèle ouvert très bon marché orienté computer-use ; pas encore de benchmarks indépendants.
- **Testable** : Oui (Hugging Face, GGUF local)

### DeepSeek-V4.1-Flash-1214 / Kimi K3.2 Flash
- **Quoi** : Mise à jour DeepSeek du 14/12 (meilleur computer-use long horizon, prix inchangé) ; un billet HN du jour optimise son inférence sur un GB10. Kimi K3.2 Flash (1M contexte) ajouté à Vercel AI Gateway.
- **Lien** : https://api-docs.deepseek.com/updates/ · https://runtimenotes.com/blog/optimizing-deepseek-v4-1-flash-1214-inference-on-a-single-gb10/
- **Testable** : Oui (API)

### Rappel : sorties récentes (>72 h)
Claude Opus 5.6 / Sonnet 5.6 (21/12), Gemini Helium (18/12), Mistral 5 Flash/Nano en preview (17/12). Sources agrégateurs, à vérifier.

## 🔬 Research
RAS vérifié. Signalé seulement : « RH lean formalization » (arXiv, 28 pts HN) et une affirmation d'agrégateur sur OpenAI/BSD, non vérifiée.

## 📝 À surveiller
- Fuite chez Mistral (accès non autorisé à des environnements Vibe, 24/12), périmètre inconnu.
- Effondrement d'une structure sur le chantier Nscale pour Anthropic ; coût de l'assurance dette IA au plus haut (FT, 201 pts HN) ; part des puces Nvidia IA dans la capacité EUV mondiale passée à 6-9 % (Epoch).
- Amazon en discussion pour ouvrir son store aux agents Meta/OpenAI (FT, via agrégateur).
- Mistral Discovery (équipe science, 22/12).
- GitHub Trending : Agent-Reach (CLI d'accès web pour agents), Horizon (radar d'actus IA), MinerU (PDF vers Markdown), lusor (vrais téléphones pour agents), pi-web.
- Billets HN : « Pulling up the ladder » (1199 pts), « I spent 4 days trying to fake a human mouse ».

## 📊 Résumé
- **Top 3 du jour** : 1) Controverse device check Claude Desktop ; 2) Tencent Hy4.1-flash open weights ; 3) ElevenLabs Voice Design v4 / T3 Code.
- **À tester en priorité** : Hy4.1-flash (GGUF), T3 Code, Voice Design v4 via API.
