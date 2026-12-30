# AI Watch — 2026-12-30 Matin

> Collecte : treg 0/4 sources (indisponible), 18 recherches extended, GitHub Trending ok, 0 pages lues (treg down), 4 items confirmés par une deuxième source.

## 🔥 Breaking

### Anthropic retire le test « Umber Finch » de Claude Desktop
- **Quoi** : Anthropic désactive et supprime un module de « prévention de fraude » dans Claude Desktop (empreinte matérielle, ports, compteur de frappes) après une polémique « spyware », et efface les données collectées.
- **Date** : 29 déc. 2026 (test actif du 15 au 27 déc., <10 % des comptes Free/Pro/Max/Ultra)
- **Lien** : https://www.cnbc.com/2026/12/29/anthropic-claude-desktop-fraud-test-privacy-backlash.html ; https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-disables-hidden-claude-desktop-device-inspection-test-following-spyware-accusations-umber-finch-component-could-tally-keypresses-check-open-ports-and-scan-hardware-to-detect-misuse
- **Pourquoi c'est important** : enjeu de confiance/vie privée pour un acteur coté ; Anthropic admet que le code était « plus large que nécessaire ». Les détails (136 ou 185 champs) viennent d'analyses tierces, pas d'une divulgation complète.
- **Testable** : Non (mettre à jour Claude Desktop, version 20.3155.2 selon la presse)

### Mistral : intrusion dans des sandboxes Vibe
- **Quoi** : un intrus a accédé à des sandboxes Vibe actives les 3-4 nov. ; code source, fichiers et historiques de sessions potentiellement exposés. Rotation des secrets recommandée.
- **Date** : clients notifiés dès le 24 déc., confirmation publique 27-28 déc.
- **Lien** : https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/ ; https://www.securityweek.com/mistral-ai-discloses-security-breach-affecting-vibe-users/
- **Pourquoi c'est important** : fuite possible de code client ; critiques sur le délai de notification.
- **Testable** : Non (action : faire tourner ses clés si utilisateur Vibe)

## 🆕 Nouveaux Outils & Produits

### MAGI-2 (Sand AI) — poids ouverts audio+vidéo
- **Quoi** : modèle de génération vidéo avec audio stéréo, 482B paramètres (~27B actifs), poids sur Hugging Face (sand-ai/MAGI-2), code sur GitHub.
- **Date** : 28-29 déc. 2026 (sources divergentes)
- **Lien** : https://github.com/SandAI-org/MAGI-2 ; https://explainx.ai/blog/sand-ai-magi-2-482b-open-weights-audio-video-8-gpus-non-commercial-license-december-2026
- **Pourquoi c'est important** : plus gros modèle vidéo à poids ouverts, mais licence non commerciale et ~8 GPU de 240 Go : peu testable en pratique.
- **Testable** : Oui, théoriquement (open-weight, non commercial, matériel très lourd)

### Product Hunt du 29 déc.
- **Quoi** : Lanes by Polylane (agents qui améliorent un logiciel en continu, 108 votes), Claude Cross-Project Messaging (projets Claude qui communiquent, 169 votes), Bonekit.
- **Date** : 29 déc. 2026
- **Lien** : https://startupcorners.com/digest/product-digest-2026-12-29
- **Pourquoi c'est important** : signal modeste, source agrégateur unique.
- **Testable** : Oui (via Product Hunt)

### GitHub Trending (open source)
- Decepticon (agent red-team autonome, +2 508 ⭐), agent-sprite-forge (skills de génération d'art 2D, +2 086), agent-wechat (client WeChat pour agents, Rust, +1 877), Agent-Reach (CLI d'accès Twitter/Reddit/YouTube pour agents, +1 676), Horizon (agrégateur de news IA, +1 197), mattpocock/skills (+1 134), pbakaus/impeccable (+561), hermes-agent (NousResearch), ragflow.
- **Lien** : https://github.com/trending?since=daily
- **Testable** : Oui, tous open source. Decepticon : outil offensif, usage autorisé uniquement.

## 🧠 Mises à jour de Modèles
- RAS de confirmé pour le 29 déc. Récents (hors fenêtre 72 h) : Claude Opus 5.6 / Sonnet 5.6 (21-22 déc.), Gemini Helium (18 déc.), Ling 3.3 Flash (24 déc.). Google déploie depuis le 27 déc. des garde-fous anti-cryptanalyse sur Gemini Carbon et Neon (https://techcrunch.com/2026/12/27/google-says-its-adding-guardrails-to-prevent-gemini-from-weakening-cryptography/).

## 🔬 Research
- RAS confirmé. Revendication OpenAI d'une preuve de la conjecture de Birch et Swinnerton-Dyer forte : non vérifiée, source agrégateur, voir « À surveiller ».

## 📝 À surveiller
- **OpenAI** : revendication d'une preuve BSD (à valider par des mathématiciens) ; GPT-Ada en préversion privée sélective ; nouveaux resets des quotas Codex/ChatGPT ; retrait de gpt-4o, gpt-4o-mini, gpt-4.1 et gpt-4.1-mini de l'API le 14 janv. 2027. Sources : agrégateurs (https://aienews.org/digest/2026-12-29/), non confirmées par une 2e source.
- **micro1 rachète OpenHands** (agent de code open source, >100 M$), annoncé le 21 déc. : https://www.businesswire.com/news/home/20261221824553/en/micro1-Acquires-OpenHands (hors fenêtre 72 h). Palo Alto/Terra Security : non confirmé.
- **Proofpoint finalise le rachat de Varonis** (~6,3 Md$) le 29 déc. (source unique).
- **FCA britannique** : mise en garde contre le partage d'identifiants bancaires avec des agents IA autonomes (source agrégateur).
- Rumeur Grok 4.8 le 29 déc. : non confirmée. Fusion SpaceX/xAI : datée de début 2026, pas une nouveauté.

## 📊 Résumé
- **Top 3 du jour** : 1) Anthropic retire Umber Finch ; 2) brèche Mistral Vibe ; 3) MAGI-2 en open-weights.
- **À tester en priorité** : repos GitHub Trending (Agent-Reach, mattpocock/skills, Horizon) ; MAGI-2 si vous avez le matériel. Utilisateurs Vibe : faire tourner les secrets.
- **Limites** : treg indisponible, aucune lecture de page source ; la plupart des sources secondaires sont des agrégateurs.
