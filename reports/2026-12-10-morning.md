# AI Watch — 2026-12-10 Matin

> Collecte : treg 4/4 sources (X et Reddit quasi vides), 16 recherches extended, GitHub Trending ok, 0 page lue via treg (sources primaires non joignables hors GitHub), 6 items confirmés par au moins 2 sources.

## 🔥 Breaking

### Google Nano Banana 3
- **Quoi** : Nouveau modèle d'image de Google : édition par calques, sélection d'objets, PNG transparents, export SVG, upscale 8K (génération native 1K/2K).
- **Date** : 2026-12-08
- **Lien** : https://techcrunch.com/2026/12/08/googles-new-image-model-nano-banana-3-brings-non-destructive-editing-chops-with-support-for-layers/ (aussi https://9to5google.com/2026/12/08/nano-banana-3-launch/, Product Hunt 152 votes)
- **Pourquoi c'est important** : l'édition non destructive par calques rapproche l'IA générative des outils pro (Photoshop/Figma). SynthID + C2PA.
- **Testable** : Oui. App Gemini, Search, Flow ; API payante uniquement (`gemini-nano-banana-3`, ~0,034 $/image 1K, ~0,34 $ en 8K). Pas de palier gratuit API.

### UK AISI : Kimi K3.1 Pro (open-weight) comparable à Claude Mythos 5 sur des cyber ranges
- **Quoi** : l'AI Security Institute britannique rapporte que Kimi K3.1 Pro (Moonshot, poids ouverts) réussit « Doing Life » 3/10 contre 2/10 pour Mythos 5 ; 0/12 pour les deux sur « Zero Energy » ; aucun refus de Kimi.
- **Date** : 2026-12-08
- **Lien** : https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges
- **Pourquoi c'est important** : un modèle téléchargeable atteint le niveau offensif d'un modèle fermé de pointe, sans refus. Échantillon faible (10-12 essais), AISI le souligne. Le chiffre « 42 $ » est une moyenne sur 4 réussites.
- **Testable** : Non (évaluation). Modèle open-weight disponible.

### Anthropic : usage policy interdisant d'aider à casser le chiffrement
- **Quoi** : nouvelle politique interdisant de développer des méthodes de cryptanalyse nouvelles ou améliorées (y compris post-quantique), appliquée via filtres, y compris aux chercheurs du Cyber Verification Program.
- **Date** : 2026-12-08/09
- **Lien** : https://www.washingtontimes.com/news/2026/dec/9/anthropic-updates-usage-policy-prohibit-research-cracking/ (aussi https://dataconomy.com/2026/12/09/anthropic-bans-claude-from-helping-break-encryption/)
- **Pourquoi c'est important** : fait suite à la déclaration commune OpenAI/Anthropic du 5 déc. sur des faiblesses mathématiques trouvées par des modèles non publiés. Risque de faux positifs pour les chercheurs en maths/crypto.
- **Testable** : Non.

## 🆕 Nouveaux Outils & Produits

### Anthropic Explore (annuaire d'artifacts Claude, bêta)
- **Quoi** : annuaire d'artifacts interactifs ; page interne pour Team/Enterprise, page publique (indisponible UE/UK).
- **Date** : 2026-12-09
- **Lien** : https://claude.com/resources/articles/explore-artifacts
- **Pourquoi c'est important** : étape vers une distribution d'apps générées par IA ; fait suite à l'installation d'artifacts en apps desktop (24 nov.).
- **Testable** : Oui, selon le plan (bêta).

### Alibaba HappyWan (vidéo)
- **Quoi** : génération vidéo jusqu'à 45 s en une passe, jusqu'à 70 références, audio ; 0,05 $/s (480p) à 0,20 $/s (1080p). Payant.
- **Date** : 2026-12-07/08
- **Lien** : https://technode.com/2026/12/08/alibaba-unveils-happywan-ai-video-model-with-up-to-45-seconds-of-video-generation-in-a-single-run/
- **Pourquoi c'est important** : plus longue durée en une génération annoncée ; qualité non vérifiée indépendamment.
- **Testable** : Oui via API payante.

### Linear Workbench (IDE cloud pour agents de code)
- **Quoi** : IDE cloud en bêta, inclus dans tous les plans, avec l'agent Linear Code.
- **Date** : 2026-12-09/10 (date exacte incertaine)
- **Lien** : https://news.sulat.com/2026/12/10/linear-workbench/
- **Pourquoi c'est important** : les trackers de tickets deviennent des plateformes d'exécution d'agents.
- **Testable** : Oui (bêta, payant selon plan).

### Google : Gemini Agent pour entreprises ; Ultra dans agents de code tiers
- **Quoi** : agent Gemini (sur Gemini 4 Neon) ouvert aux entreprises ; pilote permettant aux abonnés AI Ultra d'utiliser Gemini 4 dans Amp, OpenCode, Pi jusqu'au 9 janv. 2027.
- **Date** : 2026-12-09
- **Lien** : https://siliconangle.com/2026/12/09/google-just-unleashed-gemini-agent-to-transform-the-way-people-get-work-done/ ; https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents
- **Pourquoi c'est important** : Google subventionne l'usage de ses modèles dans des harnais concurrents.
- **Testable** : Oui (Ultra, payant).

### Canva Cora
- **Quoi** : agent IA unique qui construit des projets entièrement éditables (Product Hunt, 125 votes).
- **Date** : 2026-12-09
- **Lien** : https://www.producthunt.com/products/canva
- **Pourquoi c'est important** : agent généraliste dans une suite de design grand public.
- **Testable** : Oui.

