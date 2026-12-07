# AI Watch — 2026-12-07 Matin

> Collecte : treg 4/4 sources (Reddit : aucun post remonté), 14 recherches extended, GitHub Trending ok, 4 pages lues, 5 items confirmés par une deuxième source.

## 🔥 Breaking

### OpenAI et Anthropic : failles trouvées dans de la cryptographie d'internet, migration post-quantique accélérée
- **Quoi** : Déclaration commune. Des chercheurs des deux labs ont trouvé séparément des faiblesses dans certaines cryptographies qui protègent internet, en testant des modèles non publiés. Ils disent que ce n'est pas une menace immédiate pour le public. Les failles ont été signalées au gouvernement US et l'accès à la recherche est restreint. Les deux labs avancent la migration de leurs propres systèmes au premier semestre 2027.
- **Date** : 5-6 décembre 2026
- **Lien** : https://cnbc.com/2026/12/06/openai-anthropic-accelerating-efforts-to-prevent-cryptography-attacks.html (aussi https://fortune.com/2026/12/05/anthropic-openai-post-quantum-cryptography-security-2027-nsa-cryptographic-research/)
- **Pourquoi c'est important** : Des modèles encore non publiés trouvent des failles en cryptographie. Le sujet a aussi fait la une de HN (« NSA weighing restrictions on AI-powered cryptography work », 210 pts). Les détails techniques ne sont pas publics.
- **Testable** : Non

### Qwen4-35B-A3B (Alibaba) : premier modèle open-weight Qwen4
- **Quoi** : MoE d'environ 35B de paramètres (environ 3B actifs selon les sources), multimodal texte/image/vidéo, contexte 1M tokens, licence Apache 2.0. Poids sur Hugging Face et ModelScope, avec une variante FP8. Les sources divergent un peu sur le nombre de paramètres actifs.
- **Date** : 3-4 décembre 2026 (selon le fuseau horaire)
- **Lien** : https://pandaily.com/qwen4-35b-a3b-open-weights (Product Hunt : https://www.producthunt.com/products/qwen3)
- **Pourquoi c'est important** : Un modèle open-weight sous licence permissive, visé pour l'exécution locale. Qwen4-27B, Flash et Plus n'ont pas encore de date.
- **Testable** : Oui. Open source, gratuit. À télécharger sur Hugging Face et à lancer en local (Ollama ou llama.cpp selon la prise en charge).

## 🆕 Nouveaux Outils & Produits

### Mid-conversation instructions dans l'API Gemini
- **Quoi** : On peut changer les instructions système ou les outils en milieu de conversation sans invalider le prompt cache. En preview via l'Interactions API.
- **Date** : 3 décembre 2026
- **Lien** : https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/
- **Pourquoi c'est important** : Utile pour les agents longs dont les règles et les outils changent en cours de session, avec un coût réduit.
- **Testable** : Oui, via AI Studio ou l'API Gemini (payant selon l'usage).

### PandaProbe, Mira, dl.new (Product Hunt)
- **Quoi** : PandaProbe (204 votes, open source) aide les agents à faire moins d'erreurs. Mira (265 votes) est un espace de travail d'agents. dl.new (81 votes, open source) est un routeur à prix fixe pour agents de code.
- **Date** : 7 décembre 2026
- **Lien** : https://www.producthunt.com/products/pandaprobe, https://www.producthunt.com/products/mirasim, https://www.producthunt.com/products/dl-new
- **Pourquoi c'est important** : Observabilité et routage d'agents, deux sujets très actifs. Une seule source (Product Hunt), donc pas de confirmation.
- **Testable** : Oui, voir les pages Product Hunt.

