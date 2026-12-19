# AI Watch — 2026-12-19 Matin

> Collecte : treg 4/4 sources (Reddit vide, X quasi vide), 12 recherches extended, GitHub Trending ok, 4 pages lues, 6 items confirmés par une deuxième source.

## 🔥 Breaking

### GPT-Live-1.2 (OpenAI) — voix full-duplex avec vidéo
- **Quoi** : Nouveau modèle vocal qui écoute, parle et voit en même temps (vidéo live + partage d'écran). Défaut pour Plus/Pro/Business/Enterprise, GPT-Live-1.2 Quip pour Free/Go. Dispo dans l'API, 15 nouvelles voix ChatGPT, 10 dans l'API.
- **Date** : 2026-12-18
- **Lien** : https://openai.com/index/introducing-gpt-live-1-2/
- **Pourquoi c'est important** : Voice AI multimodale temps réel dans l'API, ce qui élargit les cas d'usage d'assistance guidée par caméra. Il alimente aussi la voix dans Codex. Les benchmarks sont ceux d'OpenAI.
- **Testable** : Oui. ChatGPT mobile (icône vidéo en mode voix) ou API. Payant. Tarif de ~0,07 $/min relevé sur un seul blog (non vérifié).

### Gemini Helium (Google)
- **Quoi** : Modèle rapide et bon marché pour code, workflows agentiques et tâches quotidiennes. Google annonce la même intelligence que Gemini Hydrogen avec plus de 40 % de tokens de sortie en moins, et jusqu'à 30 % de coût en moins sur le code live.
- **Date** : 2026-12-18
- **Lien** : https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/
- **Pourquoi c'est important** : Pression sur les prix face à OpenAI et Anthropic. Il devient le modèle par défaut du nouvel agent Gemini. Prix rapportés par la presse (non vérifiés) : 1,50 $ / 7,50 $ par million de tokens en entrée / sortie.
- **Testable** : Oui. Gemini API, Google AI Studio, app Gemini, Antigravity. Payant avec accès gratuit dans l'app.

### Muse Glimmer 1.5 (Meta) — open weights 30B
- **Quoi** : Modèle multimodal dense de 30B, poids sous Apache 2.0, taillé pour l'agentique et le code sur un GPU grand public ou un Mac. Contexte de 1M tokens.
- **Date** : ~2026-12-18
- **Lien** : https://dev.meta.ai/models/muse-glimmer
- **Pourquoi c'est important** : Meta revient sur l'open weights avec un modèle local qui, selon ses propres benchmarks, dépasse Qwen4-35B-A3B sur l'agentique et le code. Benchmarks non indépendants.
- **Testable** : Oui. Téléchargement des poids. Open source, gratuit.

### Rattle (Anthropic) — langage vérifié formellement
- **Quoi** : Langage open source (Apache 2.0), de type Rust et à types dépendants, pour prouver la correction de code jusqu'au binaire x86. Contient aussi la théorie des types AnTT et un modèle formel x86/Linux.
- **Date** : 2026-12-17
- **Lien** : https://github.com/anthropics/rattle
- **Pourquoi c'est important** : Vise la vérification du code écrit par IA. Le dépôt indique « research preview, not maintained, not accepting contributions », sans audit de sécurité. Un billet HN signale déjà trois bugs dans le parser « vérifié » (https://modulovalue.com/blog/bugs-in-a-verified-parser/).
- **Testable** : Oui, x86-64 Linux uniquement. Open source, gratuit.

## 🆕 Nouveaux Outils & Produits

### Replit rachète Cline
- **Quoi** : Replit acquiert l'agent de code open source Cline (plus de 15 M de téléchargements). Cline ferme les inscriptions et arrête ses crédits le 15/01/2027. Le prix n'est pas officiel (~110 M$ en actions, selon The Information).
- **Date** : 2026-12-16
- **Lien** : https://futurumgroup.com/insights/replit-acquires-cline-to-close-the-enterprise-deployment-gap/
- **Pourquoi c'est important** : Consolidation des agents de code. Les utilisateurs de Cline doivent migrer.
- **Testable** : Non (produit en extinction).

### Muse Video 2 / Muse Image 2 (Meta)
- **Quoi** : Génération vidéo avec audio synchronisé, clips de 4 à 30 s en 720p, via l'API Meta (~0,08 $/s). VentureBeat dit qu'il prend la première place d'un classement de préférence humaine.
- **Date** : 2026-12-16
- **Lien** : https://dev.meta.ai/models/muse-video
- **Pourquoi c'est important** : Concurrent direct de Veo, avec des clips longs en un seul prompt.
- **Testable** : Oui, via API (payant) ou OpenRouter.

### Product Hunt du jour
- Revolte 2.0 (348 votes, « software factory » toujours active) : https://www.producthunt.com/products/revolte
- Agentcall (315, agents IA qui rejoignent des réunions, 90+ langues) : https://www.producthunt.com/products/agentcall-3
- OpenQodex (222, revue de code open source avec son propre abonnement IA) : https://www.producthunt.com/products/openqodex
- B8Grid (132, contrôle de version pour agents de code en parallèle) : https://www.producthunt.com/products/b8grid

### GitHub Trending (agents / skills)
- mattpocock/skills (+1 243 étoiles/jour), obra/superpowers (+712), google-gemini/gemini-skills (+718), openai/plugins (+1 136). Les « skills » pour agents dominent.

## 🧠 Mises à jour de Modèles

### Mistral 5 Nano et Flash (previews open-weight)
- **Quoi** : Nano (~95B, ~7B actifs, tient sur un H100) et Flash (~422B, ~24B actifs), co-pré-entraînés avec Nvidia Nemotron. Flash score 40,4 à l'Artificial Analysis Index selon Mistral. Licence modifiée MIT, avec licence commerciale requise au-delà de 1 Md$ de CA.
- **Date** : 2026-12-17
- **Lien** : https://thenextweb.com/news/mistral-5-nano-flash-open-weight-nvidia
- **Pourquoi c'est important** : Gros modèles ouverts occidentaux compétitifs. Sur HN, un projet annonce 107,9 tok/s de Nano sur une RTX 3090 (https://github.com/V3sr/chonk.cpp, non vérifié).
- **Testable** : Oui. Hugging Face, open weights.

### Gemma 4 + accélérateurs LiteRT
- Inférence desktop plus rapide : https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/ (vu sur HN, 185 pts, non confirmé par une seconde source).

## 🔬 Research
- « Lies, Damned Lies, and AI Benchmarks » (Hamel Husain, 507 pts HN) : critique des benchmarks, utile vu les chiffres auto-déclarés ci-dessus. https://hamel.dev/blog/posts/benchmarks/
- Prédiction du token suivant en 0,76 ms sur un seul cœur CPU : https://arxiv.org/abs/2612.28930 (non vérifié).

## 📝 À surveiller
- Anthropic : Claude Conjectures (jusqu'à 100 M$ de subventions biologie), dictée Quick Write et mobile widgets. Sources agrégateurs uniquement.
- Rumeurs de financement et d'IPO Anthropic contradictoires entre les sources.
- OpenAI : teaser d'un nouveau modèle d'image dans ChatGPT (17/12), non confirmé.
- OpenAI GPT-6.3 Astra (audio/vidéo natif, ~11/12), plus de 72 h et non vérifié ici.
- Xmax X2.2 (édition vidéo temps réel, communiqué de presse du 18/12).
- Poursuites de procureurs généraux d'États visant l'entraînement des modèles frontier (agrégateurs, non confirmé).
- Sécurité : Redis (compromission GitHub et clé de signature) et Contabo, relevés sur HN.

## 📊 Résumé
- **Top 3 du jour** : 1) GPT-Live-1.2 (voix + vidéo full-duplex, API) ; 2) Gemini Helium (prix et efficacité) ; 3) Muse Glimmer 1.5 (Meta, open weights local) — Rattle et Mistral 5 juste derrière.
- **À tester en priorité** : Muse Glimmer 1.5 en local, Mistral 5 Nano, GPT-Live-1.2 via l'API, Helium dans AI Studio, le dépôt Rattle.
