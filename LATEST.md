# AI Watch — 2026-12-06 Matin

> Collecte : treg 4/4 sources (Reddit vide sur les 4 subreddits), 13 recherches extended, GitHub Trending ok, 2 pages lues, 3 items confirmés par une deuxième source.

## 🔥 Breaking

### Déclaration conjointe Anthropic / OpenAI sur des faiblesses cryptographiques trouvées par leurs modèles
- **Quoi** : En testant des modèles non publiés, des chercheurs des deux labos ont trouvé séparément des faiblesses dans des mathématiques de cryptographie qui protègent Internet. Elles n'affectent pas les standards post-quantiques du NIST et ne sont « pas une menace immédiate ». Les deux labos avancent leur migration post-quantique au premier semestre 2027, restreignent l'accès aux résultats et renforcent les garde-fous de leurs modèles.
- **Date** : 2026-12-05 (faisant suite à l'alerte NSA du 2 décembre)
- **Lien** : https://www.anthropic.com/news/joint-statement-cryptography · https://openai.com/index/joint-statement-recent-advances-cryptography/ · https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/
- **Pourquoi c'est important** : Premier cas public où des modèles de pointe découvrent des failles dans la crypto de base. Cela accélère le calendrier de migration PQC pour tout l'écosystème (Chrome retirerait aussi la confiance dans une méthode courante). Post HN à 973 pts. Un média cite « fondations compromises » : formulation non vérifiée, à ignorer.
- **Testable** : Non (indirect : vérifier le TLS post-quantique de ses sites, voir arewepostquantum.com sur Product Hunt)

### Qwen4-35B-A3B (Alibaba), premier modèle ouvert de la famille Qwen4
- **Quoi** : MoE 35B (≈3-3,8B actifs), contexte 1M tokens, entrées texte/image/vidéo, licence Apache 2.0. Alibaba annonce qu'il bat Qwen3.8-27B (chiffres constructeur, pas de test indépendant).
- **Date** : 2026-12-04
- **Lien** : https://pandaily.com/qwen4-35b-a3b-open-weights · https://www.heise.de/en/news/Qwen4-opens-up-Alibaba-releases-model-with-open-weights-11549776.html
- **Pourquoi c'est important** : Modèle multimodal 1M de contexte utilisable en local (quantifié 3 bits ≈ 18 Go de mémoire d'après Unsloth).
- **Testable** : Oui, open-source gratuit, poids sur Hugging Face / ModelScope, build local via Unsloth/llama.cpp

## 🆕 Nouveaux Outils & Produits

### Mistral Vibe (page produit « agent de code pour bases de code énormes »)
- **Quoi** : Agent de code long-horizon de Mistral, apps macOS/Windows/iOS/Android (Linux « bientôt »). Les sources sont contradictoires sur ce qui est réellement nouveau : Vibe Desktop était GA le 17 novembre, Vibe 2.0 antérieur. Plutôt un repositionnement qu'une sortie.
- **Date** : page remontée le 2026-12-05 (349 pts HN)
- **Lien** : https://mistral.ai/products/vibe/
- **Pourquoi c'est important** : Concurrent européen de Claude Code/Codex, bundle avec les plans Le Chat (Pro ≈ 14,99 $/mois selon un site tiers).
- **Testable** : Oui, payant (essai Pro annoncé par un tiers, non confirmé)

### Molmo 3 (Ai2)
- **Quoi** : Modèles vision-langage ouverts 4B/8B avec ancrage 3D, profondeur, distances, segmentation. Poids, données et code ouverts.
- **Date** : 2026-12-03
- **Lien** : https://allenai.org/blog/molmo3 · https://www.producthunt.com/products/allen-institute-of-artificial-intelligence
- **Pourquoi c'est important** : Utile pour la robotique et le spatial ; entièrement ouvert. Licence Apache-2.0 rapportée par un agrégateur, à vérifier.
- **Testable** : Oui, open-source gratuit

### Wispr Flow Canto-2
- **Quoi** : Nouveau modèle de dictée vocale de Wispr Flow, « 10x plus gros » que Canto-1. Aucune deuxième source trouvée.
- **Date** : 2026-12-05 (Product Hunt, 198 votes)
- **Lien** : https://www.producthunt.com/products/wisprflow
- **Pourquoi c'est important** : Voice AI grand public, concurrent direct des outils de dictée.
- **Testable** : Oui, payant/freemium

