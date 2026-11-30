# AI Watch — 2026-11-30 Matin

> Collecte : treg 4/4 sources, 16 recherches extended, GitHub Trending ok, 2 pages lues, 4 items confirmés par une deuxième source (GLM-5.4, Google Workspace MCP, MAGI-2, rumeur cryptanalyse en tant que rumeur).

## 🔥 Breaking
RAS. Aucun item vérifié par deux sources et daté de moins de 72 h ne justifie la catégorie. La rumeur « Anthropic / cryptanalyse » est en « À surveiller » (aucune source primaire).

## 🆕 Nouveaux Outils & Produits

### Voice Cursor
- **Quoi** : outil de commande vocale de l'ordinateur (« Speak to your computer »).
- **Date** : lancement Product Hunt du 2026-11-30
- **Lien** : https://www.producthunt.com/products/voice-cursor
- **Pourquoi c'est important** : 283 votes, n°1 du jour ; la voix comme interface d'agent se généralise (Cursor, Antigravity).
- **Testable** : Oui, via la page Product Hunt (prix non vérifié ; source unique).

### Skillland
- **Quoi** : agent skills notés avant installation (open source).
- **Date** : lancement Product Hunt du 2026-11-30
- **Lien** : https://www.producthunt.com/products/skillland
- **Pourquoi c'est important** : 192 votes ; répond au risque de skills/serveurs MCP non fiables. Cohérent avec le trending GitHub (Claude-BugHunter, superpowers).
- **Testable** : Oui, via la page Product Hunt (source unique).