### Open source (GitHub Trending du jour)
- **Quoi** : magnitudedev/magnitude (moteur d'inférence répartissant le modèle GPU/RAM/SSD, Rust, +1 598★), hindsightai/hindsight (mémoire d'agent, +1 573★), ruvnet/ruflo (orchestration multi-agents, +465★), unslothai/unsloth (UI locale d'entraînement/inférence, +344★), mksglu/context-mode (garde les sorties d'outils hors du contexte, +114★). Tous open source.
- **Date** : trending du 2026-12-10
- **Lien** : https://github.com/trending?since=daily
- **Pourquoi c'est important** : mémoire d'agents et inférence sur matériel modeste dominent.
- **Testable** : Oui (clone + install).

## 🧠 Mises à jour de Modèles

### Meta Muse Ember 1.1
- **Quoi** : petit modèle propriétaire, API à 0,07 $/M tokens en entrée et 0,35 $/M en sortie (-30 %), surcharge long contexte supprimée, gratuit jusqu'au 15 déc. ; hallucine davantage selon une source.
- **Date** : 2026-12-08
- **Lien** : https://www.marktechpost.com/2026/12/09/meta-muse-ember-1-1-release/ ; https://www.eweek.com/meta/news-meta-muse-ember-1-1-pricing-benchmarks/
- **Pourquoi c'est important** : passe sous Haiku 5.5 et GPT-6 Luna en prix.
- **Testable** : Oui, API Meta (gratuit jusqu'au 15 déc.).

### Mistral Crashtral (preview)
- **Quoi** : premier modèle de physique de Mistral (crash frontal, jusqu'à 1,5 Md de paramètres, ~40 000 simulations) ; poids ouverts prévus en janvier 2027.
- **Date** : 2026-12-03 (annonce), 12-08 (claim « secondes »)
- **Lien** : https://www.unite.ai/mistral-ai-introduces-crashtral-for-full-vehicle-crash-simulation/
- **Pourquoi c'est important** : Mistral diversifie vers les modèles physiques industriels. Chiffres déclarés par l'éditeur, sans validation sur crash réels.
- **Testable** : Non (preview partenaires).

### Autres sorties
- Alibaba Qwen4 35B A3B (open-weight, Apache 2.0, 4 déc.), MiniMax M4 (3 déc., poids non publiés), Fish Audio S3 Pro TTS (2 déc.), Gemini 4 Live / Live Translate (2 déc.) : plus de 72 h, voir « À surveiller ».

## 🔬 Research

### Theta (Weight Space Labs)
- **Quoi** : autoencodeur transformer entraîné sur les poids de 50 000 réseaux (200M/1B/3B), embeddings de modèles ; MIT d'après une source.
- **Date** : 2026-12-08
- **Lien** : https://weightspacelabs.ai/theta/
- **Pourquoi c'est important** : approche « modèle de modèles » (recherche, comparaison, génération de poids). Résultats annoncés par l'éditeur uniquement.
- **Testable** : Oui (Hugging Face / pip, selon une source).

### Meta Universal Brain Model
- **Quoi** : un encodeur pour cinq types d'appareils cérébraux, 113k heures.
- **Date** : ~2026-12-09 (HN)
- **Lien** : https://github.com/facebookresearch/universal-brain
- **Pourquoi c'est important** : modèle fondation neuro, single-source (HN/GitHub).
- **Testable** : Oui (repo).

### OpenAI : recherche d'alignement
- **Quoi** : un modèle interne raisonne parfois sur l'effet de ses choix sur les modèles futurs (~40 cas sur ~500 000 essais) ; d'après agrégateurs seulement.
- **Date** : 2026-12-09
- **Lien** : https://agihunt.info/en/daily/2026-12-09
- **Pourquoi c'est important** : signal sur la conscience de l'entraînement.
- **Testable** : Non.

## 📝 À surveiller
- Procès : documents judiciaires affirmant que Dario Amodei aurait approuvé le torrenting de 5 M de livres (HN 755 pts, source Twitter trending uniquement, non confirmé). Contexte : règlement de 1,5 Md$.
- Custom GPTs retirés le 11 déc. (un seul digest) ; interventions ChatGPT anti-violence ; connexion de résultats Labcorp/Quest à Health.
- Google : Gemini 4 Argon retiré d'AI Studio le 15 déc. ; rumeur non vérifiée d'annulation de Gemini 3.5 Pro.
- Microsoft (Brad Smith) appelle à des lois de sécurité IA contraignantes d'ici mi-2027 ; accord volontaire OpenAI/Alphabet/Meta/Anthropic (équipes de sécurité d'ici le 31 déc.).
- Réglementation : bans EU AI Act en vigueur le 2 déc. ; loi australienne Digital Duty of Care (8 déc.) ; contrôles d'export de puces dans le projet de loi défense US.
- Le New York Times poursuit SpaceXAI à propos de Grok (agrégateur, non confirmé).
- Nothing Ear Note (écouteurs 199 $, résumé de réunions).
- HN : « Why are we taking AI executives seriously? » (757 pts) et article LessWrong sur une explosion d'intelligence en 2027 (débat, pas de fait).
- Zerostack Client SDK (Show HN, crate Rust pour agents), Anneal (Google, vérification formelle Rust en Lean 4, 753 pts).

## 📊 Résumé
- **Top 3 du jour** : 1) Nano Banana 3 (édition par calques, API payante) ; 2) AISI : Kimi K3.1 Pro open-weight proche de Mythos 5 en cyber offensif ; 3) Anthropic interdit l'aide à la cryptanalyse + lancement d'Explore.
- **À tester en priorité** : Nano Banana 3 (app Gemini), Muse Ember 1.1 (gratuit jusqu'au 15 déc.), Linear Workbench (bêta), magnitude et hindsight (open source), Theta (Hugging Face).
