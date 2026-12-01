# AI Watch — 2026-12-01 Matin

> Collecte : treg 4/4 sources (Reddit : listes vides côté collecteur), 13 recherches extended, GitHub Trending ok, 4 pages lues (CIRG : page non lisible), 4 items confirmés par une deuxième source.

## 🔥 Breaking

### Anthropic retarde son prochain modèle frontier et appelle à « ralentir la frontière »
- **Quoi** : Dario Amodei publie « We Must Pace the Frontier, Part 2 » : pretraining de la prochaine génération repoussé de novembre à janvier (≥ 6 semaines), plus de 100 ingénieurs réaffectés à la sécurité/alignement, règle interne de 14 jours d'attente avant qu'un modèle serve à concevoir le suivant, et proposition que le Congrès impose une pause avant usage d'un modèle pour construire le suivant.
- **Date** : 2026-11-30
- **Lien** : https://darioamodei.com/post/we-must-pace-the-frontier-part-2 (confirmé par Bloomberg, CyberScoop, CASRAI via recherche)
- **Pourquoi c'est important** : premier grand labo qui ralentit publiquement et demande une régulation contraignante ; pèse sur le calendrier des releases 2027.
- **Testable** : Non

### OpenAI : « People must remain in control of the future »
- **Quoi** : Altman et Brockman proposent des limites évolutives à l'intelligence des superintelligences relative aux humains, et des seuils de capacité conditionnés à des garanties de sécurité (monitorabilité d'abord). OpenAI dit avoir mis en pause l'entraînement/évaluation de ses modèles les plus capables en septembre. TechCrunch note l'absence de détails sur l'application et le rôle de l'État.
- **Date** : 2026-11-30
- **Lien** : https://openai.com/index/people-must-remain-in-control-of-the-future/ (TechCrunch : https://techcrunch.com/2026/11/30/openai-echoes-anthropics-call-to-pace-ai-minus-the-details/)
- **Pourquoi c'est important** : alignement rare des deux principaux labos sur l'idée de standards communs de capacité.
- **Testable** : Non

### Anthropic publie des résultats sur la cryptographie à réseaux (lattices) ; CIRG : pas de menace pour ML-KEM/ML-DSA
- **Quoi** : algorithme quantique quasi-polynomial contre certains problèmes de réseaux modulaires (4 papiers, formalisation Lean 4). L'évaluation initiale du CIRG conclut que le coût réel reste très supérieur aux meilleures attaques connues : pas de menace pratique pour les standards NIST, et aucune amélioration des attaques classiques. Évaluation préliminaire, non vérifiée de façon indépendante.
- **Date** : 2026-11-30 (partage préalable à des cryptographes le 16/11)
- **Lien** : https://cirg.org/statements/1/ ; papier : https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf ; HN : 394 pts
- **Pourquoi c'est important** : premier résultat cryptanalytique majeur attribué à un modèle/labo IA ; sujet très discuté (HN 536 pts sur la fuite du titre).
- **Testable** : Non (papiers et preuves Lean publics, lisibles)

## 🆕 Nouveaux Outils & Produits

### Cloudflare Clairic et Clairic-flash (open-weight)
- **Quoi** : modèles d'extraction de données structurées (texte, images, PDF) ; Clairic-flash fait 9 Md de paramètres ; poids sur Hugging Face, hébergés sur Workers AI. Cloudflare se présente comme « neolab ».
- **Date** : ~2026-11-30/12-01
- **Lien** : https://blog.cloudflare.com/open-clairic/
- **Pourquoi c'est important** : extraction typée avec scores de confiance et spans à bas coût ; évals fournies par Cloudflare uniquement (non indépendantes).
- **Testable** : Oui — Workers AI ou poids HF, open-weight.

### Mistral : Clipstral / Multimodal Embed et Managed Agents + Agents SDK en preview
- **Quoi** : petit modèle open-weight (Apache 2.0, ~1,24 Md) d'embedding image/vidéo/texte ; Managed Agents et Agents SDK en public preview. Source : newsletters, non vérifié sur le site Mistral.
- **Date** : 2026-11-30
- **Lien** : https://kellyabbott1.substack.com/p/ai-frontier-daily-2026-11-30
- **Pourquoi c'est important** : recherche multimodale open-weight légère.
- **Testable** : Oui (open-weight, à confirmer sur HF/Mistral)

