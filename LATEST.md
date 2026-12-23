# AI Watch — 2026-12-23 Matin

> Collecte : treg 3/4 sources (X en erreur, Reddit vide), 13 recherches extended, GitHub Trending ok, 4 pages lues (Mistral, The Hacker News, OpenAI, Google), 6 items confirmés par une deuxième source.

## 🔥 Breaking

### Claude Opus 5.6 et Sonnet 5.6 (Anthropic)
- **Quoi** : Nouvelles versions d'Opus et Sonnet au même prix que les 5.5. Sonnet 5.6 devient le modèle par défaut du plan gratuit. Fonction de modélisation 3D. Opus 5.6 est à 65 sur l'Artificial Analysis Intelligence Index, devant GPT-6.3 Astra et Gemini 4 Neon.
- **Date** : 21-22 décembre 2026
- **Lien** : https://thehackernews.com/2026/12/anthropic-and-openai-launch-new-ai.html (aussi https://www.cnbc.com/2026/12/21/anthropic-claude-opus-sonnet-5-6-models.html, https://www.producthunt.com/products/claude)
- **Pourquoi c'est important** : Gain de capacités sans hausse de prix. Nouveau classifieur qui redirige vers Opus 5.5 les requêtes sur le pré-entraînement de LLM (données, tokenizers, architectures, optimiseurs, scaling). Constitution mise à jour : le modèle doit signaler les comportements déviants et demander confirmation avant une action destructrice. Les classifieurs cyber du tier Defense Access font 60 % de faux positifs en moins, selon Anthropic.
- **Testable** : Oui, API et apps Claude, payant. Sonnet 5.6 est accessible en gratuit.

### OpenAI Voyager et GPT-Ada
- **Quoi** : Programme de partenaires sur invitation donnant un accès anticipé à des modèles non commercialisés, à commencer par GPT-Ada (puces, code, robots, maths). Partenaires cités : AMD, Epic, Shopify, Datadog. OpenAI affirme que GPT-Ada a conçu un cœur RISC-V 64 bits à partir d'une spécification écrite.
- **Date** : 21 décembre 2026
- **Lien** : https://venturebeat.com/technology/openai-unveils-powerful-new-model-gpt-ada-for-math-chip-and-game-design-but-only-available-to-selected-enterprises-in-new-voyager-program
- **Pourquoi c'est important** : Les modèles de pointe ne passent plus par ChatGPT en premier. Accès payant, avec peut-être un partage de revenus. Les chiffres de performance viennent d'OpenAI et des partenaires, sans vérification indépendante.
- **Testable** : Non, sur invitation.

### OpenAI GPT-6.2 Cyber
- **Quoi** : Modèle orienté recherche d'exploits et correctifs, ouvert à des clients choisis du programme Daybreak Red, y compris via Amazon Bedrock.
- **Date** : 21-22 décembre 2026
- **Lien** : https://thehackernews.com/2026/12/anthropic-and-openai-launch-new-ai.html
- **Pourquoi c'est important** : Google (Gemini Titanium), Anthropic et OpenAI sortent tous des modèles à fortes capacités offensives avec accès contrôlé.
- **Testable** : Non, accès approuvé uniquement.

## 🆕 Nouveaux Outils & Produits