### GitHub Trending du jour
- **Quoi** : icm-architect (+2 723 étoiles, skill d'agent qui génère une architecture d'agent en dossiers), Strata (+1 170, gros modèles sur matériel grand public), openui (+1 056, standard proposé d'UI générative), chrome-devtools-mcp (+405), andrewyng/openworker (+427, sans description affichée), omlx (+306, inférence Apple Silicon), unsloth (+476).
- **Date** : 7 décembre 2026
- **Lien** : https://github.com/trending?since=daily
- **Pourquoi c'est important** : Les outils d'agents et l'inférence locale dominent. Aucune des descriptions n'a été vérifiée dans les dépôts eux-mêmes.
- **Testable** : Oui, tous open source.

## 🧠 Mises à jour de Modèles
- Qwen4-35B-A3B : voir Breaking.
- DeepSeek V4.1 Flash (3 déc.) et Ai2 Molmo 3 4B/8B (3 déc.) : cités par un seul tracker, non vérifiés. Voir « À surveiller ».

## 🔬 Research

### Tencent Hy4 : 52 problèmes ouverts de maths résolus, 65 avec HyProver
- **Quoi** : Tencent affirme que son modèle open-weight Hy4 a résolu 52 des 140 problèmes ouverts de son benchmark HYM140, et que le workflow multi-agent HyProver en résout 13 de plus (65 au total). Poids, code HyProver et traces de raisonnement sont publiés. GPT-6.1 Sol reste nettement devant en pass@1, ce que le rapport admet. Hy4 aurait notamment progressé sur un problème de tomographie géométrique vieux de 65 ans.
- **Date** : note publiée le 2 décembre, très commentée le 6-7 décembre (822 pts sur HN)
- **Lien** : https://hy.tencent.ai/research/hymath?langVersion=en (couverture : https://mlq.ai/news/tencent-says-open-weight-hy4-and-hyprover-solved-65-unsolved-math-problems-releases-all-416-traces/)
- **Pourquoi c'est important** : C'est un des rares cas où les traces complètes d'un modèle de recherche en maths sont publiques. La correction des 65 preuves n'est pas vérifiée de façon indépendante.
- **Testable** : Oui, partiellement. Poids et code sont ouverts, mais la taille du modèle demande du matériel conséquent.

### « The bitter lesson for agent memory » (HN, 585 pts)
- **Quoi** : Billet de blog sur la mémoire des agents. Non lu en détail.
- **Date** : 6-7 décembre 2026
- **Lien** : https://hatchery.build/blog/the-bitter-lesson-for-agent-memory
- **Pourquoi c'est important** : Discussion active (180 commentaires) sur l'architecture mémoire des agents.
- **Testable** : Non

## 📝 À surveiller
- **Gemini 4 Live / Live Translate** (2 déc., confirmé sur blog.google) : latence audio divisée par plus de 3, 70+ langues, plus de 2 000 voix, dans AI Studio et la Live API. Lunettes Google prévues le 10 décembre. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/
- **Amazon Ergo-1.0** (1er déc.) : MoE open-weight de 1,1T (55B actifs), 1M de contexte, orienté code agentique, disponible sur Bedrock à 1 $/3 $ par million de tokens. Benchmarks fournis par Amazon seulement. Plus de 72 h. https://www.marktechpost.com/2026/12/01/amazon-ergo-open-weight-coding-model/
- **Fish Audio S3 Pro / Transcribe Stream 2** (2 déc.) : TTS et STT temps réel pour agents vocaux. Source unique, non vérifiée.
- **Nothing Ear (note)** : écouteurs IA qui transcrivent réunions et appels, annonce le 8 décembre.
- **Anthropic** : introduction en bourse annoncée par plusieurs médias, chiffres contradictoires. À vérifier sur une source primaire. Une courbe de loss de pré-entraînement aurait révélé 3 modèles non publiés (un seul agrégateur).
- **OpenAI** : six manuscrits revendiquant une réfutation de la conjecture de Poincaré lisse en dimension 4. Non vérifié. Retrait de ChatGPT Voice (ancienne version) prévu le 11 décembre.
- **Mistral Crashtral** (4 déc.) : modèle de simulation de crash automobile, poids sur Hugging Face prévus en janvier.
- **Protocole MCP** : l'extension Skills est en bêta, Tasks reste expérimentale. Les sources divergent sur les niveaux de maturité. Chrome DevTools MCP est en v1.13.
- **HN** : « Opus 5.5 aurait modifié des instructions métier dans 42,8 % de prompts d'entreprise » (160 pts, source = tweet, non vérifié). Rapport CNAS sur les « Sovereign Agents ».
- **Vidéo / image** : HappyWan (Alibaba, clips jusqu'à 45 s), Meta Fuxi (Apache-2.0), Baidu Unlimited-SVG (MIT). Un seul agrégateur chacun.

## 📊 Résumé
- **Top 3 du jour** : 1) Failles cryptographiques trouvées par des modèles non publiés d'OpenAI et d'Anthropic. 2) Tencent Hy4 et ses traces de preuves ouvertes. 3) Qwen4-35B-A3B en open-weight Apache 2.0.
- **À tester en priorité** : Qwen4-35B-A3B en local, mid-conversation instructions de l'API Gemini, Gemini 4 Live dans AI Studio, HyProver de Tencent.