### Anthropic Mythos 5.2 / Opus 5.5 / Sonnet 5.5 dans AWS GovCloud
- **Quoi** : Mythos 5.2 accessible aux équipes cyber du secteur public US vérifiées, via Bedrock GovCloud, y compris charges ITAR.
- **Date** : en front page HN le 12-01 ; date exacte non vérifiée
- **Lien** : https://claude.com/resources/articles/claude-mythos-5-2-in-aws-govcloud
- **Pourquoi c'est important** : modèle gaté étendu au secteur public.
- **Testable** : Non (accès vérifié uniquement)

### Product Hunt du jour (sélection)
- Episode (257 votes, A/B test de pages Claude/Figma), fastn (184, agents d'intégration), Superserve (107, VM pour agents longue durée), Rystic (85, simulateurs d'API pour tester des agents), Dekho UI Models (91, open source, reconnaissance d'icônes on-device), August Cyber (89, open source, recherche de bugs de sécurité). Liens sur producthunt.com/products/<nom>. Payant/freemium non vérifié.

## 🧠 Mises à jour de Modèles

- **Gemini 4 Carbon** : GA depuis le 10/11 (hors fenêtre 72 h). Le tarif d'introduction ($2/$10 par M tokens) a pris fin le 30/11 ; le tarif passe à $4/$20 selon les sources secondaires. Voir « À surveiller ».
- **Xing4.1 Preview (China Telecom)** : modèle open-weight entraîné sur 8 192 puces Huawei Ascend (source unique, agrégateur) — https://kellyabbott1.substack.com/p/ai-frontier-daily-2026-11-30
- **ByteDance Seed Audio 1.5** : génération de scènes sonores (dialogue, SFX, musique, stems), jusqu'à 6 min ; dates de lancement contradictoires selon les sources (28/10 ou 30/11), dispo CapCut/Dreamina/fal — https://seed.bytedance.com/en/blog/introducing-seed-audio-1-5-audio-creation-for-professional-production
- **Gemini Omni** (génération/édition vidéo, remplace Veo dans l'app Gemini) : source unique, non confirmé.

## 🔬 Research
- Lattice cryptography : voir Breaking.
- « Homomorphic encrypted Llama 3.1 8B at 1.7 tok/s » (Belfort Labs, HN 82 pts) : https://bel.belfortlabs.com/ — non vérifié.
- AlexNot, solveur symbolique ARC-AGI-1/2 (HN 188 pts) : https://ncase.me/alexnot-paper/AlexNot2026.pdf — non vérifié.
- « Writing a paper is no longer a signal » (Lemire) : https://lemire.me/blog/2026/11/30/writing-a-paper-is-no-longer-a-signal/

## 📝 À surveiller
- **Hausse de prix Gemini 4 Carbon** au 1er décembre : vérifier la facturation.
- **Amazon** : vente de puces Trainium à des clients externes dès fin 2027 (re:Invent) ; Meta dévoile sa 4ᵉ génération de puces MTIA ; Google ajoute une option de refus d'entraînement via l'historique Search ; la Bank of England alerte sur le financement circulaire de l'IA.
- **Rocket** (vibe coding, Inde) ferme le 31/12.
- **Skills over MCP** (beta, 24/11) ; Google impose ses serveurs MCP hébergés pour Workspace dès le 01/02/2027.
- **Microsoft MAI Cyber 2 Flash** (17/11, accès réservé aux défenseurs vérifiés) : 137 votes PH.
- GitHub Trending : Claude-BugHunter (skills de bug hunting, +1516 ★), obra/superpowers (+911), firecrawl (+794), last30days-skill (+763), autoclip (+741), CLI-Anything (+723), minimind (LLM 64M en ~2 h, +681), stitch-skills de Google (+571).
- HN : Nvdriver (pilote Linux Nvidia open source en Rust, 833 pts), « Opus 5.5 is the most condescending model » (75 pts), décès signalé du développeur de Heretic (r/LocalLLaMA, non vérifié).
- Reddit : collecteur sans résultat exploitable aujourd'hui.

## 📊 Résumé
- **Top 3 du jour** : 1) Anthropic retarde son prochain modèle et appelle à une pause réglementée ; 2) OpenAI publie ses principes de limites pour la superintelligence ; 3) résultats lattices d'Anthropic évalués par le CIRG (pas de menace pratique).
- **À tester en priorité** : Cloudflare Clairic / Clairic-flash (open-weight), Mistral Multimodal Embed (à confirmer), Rystic / Superserve pour tester des agents, `obra/superpowers` et `firecrawl` côté agents.
