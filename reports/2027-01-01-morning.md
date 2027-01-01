# AI Watch — 2027-01-01 Matin

> Collecte : treg 3/4 sources (X en erreur), 13 recherches extended, GitHub Trending ok, 3 pages lues, 3 items confirmés par une deuxième source.

## 🔥 Breaking

### River-1-Base (River AI) — modèle open-weight 2,66T
- **Quoi** : modèle de base MoE de 2,66T de paramètres (52,8B actifs, contexte 1M), pré-entraîné en ~60 jours par une équipe de 4 sur 2 304 GB300. Poids sur Hugging Face, licence custom (le nom « River-1 » doit être conservé dans les dérivés).
- **Date** : 2026-12-31
- **Lien** : https://river.ai/river-1-base (poids : https://huggingface.co/riverai-org/River-1-Base)
- **Pourquoi c'est important** : plus gros modèle open-weight américain annoncé, avec une efficacité d'entraînement très élevée (57 % MFU). Les comparaisons viennent de River ; des tests tiers le placent derrière Kimi K3.1 Pro et DeepSeek V4 Pro sur un test multilingue. C'est un checkpoint de base, pas un modèle de chat.
- **Testable** : Oui, open-weight (licence non standard), mais il faut un gros cluster ; console River : https://console.river.ai

### Grok 5 en bêta (SpaceX Super Intelligence, ex-xAI)
- **Quoi** : Grok 5 lancé en bêta sur demande, orienté code, ingénierie et travail de connaissance. API à 2 $/6 $ par million de tokens, 50 % de remise pendant la bêta.
- **Date** : 2026-12-31
- **Lien** : https://spacexsi.com/news/grok-5
- **Pourquoi c'est important** : score de 60 sur l'AA Intelligence Index selon les chiffres de SpaceXSI (Opus 5.6 : 65, GPT-6.3 Astra : 61). Les sources secondaires citent Artificial Analysis avec le même score de 60. Grok 5 est donc un cran sous les meilleurs modèles, et les gros scores sont sur des benchmarks internes Tesla/SpaceX.
- **Testable** : Oui, sur candidature : https://grok.com/grok-5-beta (payant)

### ChatGPT Desktop envoie du code local malgré les réglages de confidentialité
- **Quoi** : l'audit de Mooth montre que ChatGPT Desktop (macOS, 26.1218.102019) envoie jusqu'à 1 MiB de diffs Git locaux par tour via `codex_turn_diff_event`, même avec entraînement et analytics désactivés. Cela peut inclure des fichiers `.env.local` non ignorés.
- **Date** : 2026-12-31
- **Lien** : https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass
- **Pourquoi c'est important** : un ingénieur Codex a confirmé le bug sur X, selon la presse secondaire, et dit que le code n'a pas été utilisé. Je n'ai pas vérifié un correctif. La portée et la durée restent inconnues. Le CLI codex, le mode clé API et les comptes ZDR ne seraient pas touchés.
- **Testable** : Non. Mesure de prudence : ne pas ouvrir de dépôt sensible dans l'app desktop tant qu'un correctif n'est pas confirmé.

## 🆕 Nouveaux Outils & Produits
- **Firecrawl People Search** (225 votes PH) : recherche de personnes intégrée à ChatGPT et Claude. https://www.producthunt.com/products/extract-by-firecrawl
- **0security** (175 votes PH, open source) : agents IA qui trouvent et corrigent les failles. https://www.producthunt.com/products/0security
- **Unsloth Creative Studio** (165 votes PH) : génération locale d'images, vidéo et audio. https://www.producthunt.com/products/unsloth
- **Notion Custom Blocks** (148 votes PH) : outils créés dans Notion à partir d'une description. https://www.producthunt.com/products/notion
- **ActionMeshV2 (Meta)** (92 votes PH) : vidéo vers modèle 3D animé. https://www.producthunt.com/products/meta
- **Earendil** : 25 M$ de seed pour Pi, harnais open source pour modèles (une seule source trouvée, 2026-12-31). https://theaiinsider.tech/2026/12/31/earendil-secures-25m-to-build-a-business-around-open-source-ai-harness-pi/
- **GitHub Trending** (open source) : mattpocock/skills (+1 489 étoiles), agent-sprite-forge (+1 260), firecrawl/firecrawl (+1 189), MinerU (+968), bytedance/deer-flow (+376), MiniCPM-o (+213), shannon (pentest IA, +207). https://github.com/trending?since=daily
- **Qwen-Image-3.5** (Alibaba) : retouches d'image en chaîne pour pubs et photos produit ; source unique, non vérifié. https://www.aiaffairs.com/audio/2026-12-31/

## 🧠 Mises à jour de Modèles
- Claude Opus 5.6 et Sonnet 5.6 (2026-12-21, hors fenêtre de 72 h). Sur HN, plusieurs fils critiquent Opus 5.6 : vérification de licences, refus de blaguer sur Anthropic. https://www.anthropic.com/news
- Qwen-Audio-4 (Alibaba, daté du 31 déc. par un seul listing, non vérifié).
- Reste de décembre (hors fenêtre) : GPT-6.3 Astra (11 déc.), Gemini Helium (18 déc.), Mistral 5 Flash/Nano (17 déc.), Kimi K3.2 Flash (~25 déc.).

## 🔬 Research
- RAS confirmé. HN : « AI audits of scientific papers » (Science) sur les audits de papiers par IA. https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions

## 📝 À surveiller
- Conflit Anthropic/SpaceX : des ingénieurs SpaceX auraient utilisé des modèles Anthropic pour entraîner Grok. Selon un article, le différend est résolu. Les sources sont secondaires. https://www.fxleaders.com/news/2026/12/31/anthropic-stock-ends-2026-under-pressure-despite-bullish-analysts-as-spacex-dispute-raises-questions/
- Google : code Gemini copié, sans trace de vol de poids (selon la presse). Google ajoute des garde-fous anti-cryptanalyse à Gemini : https://techcrunch.com/2026/12/27/google-says-its-adding-guardrails-to-prevent-gemini-from-weakening-cryptography/
- Anthropic passe l'API Opus 5.6 à 30 jours de rétention par défaut (source : agrégateur, non confirmé). Fil HN « Ask HN: What explains Anthropic's recent string of unpopular decisions? »
- Loi américaine sur l'export de puces IA vers la Chine (effet au 1er janvier) : promulgation non confirmée.
- Voxtral 3.1 (Mistral, 21 déc.), Mistral Discovery (22 déc.), Meta Muse Network (23 déc.).

## 📊 Résumé
- **Top 3 du jour** : 1) River-1-Base, 2,66T open-weight ; 2) Grok 5 en bêta ; 3) fuite de confidentialité de ChatGPT Desktop.
- **À tester en priorité** : Unsloth Creative Studio (local), Firecrawl People Search, 0security (open source), poids de River-1-Base si vous avez les ressources.
