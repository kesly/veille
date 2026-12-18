# AI Watch — 2026-12-18 Matin

> Collecte : treg 4/4 sources (Reddit : 0 post exploitable), 15 recherches extended, GitHub Trending ok, 2 pages lues, 6 items confirmés par une deuxième source.

## 🔥 Breaking

### Mistral 5 Nano et Flash (preview, open-weight)
- **Quoi** : Nouvelle famille ouverte « NemoChonks », développée avec NVIDIA : Nano (95B, 7B actifs, tient sur un seul GPU Hopper) et Flash (422B, 24B actifs, 40,4 à l'AA Intelligence Index, annoncé au niveau des derniers DeepSeek/GLM/Qwen).
- **Date** : 2026-12-17
- **Lien** : https://mistral.ai/news/mistral-5/ (confirmé : [TechCrunch](https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/), [SiliconANGLE](https://siliconangle.com/2026/12/17/mistral-announces-nano-and-flash-the-first-two-mistral-5-ai-family-models), HN 1083 pts)
- **Pourquoi c'est important** : meilleur score open-weight hors Chine selon Artificial Analysis, avec une taille nettement plus petite que les modèles ouverts chinois. Les deux modèles sont en preview. Mistral annonce aussi 229 M€ de dette pour son calcul.
- **Testable** : Oui — API Mistral (console.mistral.ai), poids ouverts sous licence « flexible » (à vérifier avant usage commercial).

### Gemini Titanium (Google DeepMind) — modèle cyber-défense à accès restreint
- **Quoi** : Modèle frontier pour trouver, tester et corriger des failles. Accès via « Fairwind Beacon » (infrastructures critiques, gouvernements, chercheurs sécurité). Google dit avoir trouvé 140 failles Chromium inconnues.
- **Date** : 2026-12-16 (couvert le 17)
- **Lien** : https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/
- **Pourquoi c'est important** : premier modèle frontier de Google réservé aux défenseurs, avec partenaires comme CrowdStrike, Palo Alto, Zscaler. Tarif Beacon : 6 $/30 $ par M tokens. Les résultats viennent de Google ou de filiales, non vérifiés indépendamment.
- **Testable** : Non — accès sur approbation.

### Claude Conjectures (Anthropic)
- **Quoi** : Catalogue ouvert de plusieurs centaines de « conjectures » en biologie issues de dizaines de milliers de candidats générés par des agents Claude sur des données génomiques publiques, plus jusqu'à 100 M$ de subventions.
- **Date** : 2026-12-17
- **Lien** : https://www.anthropic.com/conjectures (confirmé : [Fortune](https://fortune.com/2026/12/17/anthropic-claude-ai-agents-biology-discoveries-conjectures-100-million-grants/), HN 529 pts)
- **Pourquoi c'est important** : vitrine de la science par agents à grande échelle. Anthropic précise que ce sont des affirmations non confirmées par l'expérience (4 ont des preuves préliminaires en labo). Des critiques existent côté HN.
- **Testable** : Oui — catalogue public : https://conjectures.claude.com/

## 🆕 Nouveaux Outils & Produits

### Meta Muse Realtime Voice (API)
- **Quoi** : Modèle speech-to-speech temps réel dans l'API Meta, aussi via LiveKit et Pipecat. 2 ¢/min pour la voix (raisonnement facturé à part), 11 langues en production.
- **Date** : 2026-12-17
- **Lien** : https://techcrunch.com/2026/12/17/metas-muse-wants-to-be-the-voice-of-your-app (aussi [SiliconANGLE](https://siliconangle.com/2026/12/17/meta-launches-muse-realtime-voice-speech-model), [9to5Mac](https://9to5mac.com/2026/12/17/meta-muse-realtime-voice-developers))
- **Pourquoi c'est important** : concurrent direct des API vocales d'OpenAI et Google, avec intégration Pipecat/LiveKit.
- **Testable** : Oui — payant, via Meta Model API.

### Gemini Live 1 et Gemini Live Duplex 1 (Google)
- **Quoi** : Modèles vocaux temps réel. Duplex 1 est présenté comme le premier modèle full-duplex de Google (écoute et parle simultanément, surtout anglais) ; Live 1 couvre plus de 70 langues.
- **Date** : 2026-12-17 (PH 78 votes)
- **Lien** : https://www.producthunt.com/products/google
- **Pourquoi c'est important** : le full-duplex permet des interruptions naturelles dans les agents vocaux.
- **Testable** : Oui — Google AI Studio et API.

### Quick Write et voix de Claude
- **Quoi** : Quick Write (bêta) : dictée dans n'importe quelle app depuis Claude Desktop (Mac/Windows/Linux, hors Team/Enterprise). Le mode vocal de Claude peut maintenant déclencher des tâches et rédiger des emails. Le SDK Rust d'Anthropic passe en bêta publique.
- **Date** : 2026-12-17
- **Lien** : https://www.ventureatlas.org/news/2026-12-17-claude-quick-write ; voix : https://emergent.sh/news/claude-voice-mode-triggers-tasks-drafts-emails (X/CNBC relayé par Cointelegraph)
- **Pourquoi c'est important** : rattrape OpenAI sur la voix et le contrôle du poste. Sources secondaires uniquement.
- **Testable** : Oui — app Claude Desktop (gratuit/payant selon plan).

### Meta Muse Video 2 et Muse Image 2
- **Quoi** : Vidéo avec audio synchronisé (720p, 4 à 30 s) et image (jusqu'à 4,6 Mpx), intégrées à l'agent Muse, aux apps et à l'API. Filigrane Content Seal.
- **Date** : 2026-12-16
- **Lien** : https://techcrunch.com/2026/12/16/metas-muse-can-now-make-images-and-videos-so-brace-for-holiday-ai-slop ([GIGAZINE](https://gigazine.net/gsc_news/en/20261217-muse-video-image/))
- **Pourquoi c'est important** : Meta passe à la génération vidéo longue avec audio, intégrée à ses outils pub.
- **Testable** : Oui — app Muse / Meta AI.

### Autres lancements notables
- **Perplexity for Engineering** : agent de code dans l'app Mac et en CLI, changement de modèle en cours de tâche (source unique, wpnews).
- **Cohere North Code** : plateforme de code par abonnement séparé ([BetaKit](https://betakit.com/cohere-breaks-into-ai-coding-with-new-north-code-platform)).
- **Caramel-2** : modèle vocal open source « très humain », 80 votes PH (https://www.producthunt.com/products/caramel-2-3) — non vérifié par une deuxième source.
- **Ateve** : API de recherche pour agents, moins chère qu'Exa, 388 votes PH (https://www.producthunt.com/products/ateve).
- **Plumbline** : inspecter un serveur MCP avant de le connecter, 92 votes PH (https://www.producthunt.com/products/plumbline).
- **Opensky** : clone open source de Skydive d'OpenAI, ~440 pts sur HN selon agrégateurs (non confirmé).

## 🧠 Mises à jour de Modèles
- Voir Mistral 5 et Gemini Titanium plus haut.
- **GPT-6.3 Astra (OpenAI)** : lancé le **11 décembre** (MacRumors, VentureBeat), donc hors fenêtre 72 h. Persistent mode jusqu'à 24 h, API à 8 $/40 $. Certains digests du 17 le datent à tort. Mis en « À surveiller ». Lien : https://venturebeat.com/technology/openai-launches-gpt-6-3-astra-with-native-audio-video-perception-and-24-hour-persistent-mode
- Mises à jour de frameworks (sources secondaires) : LangGraph 1.3.x, Microsoft Agent Framework Python 1.27.0, Google ADK 2.16.0, Mastra 1.89.0. Rien de structurant.

## 🔬 Research
- RAS de papier majeur confirmé. À noter : OpenAI aurait posté des manuscrits de maths générés par machine (Riemann étendue, abc…). Non vérifié, à traiter comme non établi (source secondaire).

## 📝 À surveiller
- **Replit rachèterait Cline** : une seule source (DEV Community digest). À confirmer.
- **GPT-6.3 Astra** : voir plus haut, dépasse les 72 h.
- **Procès de 4 États américains** (NM, RI, KY, NH) contre Anthropic, Google, OpenAI, Meta, etc. pour bloquer des modèles à haut risque : sources de digests, pas de pièce de procédure vérifiée.
- **Google paierait 1 Md$ à la FTC** (Gemini activé par défaut pour moins de 13 ans) : source de digest unique.
- **Anthropic** : discussions pour emprunter 17 Md$ pour des puces Nvidia (Semafor).
- **OpenAI Skydive** (contrôle du Mac par la voix/texte, 16 déc.) et ChatGPT Sheets en déploiement.
- **Mojo 1.3.0**, **Π1 (Physical Intelligence)** sur HN, **OpenCode v2.6.0** : à regarder.
- **GitHub Trending** : mattpocock/skills (+1347), shanraisshan/claude-code-best-practice (+1265), openai/plugins (+1248), BitterSecurity/Decepticon (agent offensif autonome, +1419, usage à encadrer), obra/superpowers (+571), google-gemini/gemini-skills (+265).

## 📊 Résumé
- **Top 3 du jour** : 1) Mistral 5 Nano/Flash (open-weight, preview) ; 2) Gemini Titanium (cyber gated) ; 3) Claude Conjectures + vague d'API vocales (Meta Muse Realtime Voice, Gemini Live Duplex).
- **À tester en priorité** : Mistral 5 Nano via API ; Meta Muse Realtime Voice via Pipecat/LiveKit ; Gemini Live Duplex 1 dans AI Studio ; Quick Write dans Claude Desktop ; Plumbline pour auditer des serveurs MCP.
