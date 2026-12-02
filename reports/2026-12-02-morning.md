# AI Watch — 2026-12-02 Matin

> Collecte : treg 4/4 sources (Reddit renvoyé vide), 12 recherches extended, GitHub Trending ok, 1 page lue, 6 items confirmés par une deuxième source.

## 🔥 Breaking

### Amazon Ergo (modèle open-weights)
- **Quoi** : Premier modèle open-weights d'Amazon : MoE texte 1,1T de paramètres (55B actifs), contexte 1M tokens, orienté agents et code.
- **Date** : 2026-12-01 (AWS re:Invent)
- **Lien** : https://www.aboutamazon.com/amazon-ergo — https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/
- **Pourquoi c'est important** : N°1 des modèles open-weights américains sur les benchmarks code d'Amazon (DeepSWE 74,2 %, derrière Kimi K3.1 Pro à 77,9 %). Licence commerciale, $1/$3 par M tokens sur Bedrock. Benchmarks auto-déclarés.
- **Testable** : Oui — poids sur Hugging Face (open-weights, licence Amazon), Bedrock (payant), Kiro.

### Anthropic : articles sur la crypto post-quantique
- **Quoi** : Quatre articles théoriques sur la cryptographie à réseaux (lattice) : des modèles Claude non publiés ont trouvé une attaque asymptotique, impraticable pour ML-KEM et ML-DSA aujourd'hui.
- **Date** : 2026-12-01
- **Lien** : https://www.cnbc.com/2026/12/01/anthropic-ai-math-security-shortcut.html
- **Pourquoi c'est important** : Calme les rumeurs de cassage de RSA-2048. Dario Amodei a aussi annoncé un report d'au moins six semaines du pretraining du prochain modèle (novembre vers janvier), avec plus de 100 techniciens réaffectés à l'alignement et à la sécurité (digests, source secondaire).
- **Testable** : Non.

### OpenAI : GPT-6.2 Cyber et texte « People must remain in control of the future »
- **Quoi** : Nouveau modèle cyber, 25 M$ de crédits AWS pour la cybersécurité, et un texte Altman/Brockman proposant des plafonds de capacité progressifs, sans seuils ni autorité d'application.
- **Date** : 2026-12-01
- **Lien** : https://www.ababnews.com/en/news/4c3d4082-ca66-474c-ac03-2851390c8a53
- **Pourquoi c'est important** : Signal politique et rapprochement OpenAI/AWS. Source secondaire uniquement pour le nom exact du modèle (une autre source dit « GPT-6 Cyber »).
- **Testable** : Non confirmé.

## 🆕 Nouveaux Outils & Produits

### Claude sur site (AWS) et Claude Managed Agents pour Bedrock
- **Quoi** : Claude exécutable dans les datacenters des entreprises ; agents gérés Claude sur Bedrock.
- **Date** : 2026-12-01
- **Lien** : https://tech.yahoo.com/ai/claude/articles/aws-making-anthropic-claude-available-140000600.html
- **Pourquoi c'est important** : Ouvre Claude aux secteurs réglementés. Payant, entreprise.
- **Testable** : Non (entreprise).

### Claude pour Apple Watch
- **Quoi** : Première app Claude watchOS avec mode vocal et changement de modèle.
- **Date** : 2026-12-01
- **Lien** : https://9to5mac.com/2026/12/01/anthropic-just-released-the-first-claude-app-for-apple-watch
- **Pourquoi c'est important** : Interface vocale au poignet. Nécessite la dernière app iPhone.
- **Testable** : Oui (App Store).