### Autres lancements notables du jour
- **Notion Notetaker** (183 votes) : mémoire de réunions pour humains et agents. https://www.producthunt.com/products/notion
- **CybeDefend Open Source** (171 votes) : alternative open source à Snyk pilotable par agent de code. https://www.producthunt.com/products/cybedefend
- **KaiNote** (open source, 123 likes X) : assistant IA sur reMarkable 1 en e-ink. https://x.com/thegeeknarrator/status/2129274125101465739
- **Mistral/Chrome DevTools MCP, cursor/plugins** : voir GitHub Trending ci-dessous.

## 🧠 Mises à jour de Modèles
- **MAI-Transcribe-2.5 (Microsoft)** : STT en préversion publique, ~1 h d'audio en moins de 6 s selon Microsoft. Date : 2026-12-03. Via Azure/Foundry, OpenRouter, Vercel. Payant. Source : agrégateurs (https://www.nocode.mba/ai-release-tracker/2026/12), non vérifié sur source primaire.
- **DeepSeek V4.1 Flash** (3 déc., tracker https://llmgateway.io/timeline) et rapport non confirmé selon lequel DeepSeek restreindrait ses modèles ouverts pour raisons de sécurité : à surveiller.
- **TTS** : Gradium (nouveau modèle par défaut, ~50 ms au premier audio), Fish Audio S3 Pro, ByteDance Seed TTS 3.0, le 2 déc. (trackers, non vérifiés). https://gradium.ai/blog/new-tts-model-dec-2026
- **Image/vidéo** : Baidu Unlimited-SVG (image → SVG éditable, MIT, 1er déc.) https://github.com/baidu/Unlimited-SVG/ ; Meta Fuxi (génération/édition/compréhension d'images unifiées, Apache-2.0, 2 déc., via https://www.kombitz.com/2026/12/05/ai-image-video-model-news-roundup-december-5-2026/).

## 🔬 Research
- **Plato's Key** (Stanford Hazy Research) : rotation + échelle globale permettant à un LLM d'utiliser les représentations d'un autre. https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key (post du 25 nov, donc hors fenêtre, signalé car remonté sur HN)
- **« I know better than you »** : évaluation des dépassements silencieux d'instructions sur 15 modèles. https://www.roboticscenter.ai/research/papers/i-know-better-than-you-evaluating-silent-instruction-overrides-across-15-frontier-and-open-2612
- **The bitter lesson for agent memory** (167 pts HN) : https://hatchery.build/blog/the-bitter-lesson-for-agent-memory
- **RLVR book** (eBook gratuit) : https://rlvrbook.com/

## 📝 À surveiller
- **Enquêtes AI Act de l'UE** visant OpenAI et Anthropic (source citée : Bloomberg, via agrégateurs, non confirmé).
- **Revenus OpenAI ~20 % sous les objectifs internes** → baisse des valeurs IA / Nvidia (rapports non confirmés, chiffres divergents).
- **F5 rachète Zenity (~700 M$)** (sécurité des agents) et **Baseten lève 3 Md$ à 30 Md$** : une seule source agrégateur chacun.
- **Meta Muse Charm** (appareil IA portable à 299 $, une seule source).
- **Google** : retrait de Veo 3.1 Fast/Quality le 5 déc. ; Gemini 4 Argon fin d'API le 15 déc. (agrégateurs).
- **ChatGPT/Codex** : passage à un quota unifié par tokens en décembre (source unique).
- **HN** : « I gave Claude a $100 drone » (https://oleksgorpynich.com/blog/claude-drone), « Anthropic is not living up to its ideals » (LessWrong, 320 pts).
- **GitHub Trending (open source)** : VoltAgent/awesome-design-md (+1600★), mattpocock/skills (+1125★), thesysdev/openui (standard de generative UI, +964★), Niko1221/Strata (gros modèles sur matériel grand public), ChromeDevTools/chrome-devtools-mcp (+345★), cursor/plugins, unslothai/unsloth, jundot/omlx (inférence Apple Silicon). https://github.com/trending?since=daily

## 📊 Résumé
- **Top 3 du jour** : 1) Déclaration conjointe Anthropic/OpenAI sur les failles crypto trouvées par IA ; 2) Qwen4-35B-A3B ouvert (1M contexte, Apache 2.0) ; 3) Mistral Vibe repositionné comme agent de code pour grosses bases de code (réserve : nouveauté réelle incertaine).
- **À tester en priorité** : Qwen4-35B-A3B en local (Unsloth, ~18 Go) ; Molmo 3 (4B/8B) ; chrome-devtools-mcp ; Mistral Vibe ; arewepostquantum.com pour auditer son TLS.