### Boat (sandbox VM persistantes pour agents)
- **Quoi** : un VM cloud persistant par agent (SSH, Docker), pour des agents qui tournent des heures.
- **Date** : 2026-11-29 (post X d'un investisseur, 62 likes)
- **Lien** : https://x.com/taro_f/status/2127085597885882589
- **Pourquoi c'est important** : le goulot « environnement d'exécution d'agent longue durée » attire des financements.
- **Testable** : Non vérifié (source unique).

### Munito AI
- **Quoi** : API d'inférence européenne pour modèles ouverts, privée par défaut.
- **Date** : lancement Product Hunt du 2026-11-30
- **Lien** : https://www.producthunt.com/products/munito-ai
- **Pourquoi c'est important** : alternative souveraine UE (97 votes).
- **Testable** : Oui (payant probable, source unique).

### GitHub Trending (open source)
- **Quoi** : obra/superpowers (framework de skills agentiques, ~826 étoiles/jour), HKUDS/CLI-Anything (rendre les logiciels agent-natifs par CLI, ~622), firecrawl/firecrawl (recherche/scraping pour agents, ~655), google-labs-code/stitch-skills (skills pour le MCP Stitch), elementalsouls/Claude-BugHunter (skills Claude Code pour bug hunting, ~1 221), jingyaogong/minimind (LLM 64M entraîné en ~2 h, ~353).
- **Date** : trending du 2026-11-30
- **Lien** : https://github.com/trending?since=daily
- **Pourquoi c'est important** : l'écosystème « skills » pour agents de code domine le trending.
- **Testable** : Oui, tous open source ; Claude-BugHunter est un outil offensif, à n'utiliser que sur des cibles autorisées.

## 🧠 Mises à jour de Modèles
- **Google Antigravity** : mise à jour du 27 nov (composeur flottant, mode Auto approuvant certaines éditions sûres) ; Gemini 4 Argon et 3.8 Flash retirés d'Antigravity le 30 nov. Source : https://www.gradually.ai/en/changelogs/antigravity/ (changelog tiers). Testable : Oui (Antigravity).
- **Antigravity CLI 1.5.17** : régression signalée, `agy acp --agent <custom-agent>` consomme ~4× le quota Gemini par token vs 1.5.16 (HN 618 pts). Source : https://github.com/google-antigravity/antigravity-cli/issues/1890 (page lue ; issue marquée « Done », donc probablement corrigée). Pourquoi : rester sur 1.5.16 si on utilise des sous-agents custom. Testable : Oui.
- **Ant Group LingSante-3.1-flash** : modèle médical open-weight (560B total, 25B actifs), une seule source de roundup, non confirmé.

## 🔬 Research
- **Accélération de génération de texte jusqu'à 7,5×** sans changer la sortie : https://arxiv.org/abs/2611.33896 (HN 44 pts, non vérifié en détail).
- **TrojanMaxxing** : backdoors de VLM par programmation dans l'espace des poids : https://arxiv.org/abs/2611.27425 (HN 204 pts) ; pertinent pour la chaîne d'approvisionnement des modèles ouverts.
- **« Claude and I found a dwarf planet candidate »** (HN 212 pts) : retour d'expérience, non vérifié scientifiquement : https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate
- r/MachineLearning : trois LLM ont écrit à la main tous les poids d'un réseau d'échecs sans entraînement (~3 000 Elo annoncés, 135 pts) : https://www.reddit.com/r/MachineLearning/comments/1y8ks0w/ (post seul).

## 📝 À surveiller
- **Rumeur « Anthropic / cryptanalyse théorique »** : post X d'Andrew Curran du 29 nov (HN 303 pts), lié à un atelier MIT « Lattice Frontier » des 16-17 nov dont un panel aurait été renommé. Aucune annonce Anthropic ; Coinbase (28 nov) dit ne pas voir de menace pratique immédiate. Une rumeur annexe sur RSA-2048 (Musk) est sans confirmation. À traiter comme non vérifié.
- **GLM-5.4 (Z.ai)**, 23 nov, plus de 72 h : premier « Loop Transformer » (~750B), via GLM Coding Plan, API et poids ouverts annoncés après durcissement sécurité (confirmé par Simon Willison, page lue). Product Hunt 109 votes. Thinking Machines a sorti Inkling 2 Mini (looped) le 20 nov. Reuters : GLM-5.5 prévu en novembre, pas encore sorti.
- **Qwen 4** : Qwen4-Max hébergé (16 nov, propriétaire) ; aucun poids ouvert Qwen 4 (27B) ni date ; r/LocalLLaMA « Qwat's happening? » (424 pts) reflète l'attente.
- **Google Workspace MCP** : GA le 24 nov ; les agents IA devront utiliser MCP/CLI et non l'API REST dès le 1er février 2027, facturation « Scaled » dès le 1er avril 2027. Sources : https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html
- **Sand AI MAGI-2** (24 nov) : vidéo 1080p jusqu'à 30 s avec audio, MoE 480B ; poids du flagship promis sans date (sources tierces).
- **MCP** : skills via MCP en bêta publique, Tasks et Elicitation GA (roundup unique).
- **Régulation / droit** : New York interdit pendant 5 ans les jouets à chatbot IA (https://www.governor.ny.gov/news/consumers-begin-their-holiday-shopping-season-governor-hochul-signs-five-year-ban-ai-chatbot) ; Nvidia accusée d'avoir semé des livres piratés (https://torrentfreak.com/nvidia-seeded-pirated-books-and-shared-them-with-adobe-authors-allege/) ; 974 M$ de puces Nvidia retracées vers la Chine ; OpenAI contre-attaque Apple en justice (source unique).
- **Business** : Anthropic aurait clôturé sous son prix d'IPO cette semaine ; Rocket.new fermerait (sources uniques).
- **DeepSeek** : un tracker listait « v4-pro-0813 » le 27 nov, mais c'est un build d'août ; pas de nouvelle sortie confirmée.

## 📊 Résumé
- **Top 3 du jour** : 1) rumeur cryptanalyse Anthropic (non vérifiée, à suivre) ; 2) régression de quota Antigravity CLI 1.5.17 et fin de Gemini 4 Argon/3.8 Flash ; 3) GLM-5.4 et la vague des « looped transformers », avec le blocage des poids ouverts Qwen 4 en toile de fond.
- **À tester en priorité** : Voice Cursor, Skillland, firecrawl, superpowers (skills agentiques), Antigravity (version 1.5.16 si usage de sous-agents custom).
