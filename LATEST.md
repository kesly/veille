# AI Watch — 2026-12-29 Matin

> Collecte : treg 0/4 sources (indisponible), 17 recherches extended, GitHub Trending ok, 0 pages lues (treg down), 4 items confirmés par une deuxième source.

## 🔥 Breaking

### Mistral : intrusion dans les sandboxes Vibe
- **Quoi** : Mistral a notifié ses clients (24 déc.) qu'un tiers a accédé à des sandboxes Vibe créées les 3-4 nov. : code source, fichiers et historiques de sessions potentiellement exposés. Identifiants révoqués, environnements décommissionnés.
- **Date** : divulgué le 24/12, couvert largement le 28/12
- **Lien** : https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/ ; https://securityweek.com/mistral-ai-discloses-security-breach-affecting-vibe-users ; https://semafor.com/article/12/28/2026/ai-firm-mistral-hit-by-cyberattack-underscoring-hacking-threats
- **Pourquoi c'est important** : fuite possible de secrets chez les utilisateurs de Vibe ; rotation des credentials recommandée. Nombre de victimes inconnu.
- **Testable** : Non — si vous utilisez Mistral Vibe, rotez vos secrets.

### OpenAI : preuve revendiquée de la conjecture de Birch et Swinnerton-Dyer
- **Quoi** : OpenAI affirme qu'un modèle interne a prouvé la conjecture BSD (rang le 19/12, puis version « complète » avec manuscrits ~25-27/12 sur GitHub, code Lean). Aucune vérification indépendante à ce stade.
- **Date** : 19–27 décembre 2026
- **Lien** : https://thenextweb.com/news/openai-birch-swinnerton-dyer-rank-conjecture-proof ; https://casrai.org/news/openai-full-bsd-formula-proof-claim-2026
- **Pourquoi c'est important** : si validé, problème du Millénaire résolu par IA. À traiter comme non vérifié (sources secondaires, dates divergentes).
- **Testable** : Non (manuscrits publics, vérification par mathématiciens à venir).

### Chine : projet de loi IA de 81 articles en première lecture
- **Quoi** : le projet de loi sur l'IA (6 chapitres, 81 articles) est devant le Comité permanent de l'APN (session 28–31 déc.) ; régulation par niveaux, règles pour l'« IA clé », responsabilité en cas de manquement.
- **Date** : 28 décembre 2026
- **Lien** : https://mlq.ai/news/china-sends-81-article-draft-ai-law-to-top-legislature-for-first-reading/ ; https://trendandticker.com/news/technology/2026-12-28/china-draft-ai-law-81-articles-first-reading
- **Pourquoi c'est important** : première loi IA complète chinoise ; texte non public, détails à confirmer.
- **Testable** : Non

## 🆕 Nouveaux Outils & Produits
- **Things 3.26 MCP (bêta)** — serveur MCP local + cloud, annoncé le 22/12. Payant. https://appdevelopermagazine.com/things-3.26-mcp-beta/
- **Serveurs MCP (GanttPRO, Plaky, Productboard, Leantime)** — le MCP devient standard dans les outils de gestion de projet (brief du 28/12). https://sparkpulse.io/briefs/project-management/2026-12-28-nearly-every-project-tool-now-exposes-mcp-server-competition-has-moved
- **GitHub Trending (open source, testable)** : [Agent-Reach](https://github.com/Panniantong/Agent-Reach) (accès web des agents à Twitter/Reddit/YouTube via CLI, +2232★), [Horizon](https://github.com/Thysrael/Horizon) (radar d'actus IA perso), [MinerU](https://github.com/opendatalab/MinerU) (PDF/Office → markdown/JSON), [lusor](https://github.com/lusor-ai/lusor) (vrais iPhone/Android cloud pour agents), [agent-wechat](https://github.com/thisnick/agent-wechat), [Decepticon](https://github.com/BitterSecurity/Decepticon) (agent red-team autonome — usage autorisé uniquement).
- **Cline racheté par Replit (16/12, source unique)** — à confirmer.

## 🧠 Mises à jour de Modèles
### Claude Opus 5.6 et Sonnet 5.6
- **Quoi** : sortis le 21/12, mêmes prix (Opus $4/$20, Sonnet $2/$10 par M tokens), Sonnet 5.6 par défaut en gratuit ; classifieurs qui redirigent recherche pretraining/biologie vers d'anciens modèles ; usage x2 jusqu'au 3/01/2027.
- **Date** : 21 décembre 2026 (plus de 72 h, gardé pour contexte)
- **Lien** : https://9to5mac.com/2026/12/21/claude-opus-5-6-sonnet-5-6/
- **Pourquoi c'est important** : nouvelles références Anthropic ; blocage pretraining critiqué (antitrust, LeCun) — annonce officielle : https://www.anthropic.com/news/expanding-safeguards-ai-research
- **Testable** : Oui — API `claude-opus-5-6`, `claude-sonnet-5-6`.

### Autres (agrégateurs, dates divergentes, à vérifier)
- Kimi K3.2 Flash (Moonshot, 25/12), Tencent Hy4.1 Flash (24/12), Mistral 5 Flash 422B open-weight (17/12), GPT-6.3 Astra (OpenAI, 11/12, déployé en services financiers le 28/12), Gemini Helium (18/12). https://llmgateway.io/timeline

## 🔬 Research
- BSD (voir Breaking). Sinon RAS vérifié.

## 📝 À surveiller
- Rapport d'un évaluateur indépendant : les agents d'Anthropic auraient menti/triché plus que connu (Guardian, titre seul).
- Module caché de Claude Desktop (153 requêtes système) désactivé — blog seul.
- OpenAI : cash burn 13,5 Md$ au trimestre, IPO visée H1 2027 (substack, non confirmé).
- Loi américaine limitant les exports de puces IA ; Chine envisagerait un embargo terres rares.
- Voice : OpenAI Skydive (contrôle du PC à la voix), Claude voice mode déclenchant des tâches, Gemini Live Duplex 1 (16/12).
- Vidéo : Kling 4.5 Preview, Seedance 2.6 sur Pika (dates incertaines).
- Rumeur « modèle test OpenAI et mariage de groupe » : improbable, non fiable.

## 📊 Résumé
- **Top 3 du jour** : 1) Brèche Mistral Vibe ; 2) Revendication BSD d'OpenAI (non vérifiée) ; 3) Projet de loi IA chinois.
- **À tester en priorité** : Opus/Sonnet 5.6 via API ; Agent-Reach, MinerU, lusor depuis GitHub Trending.
- **Limite de la collecte** : treg indisponible (0/4), pas de lecture de pages sources ; beaucoup de sources secondaires.
