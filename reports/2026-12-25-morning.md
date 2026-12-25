# AI Watch — 2026-12-25 Matin

> Collecte : treg 3/4 sources (X en erreur, Reddit vide), 12 recherches extended, GitHub Trending ok, 4 pages lues, 4 items confirmés par une deuxième source.

## 🔥 Breaking

### Nvidia se déclare « frontier AI model company »
- **Quoi** : Jensen Huang (podcast No Priors, 1re interview depuis sa réintégration) annonce cinq familles de modèles ouverts : Nemotron, Cosmos, Groot, Alpamayo, BioNeMo. Nvidia ne vise pas la tête en langage, mais le frontier en IA physique, robotique, bio et conduite. Il évoque aussi de louer des puces au lieu de les vendre là où l'usage final pose question.
- **Date** : interview publiée le 22/12/2026 (HN 1100+ pts le 24/12)
- **Lien** : https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda
- **Pourquoi c'est important** : le principal fournisseur de GPU devient aussi un concurrent des labs sur les modèles ouverts, dans un contexte d'enquêtes et de scrutin du Congrès.
- **Testable** : Oui, modèles Nemotron/Cosmos déjà publiés (open-weight, Hugging Face). Les annonces du jour sont des déclarations, pas une release.

### Thinking Machines — Inkling Interaction (modèle temps réel)
- **Quoi** : modèle toujours actif (audio/vidéo) qui écoute, regarde et parle tout en lançant des tâches agentiques en parallèle (branches fusionnées dans le flux principal).
- **Date** : 17/12/2026 (HN 224 pts le 24/12)
- **Lien** : https://thinkingmachines.ai/news/inkling-interaction/
- **Pourquoi c'est important** : approche « interactivité dans le modèle » plutôt que scaffolding externe, concurrent direct des modes voix live (latence annoncée 0,55 s au 1er audio, chiffres constructeur).
- **Testable** : Oui, playground gratuit (US, 18+, sessions de 6 min) ; API sur liste d'attente. Propriétaire.

## 🆕 Nouveaux Outils & Produits
### Neutrino-2 (Fermion Research)
- **Quoi** : modèle de raisonnement 26,4B quantifié à 4,8 Go, basé sur Inkling-2-Mini, ~102 tok/s sur MacBook Air M5, contexte 131K en 6,3 Go (Fermion-KV).
- **Date** : 24/12/2026 (HN 719 pts)
- **Lien** : https://www.fermionresearch.com/research/neutrino-2/
- **Pourquoi c'est important** : raisonnement local sur laptop sans ventilateur. Chiffres issus du labo (98,8 % de la précision officielle), pas de test indépendant ; testeurs signalent des boucles et une licence commerciale restreinte.
- **Testable** : Oui, poids sur le site/HF, licence limitée.

### Product Hunt du jour
- 21st (228 votes) : apprendre son goût design à son agent de code — https://www.producthunt.com/products/21st-dev-the-npm-for-design-engineers
- n8n Werk (150) : espace open source pour agents/bots de code — https://www.producthunt.com/products/n8n-io
- Railway Express (100) : une copie de la stack cloud par agent — https://www.producthunt.com/products/railway-2
- Fastdive (108) : agent vocal qui voit l'écran du Mac — https://www.producthunt.com/products/fastdive
- ChatGPT Dot for Meetings (103) : assistant de réunion qui agit sur les prochaines étapes — https://www.producthunt.com/products/openai
- Roblox Build (83) : décrire un jeu, Roblox le construit — https://www.producthunt.com/products/roblox

### GitHub Trending (open source)
- NVIDIA/NOCA : agent computer-use (desktop/navigateur/terminal) sur machines isolées — https://github.com/NVIDIA/NOCA
- stablyai/orca : flotte de bots sur vos abonnements Claude Code/Codex — https://github.com/stablyai/orca
- pingdotgg/t3code : piloter Claude Code/Codex depuis n'importe où — https://github.com/pingdotgg/t3code
- anthropics/sandbox-runtime : sandbox OS léger fichiers/réseau sans conteneur — https://github.com/anthropics/sandbox-runtime
- alibaba/open-code-review : revue de code pipeline déterministe + agent LLM — https://github.com/alibaba/open-code-review
- google/skills, anthropics/skills, nextlevelbuilder/ui-ux-pro-max-skill : tendance « Agent Skills »
- Tous testables (open source).

## 🧠 Mises à jour de Modèles
### Mistral 5 Nano & Flash (previews open-weight)
- **Quoi** : Nano ~95B (≈7B actifs, tient sur un GPU Hopper), Flash ~422B (≈24B actifs) ; construits avec Nvidia ; licence « open-weight » modifiée MIT (non OSI). API Flash 0,21 $/M entrée, 0,60 $/M sortie.
- **Date** : 17/12/2026 (hors fenêtre 72 h, relayé par la presse du 24/12)
- **Lien** : https://mistral.ai/news/mistral-5/
- **Pourquoi c'est important** : annoncé au-dessus du précédent flagship à une fraction de la taille.
- **Testable** : Oui (Hugging Face, OpenRouter, API Mistral).

### Autres (agrégateurs, non vérifiés à la source)
- Kimi K3.2 Flash (Moonshot, 22/12), Claude Opus/Sonnet 5.6 (21/12), Mistral Voxtral 3.1 audio (21/12), Seedance 2.6 (ByteDance, dispo VideoGen 20/12), Actively AI ACT-1 (24/12, modèle ventes, claims non vérifiés).

## 🔬 Research
- RAS confirmé. Mention non vérifiée : audit METR des mécanismes de supervision d'agents chez Anthropic (rapports contradictoires), agents d'optimisation de kernels GPU (+13 à +42 % vs SGLang) — voir À surveiller.

## 📝 À surveiller
- Open source AI et Washington : coalition (Hugging Face, Mozilla, etc.) pour peser sur le Congrès — https://www.semafor.com/article/12/23/2026/open-source-ai-backers-are-organizing-for-a-washington-fight
- Codex refuse de composer de la musique originale (MIDI/notation/code) : issue GitHub, 467 pts HN — https://github.com/openai/codex/issues/70477
- Sécurité : campagne de ~10 000 faux « skills » dans un annuaire d'agents de code ; rachat de Terra Security par Palo Alto (~550 M$) — source agrégateur unique.
- Claude 5.6 et sortie JSON structurée facturée en cas d'échec : une seule source, contradictoire.
- Backdoor dans anacron amont (depuis déc. 2025) : sécurité générale, https://www.openwall.com/lists/oss-security/2026/12/24/12
- Standards agents : engagement du 7/12 OpenAI/Notion/Microsoft/NVIDIA ; registre MCP ~94 000 serveurs (chiffre non vérifié).
- Meta Muse Video 2 / Image 2 (16/12), Muse Realtime Voice (17/12, 0,02 $/min).
- Dutch court vs Meta smart glasses (hors IA pure).
- Limites de la collecte : X en erreur (champ createdUtc), Reddit sans résultat.

## 📊 Résumé
- **Top 3 du jour** : 1) Nvidia « frontier model company » ; 2) Inkling Interaction (Thinking Machines) ; 3) Neutrino-2, raisonnement 26B en 4,8 Go sur laptop.
- **À tester en priorité** : playground Inkling Interaction, Mistral 5 Nano/Flash via OpenRouter, Neutrino-2 en local, NVIDIA/NOCA et anthropics/sandbox-runtime sur GitHub.