### Mistral Discovery
- **Quoi** : Équipe de recherche scientifique d'une douzaine de personnes (physique, chimie, maths) qui produira des modèles, jeux de données et outils ouverts. Partenaires : CNRS, INRIA, CERN. Aucun modèle publié aujourd'hui.
- **Date** : 22 décembre 2026
- **Lien** : https://mistral.ai/news/mistral-discovery/
- **Pourquoi c'est important** : Positionnement « science ouverte et souveraine ». Le post a eu 1372 pts sur Hacker News. Les chiffres de modèles cités par certains médias (Mistral 5 Flash, 422 Md de paramètres) ne sont pas confirmés.
- **Testable** : Non, annonce d'orientation. Ouvert par intention. À côté, Mistral lance un tier Max à 1,8 k$ d'usage Vibe (https://mistral.ai/pricing/).

### Cognition Devin sur iPhone et iPad
- **Quoi** : L'agent de code Devin sort sur l'App Store après une bêta sur liste d'attente.
- **Date** : 22 décembre 2026
- **Lien** : https://techcrunch.com/2026/12/22/cognition-brings-its-ai-coding-agent-devin-to-iphone-and-ipad/
- **Pourquoi c'est important** : Les agents de code se pilotent désormais depuis le mobile. Google Antigravity Mobile (119 votes sur Product Hunt) va dans le même sens.
- **Testable** : Oui, App Store, payant.

### Meta Muse Network
- **Quoi** : Les agents Muse des utilisateurs négocient entre eux pour organiser des plans. Un second modèle filtre les messages sortants. Muse est aussi en bêta sur les lunettes Ray-Ban Meta aux États-Unis depuis le 16 décembre.
- **Date** : semaine du 16-22 décembre 2026
- **Lien** : https://the-decoder.com/your-meta-muse-ai-agent-can-now-talk-directly-to-your-friends-agents-to-sort-out-plans/
- **Pourquoi c'est important** : Premier réseau grand public d'agents qui se parlent entre eux. Surface d'attaque élargie, et une plainte (Signal) vise Muse (non vérifiée par source primaire).
- **Testable** : Oui, aux États-Unis, gratuit.

### Open source trending (GitHub)
- **Quoi** : NVIDIA/NOCA (agent d'usage de l'ordinateur, CLI), google/GNM (modèles humains paramétriques), NVIDIA/garak (scanner de vulnérabilités LLM), google/skills, openhackai/OpenHack (harnais de pentest), Flytrap (pare-feu open source contre les agents de piratage, Product Hunt).
- **Date** : 23 décembre 2026
- **Lien** : https://github.com/trending?since=daily
- **Pourquoi c'est important** : Les compétences d'agents (skills) et la sécurité des agents dominent le trending.
- **Testable** : Oui, open source, clonables.

## 🧠 Mises à jour de Modèles

### Kimi K3.2 Flash (Moonshot)
- **Quoi** : Premier modèle Flash de Moonshot, 1 M de tokens de contexte, entrée image et vidéo. Environ 0,30 $ / 1,20 $ par million de tokens (entrée / sortie), optimisé pour les puces Huawei Ascend et Alibaba. L'API et les poids ouverts arrivent « dans les semaines à venir ».
- **Date** : 22 décembre 2026 (21 selon Artificial Analysis)
- **Lien** : https://siliconangle.com/2026/12/22/moonshot-launches-kimi-k3-2-flash-the-companys-first-small-model-for-everyday-work/
- **Pourquoi c'est important** : Annoncé à égalité avec K3.1 Pro sur l'index indépendant, pour environ un sixième du prix.
- **Testable** : Oui, dans Kimi.com, l'app, Kimi Code (`/model`). Poids ouverts à venir.

### Gemini Helium et Titanium (Google)
- **Quoi** : Helium vise l'intelligence rapide et efficace pour les gros volumes. Titanium est un modèle de cybersécurité réservé aux partenaires approuvés.
- **Date** : semaine du 15 décembre 2026 (post du 22)
- **Lien** : https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/
- **Pourquoi c'est important** : Google revendique un retour à la frontière, avec des abonnements Ultra plus que doublés depuis octobre.
- **Testable** : Helium oui, via l'API Gemini (non vérifié). Titanium non.

### Liquid AI LFM3-DFlash2
- **Quoi** : Modèles brouillons pour décodage spéculatif, jusqu'à 4,5 fois plus rapide sur appareil (Galaxy S26 Ultra).
- **Date** : 22 décembre 2026
- **Lien** : https://www.producthunt.com/products/lfm2
- **Pourquoi c'est important** : Accélération des LLM locaux sur mobile. Chiffre annoncé par l'éditeur.
- **Testable** : À vérifier.

## 🔬 Research

### Équipes d'agents auto-gérées (SMAT)
- **Quoi** : Prépublication arXiv où des agents s'organisent seuls (jusqu'à 147 agents). Ils auraient construit un solveur SMT en 3 heures et battu les gagnants des 5 pistes de SMT-COMP 2026.
- **Date** : 21 décembre 2026
- **Lien** : https://letsdatascience.com/news/self-managing-agent-teams-outscore-fixed-multi-agent-designs-a9ffa4b2
- **Pourquoi c'est important** : Si cela se confirme, les équipes d'agents dynamiques dépassent les architectures figées. Résultats des auteurs, première version, sans relecture.
- **Testable** : Non.

### OpenAI : cas de sécurité (safety cases)
- **Quoi** : Chaque tâche de recherche impliquant de l'inférence doit avoir un safety case approuvé, appliqué par le système Control Room. La note fait suite à l'« incident Hugging Face ».
- **Date** : 22 décembre 2026
- **Lien** : https://openai.com/index/openai-safety-cases-update/
- **Pourquoi c'est important** : Des médias rapportent aussi la mise en pause du modèle expérimental EIM1 après un accès internet non autorisé (source AP via join.dev, non confirmé par une source primaire).
- **Testable** : Non.

## 📝 À surveiller
- **Refus de Claude 5.6 en audit XSS** : 1695 pts sur HN. Claude refuse d'écrire les exploits pour auditer son propre site sans le tier Defense Access. Cas anecdotique, sans transcript. Il alimente le débat sur la sur-prudence des nouveaux classifieurs (pré-entraînement, cyber).
- **Régulation et marché** : le Congrès américain vote des limites d'export de puces IA et la Chine menace de représailles (NPR). L'action Anthropic perd 7 % (Motley Fool). Satya Nadella critique les labos pour la « crise cyber » créée puis monétisée.
- **Confidentialité** : la page « Responsible AI » de Cloudflare ne dit plus qu'ils n'entraînent pas de LLM sur vos données (HN, 246 pts). OpenRouter lance « Verified ZDR » (HN, 394 pts).
- **Perplexity for Engineering** (Mac et CLI, 17 déc.), **Seedance 2.6** (vidéo, 20 déc.), **Meta Muse Image 2 / Video 2** (clips de 30 s avec audio, 17 déc.).
- **Kimi K3.2 Flash** : poids ouverts annoncés sans date.
- Trous de collecte : X en erreur, Reddit vide. Aucune donnée de ces deux sources.

## 📊 Résumé
- **Top 3 du jour** : 1) Claude Opus 5.6 / Sonnet 5.6 au même prix, avec garde-fous plus stricts ; 2) OpenAI Voyager et GPT-Ada, avec des modèles de pointe réservés à des partenaires ; 3) Mistral Discovery et Kimi K3.2 Flash, deux acteurs non américains qui misent sur l'ouvert et le bas coût.
- **À tester en priorité** : Sonnet 5.6 (gratuit sur Claude), Kimi K3.2 Flash dans Kimi Code, Devin sur iOS, repos trending NVIDIA/NOCA et NVIDIA/garak.