### Product Hunt du jour
- **Quoi** : Obvious (316 votes, « software factory »), One (273, couche de confiance pour agents), RELAI Agent Eval Loop (165, open source, évaluation d'agents de code), Orthogonal (104, marché de données pour agents).
- **Date** : 2026-12-02
- **Lien** : https://www.producthunt.com/products/obvious
- **Pourquoi c'est important** : Tendance nette sur l'outillage d'agents (évaluation, mémoire partagée, confiance). Non vérifié par seconde source.
- **Testable** : Oui (voir les pages PH).

### Trending GitHub (open source)
- **Quoi** : obra/superpowers (framework de skills agents), HKUDS/CLI-Anything, firecrawl/firecrawl, jingyaogong/minimind (LLM 64M entraîné en 2 h), zhouxiaoka/autoclip, mvanhorn/last30days-skill.
- **Date** : 2026-12-02
- **Lien** : https://github.com/trending?since=daily
- **Pourquoi c'est important** : Les skills pour agents de code dominent. Tous open source.
- **Testable** : Oui (git clone).

## 🧠 Mises à jour de Modèles

### Google DeepMind CellGemma
- **Quoi** : Modèle ouvert (~4,5B, base Gemma 4 E4B) qui prédit la réponse génique des cellules à un médicament ; Apache 2.0, tourne sur un seul GPU.
- **Date** : 2026-12-01
- **Lien** : https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/
- **Pourquoi c'est important** : Preuve de concept en labo sur des cellules de cancer de la thyroïde (CAR T). Chiffres auto-déclarés.
- **Testable** : Oui — Hugging Face, Colab, AI Studio. Gratuit.

### Mistral Clipstral (Multimodal Embed)
- **Quoi** : Embeddings ouverts images/vidéo/texte, ~1,2B, Apache 2.0, espace partagé de 1 024 dimensions.
- **Date** : 2026-11-30 / 12-01 (selon les sources)
- **Lien** : https://thenextweb.com/news/mistral-clipstral-multimodal-embedding
- **Pourquoi c'est important** : Retrieval multimodal local, annoncé meilleur que 14 encodeurs ouverts (test Mistral). Accès API contradictoire selon les sources.
- **Testable** : Oui (Hugging Face).

### Nvidia Nemotron 4 (annonce) et Nemotron 3.5 Decision
- **Quoi** : Famille annoncée au GTC Washington ; Super prévu début 2027 (5x plus de tokens/s que Nemotron 3 Super), aucun détail sur taille ou licence. Nemotron 3.5 Decision (8B, routage) attendu mi-décembre.
- **Date** : 2026-12-01
- **Lien** : https://www.constellationr.com/insights/news/nvidia-launches-nemotron-4-family
- **Pourquoi c'est important** : Positionnement « modèles ouverts = actif stratégique US ». Rien de téléchargeable maintenant.
- **Testable** : Non (pas avant mi-décembre).

### Xiaomi-Lens-0
- **Quoi** : Modèle ouvert 4B qui pointe des objets au pixel près (139 votes PH).
- **Date** : 2026-12-02
- **Lien** : https://www.producthunt.com/products/xiaomi-lens-0
- **Pourquoi c'est important** : Petit modèle de grounding visuel. Source unique, non confirmé.
- **Testable** : Probablement (voir la page).

## 🔬 Research
RAS (hors les articles crypto d'Anthropic ci-dessus).

## 📝 À surveiller
- Rumeurs : Gemini 4 Helium « cette semaine », Grok 4.8 — non confirmés (agrégateur TestingCatalog).
- OpenAI retire les modes vocaux Standard/Advanced de ChatGPT le 11 décembre ; GPT-Live devient la voix par défaut.
- Poursuite de parents contre Google pour retirer Gemini des produits éducatifs ; contre-poursuite d'OpenAI contre Apple (une seule source).
- Voice : Microsoft retire MAI-Voice-2 le 31 décembre (remplacé par MAI-Voice-2.1-Flash).
- Billet Simon Willison : illustrations générées par code plutôt que par modèles d'image (28 nov) — https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/
- HN : comparaison du cache de prompt Claude (5 min) vs GPT (30 min) — https://www.requesty.ai/blog/claude-5-minute-prompt-cache
- Aucune sortie fiable trouvée cette nuit en image/vidéo, voix ou outil de code.

## 📊 Résumé
- **Top 3 du jour** : 1) Amazon Ergo open-weights 1,1T ; 2) Anthropic : papiers crypto post-quantique et report du pretraining ; 3) CellGemma (Google, Apache 2.0).
- **À tester en priorité** : Ergo (Hugging Face/Bedrock), CellGemma (Colab), Clipstral (Hugging Face), skills trending (obra/superpowers).
