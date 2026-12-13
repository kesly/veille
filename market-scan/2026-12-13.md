# 🔥 Market Scan — 2026-12-13

> Collecte : treg 5/5 sources (mais les endpoints payants renvoient HTTP 402 : fiches App Store, avis, pubs Meta, `demand`, 2 recherches `keywords`, `read` et l'âge des apps), 3 tests App Store (source apple, 1 appel `keywords` de sonde au lieu des 24 prévus : le 2e appel a été refusé), 5 recherches extended, GitHub Trending ok, 0 page lue, 3 candidats creusés (sans fiche ni avis App Store).

## 📊 Résumé Exécutif
- Apps au radar : 15 · creusées : 3
- Mon pari : Pari #1 (BUILD, 7,0/10)
- Twist Lab : 3 twists testés, 1 BUILD, 2 À CREUSER, 0 ÉCARTÉS (lab incomplet, voir limites)
- ⚠️ Run dégradé : crédits treg épuisés (402). Pas de volume Google, pas d'avis App Store lus, pas de pubs Meta. Tout ce qui en dépend est marqué `non disponible`.

## 🧭 Où l'argent se déplace
Demande Google (volume, CPC, courbe) : `non disponible` (`demand` en HTTP 402). Les colonnes reposent sur le classement et les tests App Store.

| Niche (catégorie) | Mouvement | Demande | Leaders et faiblesse | Part à prendre |
|---|---|---|---|---|
| Planification de repas (food) | 27 apps entrent ou montent en 9 j : CookShelf 41→20, Tastemade 77→45, Whipp/NeatEat/mise/TapCook dans le top 7 | `non disponible` | mise 4,7★ 6 804 avis ; TapCook 4,8★ 10 086 avis, plaintes de facturation (sources web) | **oui** : 3/10 prenables, argent confirmé, FR à 8/10 prenables |
| Co-parentalité (productivity) | AppClose 46→26 en 7 j | `non disponible` | AppClose 4,7★ 39 854 avis, MAJ il y a 72 j, fin du gratuit en 2026 | **à creuser** : 9/10 prenables mais peu d'apps qui gagnent |
| Vols en points (travel) | Roame 45→29, AwardWallet 85→52 | `non disponible` | Roame environ 110 $/an | **à creuser** : sans test App Store |
| Estimation et devis (business) | HoneyBook 40→28, SimplyWise #12 | `non disponible` | SimplyWise 44 930 avis | à creuser |
| Cleaners et scanners (utilities, business) | AI Cleaner →80, Smart Printer 62→35 | `non disponible` | Marché saturé de clones | non : saturé |
| Santé et calories (health) | Slim →57, Calo 79→69, FoodPilot →100 | `non disponible` | BitePal +267 notes/j | à creuser (déjà vu) |
| Langues et accent (education) | BoldVoice →87, Praktika 50→30 | `non disponible` | Voix : exclu | non : vocal |

Vitesse des notes : BitePal (+267/j) et Gizmo (+125/j) sont les seules apps de ces niches dans le bloc. Aucune app de food n'y figure.

## 🧪 Twist Lab
Lab incomplet : le collecteur `keywords` n'a pu être lancé qu'une fois (5 recherches, 2 en 402) ; 3 recherches ont un résultat. Les autres twists ne sont pas dans les tableaux (règle : pas de test, pas de ligne). Aucune app creusée n'a de fiche lue.

**mise / TapCook (food)**

| Twist (type) | Idée | Recherche testée | Demande | Classable | Argent | Verdict | Pourquoi pas |
|---|---|---|---|---|---|---|---|
| Plainte n°1 corrigée | Planificateur à prix et période d'essai affichés avant l'écran de paiement, allergies gérées | « meal planner » (US) | ✅ 7 apps ≥ 1 000 notes | ✅ 3/10 | ✅ mise #4, TapCook #3, MealPrepPro #19, ReciMe #1 | BUILD | — |
| Nouveau marché (FR) | Même produit en français | « planificateur de repas » (FR) | ✅ 3 apps ≥ 1 000 notes | ✅ 8/10 | ❌ aucune app du top grossing | À CREUSER | Aucune app FR qui gagne ; Jow tient 49 946 avis |

**AppClose (productivity)**

| Twist (type) | Idée | Recherche testée | Demande | Classable | Argent | Verdict | Pourquoi pas |
|---|---|---|---|---|---|---|---|
| Niche plus étroite | Calendrier de garde pour gardes non standard, export fiable | « co-parenting calendar » (US) | ❌ 1 app ≥ 1 000 notes | ✅ 9/10 | ✅ AppClose #23 (gros acteur) | À CREUSER | Seule AppClose gagne, demande faible |

**Roame (travel)** : aucun twist testé (`award flights` en 402).

3 twists testés : 1 BUILD, 2 À CREUSER, 0 ÉCARTÉS

## 🎯 Quoi builder
### Pari #1 : Planificateur de repas au prix visible, allergies d'abord (déjà vu : « batch cooking sous budget » ; nouveau : mise #4 et TapCook #3 relus, 3 sources de plaintes, test « meal planner » BUILD)
- **L'idée** : familles et petits budgets, menu et liste de courses de la semaine, 29,99 $/an. Twist sur TapCook : plainte n°1 corrigée (prix et essai affichés avant l'écran de paiement, allergies saisies avant le menu).
- **Les 3 tests** : « meal planner » : Demande ✅ (7 apps ≥ 1 000 notes), Classable ✅ (3/10 prenables), Argent ✅ (mise #4, TapCook #3) → **BUILD**. Variante FR « planificateur de repas » : À CREUSER (8/10 prenables, pas d'argent).
- **Preuve d'argent** : [mise](https://apps.apple.com/us/app/mise-meal-planner/id6777471316) (top 7 food, environ 400 k$/mois estimé par tiers) et [TapCook](https://apps.apple.com/us/app/tapcook-budget-meal-plans/id6769601354) (#3-#4, 45 à 90 k$/mois estimé).
- **Le trou** : plaintes de charges surprises, paywall caché, allergies ignorées (sources web : [Citron](https://www.citronapp.co/en/guides/tapcook-review-alternative), 58,3 % d'avis négatifs sur 204 avis écrits TapCook selon un agrégateur). Avis App Store non lus (402), part exacte des 1-2★ non calculée.
- **Pièges** : aucune marque dans le nom ; « mise » et « TapCook » à éviter. Apple : abonnement avec prix et essai visibles (règle 3.1.2) ; pas de conseils médicaux sur les allergies, seulement un filtre. Données : recettes à générer ou à licencier, vérifier les droits. Marques : aucune dans les recherches testées.
- **Fiche App Store** : nom « Menu Semaine & Courses » (24) ; sous-titre « Repas, allergies, prix clair » (24) ; mots-clés : `meal planner,grocery list,budget,allergy,family,weekly menu,recipes,prep,shopping,diet` (inférés, seule « meal planner » testée).
- **Pourquoi Kyle** : dev full-stack avec SaaS à abonnement et accès au marché francophone sans concurrent à fort revenu.
- **MVP** : génération du menu selon budget et allergies ; liste de courses ; paywall transparent. 4 à 5 semaines.
- **Argent** : paywall après la saisie des allergies et la preview du menu, 29,99 $/an, essai 3 jours rappelé par notification.
- **Acquisition** : vidéos TikTok de menus à 50 $ ; accroche : « Le prix avant l'essai, toujours ».
- **Test en 48 h** : landing + vidéo ; go si 5 % d'inscriptions sur 300 visites, stop sinon.

### Pari #2 : Calendrier de garde pour gardes non standard, export fiable (nouveau)
- **L'idée** : parents séparés, calendrier de garde + export PDF, 29,99 $/an. Twist sur AppClose : niche plus étroite (gardes non standard).
- **Les 3 tests** : « co-parenting calendar » : Demande ❌ (1 app ≥ 1 000 notes), Classable ✅ (9/10), Argent ✅ (AppClose #23) → **À CREUSER**.
- **Preuve d'argent** : [AppClose](https://apps.apple.com/us/app/appclose/id1019290876) (#23-#26 productivity, 8,99 $/mois) ; [OurFamilyWizard](https://apps.apple.com/us/app/ourfamilywizard-co-parent-app/id497405393) (#31 productivity, 110 à 300 $/an par parent selon sources web).
- **Le trou** : crashes 33,7 %, prix 25,4 %, calendrier inadapté 16,6 % (agrégat web de 969 avis, [ParentingPath](https://www.parentingpath.net/blog/best-co-parenting-apps-2026)) ; avis App Store non lus.
- **Pièges** : données de familles et de mineurs (RGPD, COPPA si enfants ajoutés) ; usage en justice, ne pas promettre de valeur légale. Marques : aucune. Licences : aucune.
- **Fiche App Store** : nom « Garde Alternée Planning » (24) ; sous-titre « Calendrier et export PDF » (23) ; mots-clés : `co-parenting,custody,schedule,calendar,divorce,parent,shared,pickup,export` (partiellement testés).
- **Pourquoi Kyle** : calendrier + messagerie + PDF sont du SaaS classique.
- **MVP** : calendrier de garde récurrent ; journal horodaté ; export PDF. 5 à 6 semaines.
- **Argent** : paywall à l'export PDF, 29,99 $/an.
- **Acquisition** : SEO et Reddit r/coparenting ; accroche : « L'export qui ne plante pas ».
- **Test en 48 h** : post Reddit + landing ; go si 30 inscriptions à une liste d'attente.

### Pari #3 : aucun valable ce run
Les 4 pistes restantes (vols en points, devis, calories, langues) n'ont pas de test `keywords` abouti (HTTP 402 ou refus d'un second appel) : pas de pari sans test. 

**Mon pari : #1 — Planificateur de repas au prix visible** : seul pari BUILD, avec deux apps qui encaissent dans le top 7 food. Kyle décide.

## 🧮 Scorecard des paris
| # | Pari | 📊20% | ⚙️15% | ⏱️15% | 🏟️15% | 💰20% | 🧑‍💻15% | Score | Verdict | 3 traits |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Planificateur de repas, prix visible | 7 | 7 | 7 | 6 | 7 | 8 | 7,0 | BUILD | 2 |
| 2 | Calendrier de garde non standard | 4 | 6 | 6 | 6 | 4 | 7 | 5,4 | À CREUSER | 2 |

Scores d'estimation, sans volume Google : honnêtement, Market Size et Revenue Potential sont peu étayés.

## 💰 Unit Economics — Pari #1 : Planificateur de repas
Tout est `estimation`, aucune source financière directe. Comparables : mise (environ 400 k$/mois) et TapCook (45 à 90 k$/mois), estimations de tiers.

| Indicateur | Valeur estimée |
|---|---|
| ARR visé à 12 mois | 60 k$ (2 000 abonnés à 30 $/an, base optimiste) |
| ARPU | 30 $/an |
| Users payants | 2 000 à 3 000 |
| CAC | 8 à 15 $ (TikTok organique et pubs) |
| LTV | 40 $ (rétention 16 mois) |
| LTV/CAC | 3 à 5 |
| Payback | 3 à 6 mois |
| Burn | environ 1 k$/mois (API LLM, pubs) |
| Runway | illimité si financé sur salaire de Kyle |
| Rev/Employee | 60 k$ (1 personne) |
| Rule of 40 | non applicable à ce stade |

Verdict santé : 🟡 (marché prouvé, mais données de revenu non vérifiées et rétention des apps de repas inconnue).

## 🔭 Radar — 15 apps
| App | Signal | Âge | Ce qu'elle vend | Piste |
|---|---|---|---|---|
| [mise](https://apps.apple.com/us/app/mise-meal-planner/id6777471316) | food #7 (#4 le 12-04), 6 804 avis | 185 j | Planificateur de repas par abonnement | Plaintes de facturation, pas de FR |
| [TapCook](https://apps.apple.com/us/app/tapcook-budget-meal-plans/id6769601354) | food #4, 10 086 avis | 148 j | Menus petit budget, 29,99 $/an ou 9,99 $/mois | Allergies, ZIP US seulement |
| [NeatEat](https://apps.apple.com/us/app/neateat-recipes-meal-planner/id6783742855) | food #5, 1 888 avis | n/d | Recettes et planning | Peu d'avis, jeune |
| [Whipp](https://apps.apple.com/us/app/whipp-meal-planner-recipes/id6778126199) | food #6, 1 681 avis | n/d | Planning de repas | Batch cooking déjà vu |
| [AppClose](https://apps.apple.com/us/app/appclose/id1019290876) | productivity #26 (46→26) | 3 861 j | Calendrier, messagerie et dépenses de co-parents, 8,99 $/mois | Fin du gratuit en 2026, 9/10 recherches prenables |
| [Roame](https://milesopedia.com/en/reviews/products/roame/) | travel #29 (45→29) | n/d | Recherche de vols en points, environ 110 $/an | Pas de version FR |
| [Going](https://apps.apple.com/us/app/going-find-flight-deals/id6443738607) | travel #10, 7 034 avis | n/d | Alertes de vols pas chers | Concurrent de Roame |
| [Airclub](https://apps.apple.com/us/app/airclub-flight-deals/id6740247064) | travel #6, 19 312 avis | n/d | Offres de vols par abonnement | — |
| [Invoice Maker](https://apps.apple.com/us/app/invoice-maker-estimate-app/id1314873764) | business #14, 37 303 avis | n/d | Factures et devis | Déjà proposé en FR |
| [SimplyWise](https://apps.apple.com/us/app/simplywise-cost-estimator/id6670619664) | business #12, 44 930 avis | n/d | Devis de travaux | — |
| [BitePal](https://apps.apple.com/us/app/bitepal-food-calorie-tracker/id6479529917) | health #16, +267 notes/j | n/d | Compteur de calories par photo | Déjà vu |
| [MacroFactor](https://apps.apple.com/us/app/macrofactor-macro-tracker/id1553503471) | health #11, 25 279 avis | n/d | Suivi de macros adaptatif | — |
| [Camtro](https://apps.apple.com/us/app/camtro/id6745863842) | utilities #10, +240 notes/j | n/d | Utilitaire vidéo | Non creusé |
| [Gizmo: AI Tutor](https://apps.apple.com/us/app/gizmo-ai-tutor/id1610516671) | education #28, +125 notes/j | n/d | Révision par cartes IA | — |
| [Speak](https://apps.apple.com/us/app/speak-language-learning/id1286609883) | education #12, 69 105 avis | n/d | Tuteur de langue vocal | Voix : écarté |

Catégories : food, productivity, travel, business, health, utilities, education (7). Revenus déclarés : voir « Apps qui font du cash » (7 lignes). Vocales : 1 (Speak).

## 💸 Apps qui font du cash
**Revenus déclarés** (déclaré, non vérifié)
- Sanskar (Bangalore) : 30+ apps, plus de 1 M$ cumulés, 2026-12-11, [Starter Story](https://x.com/starter_story/status/2131448206265655680)
- Simon Turkovic : une app à plus de 50 k$/mois, Facebook + hard paywall, 2026-12-08, [post](https://x.com/simon_turkovic/status/2130332563155640470)
- zackbuilds_ : 3 apps, environ 117 k$ sur 28 jours (selon le fondateur), 2026-12-10, [post](https://x.com/zackbuilds_/status/2131080276503666759)
- tsuzukit : 3 527 $ en novembre (App Store 2 500 $, AdMob 767 $), 2026-12-08, [post](https://x.com/tsuzuki817/status/2130094617475658005)
- ericcosulea : app de gratitude, 1 000 $ de revenu et 150 $ MRR après 67 jours, 2026-12-12, [post](https://x.com/ericcosulea/status/2131720129272754347)
- GabrielNolo : 530 $ MRR, plafonné à 1 000-1 200 $/mois, 2026-12-10, [post](https://x.com/GabrielNolo/status/2131127193480692120)
- mise (estimation tierce, pas un post du fondateur) : environ 400 k$/mois selon [TrendApps](https://trendapps.dev/app/ios/6777471316/), `estimation`

**App Store US, moins de 100k avis (rang ≠ revenu)**
- #3-#7 food_and_drink : Localize, [TapCook](https://apps.apple.com/us/app/tapcook-budget-meal-plans/id6769601354) (10 086 avis), [NeatEat](https://apps.apple.com/us/app/neateat-recipes-meal-planner/id6783742855) (1 888), [Whipp](https://apps.apple.com/us/app/whipp-meal-planner-recipes/id6778126199) (1 681), [mise](https://apps.apple.com/us/app/mise-meal-planner/id6777471316) (6 804) : planificateurs de repas sous abonnement.
- #26 productivity [AppClose](https://apps.apple.com/us/app/appclose/id1019290876) (39 854 avis, 46→26) : calendrier et messagerie de co-parents.
- #29 travel [Roame](https://milesopedia.com/en/reviews/products/roame/) (3 997 avis, 45→29) : recherche de vols en points.
- #12 business [SimplyWise](https://apps.apple.com/us/app/simplywise-cost-estimator/id6670619664) (44 930 avis) : devis de chantier.
- #11 health [MacroFactor](https://apps.apple.com/us/app/macrofactor-macro-tracker/id1553503471) (25 279 avis) : suivi de macros.

**Jeunes apps qui gagnent déjà** (dates issues du test `meal planner`, source apple)
- [TapCook](https://apps.apple.com/us/app/tapcook-budget-meal-plans/id6769601354) : sortie 2026-07-17 (148 j), top grossing #3 food.
- [mise](https://apps.apple.com/us/app/mise-meal-planner/id6777471316) : sortie 2026-06-10 (185 j), #4-#7 food.
- NeatEat, Whipp, VibeShort (#98 all), Beside (#98 productivity) : âge non vérifié (402).
- Places à prendre (leaders sans MAJ > 180 j) : aucune confirmée dans cette collecte.

## 🔬 App creusée #1 : mise / TapCook (planification de repas)
1. **Identification** : [mise](https://apps.apple.com/us/app/mise-meal-planner/id6777471316) (sortie 2026-06-10, éditeur Tegs Labs Ltd, société UK créée en février 2026) et [TapCook](https://apps.apple.com/us/app/tapcook-budget-meal-plans/id6769601354) (sortie 2026-07-17). Food & drink, gratuit avec abonnement. Fondateur de mise : non identifié.
2. **Valeur** : un menu de la semaine et la liste de courses sans y penser. TapCook cible le petit budget ; mise vend un « sous-chef IA ». Prix TapCook : 29,99 $/an ou 9,99 $/mois ([Citron](https://www.citronapp.co/en/guides/tapcook-review-alternative)). Revenus estimés par des tiers : mise environ 400 k$/mois, TapCook 45 à 90 k$/mois ([TrendApps](https://trendapps.dev/app/ios/6777471316/), [ScreensDesign](https://screensdesign.com/apps/tapcook-budget-meal-plans/)), `estimation`.
3. **Les 3 décisions** : onboarding avec semaine floutée derrière « Stop overspending on groceries » ; paywall immédiat avec « No Payment Due Now » ; retour par la liste de courses hebdomadaire (`estimation`, vu via sources tierces, pas via la fiche).
4. **3 traits** : émotion pour une action ✅ (économiser sur les courses) ; résultat en quelques secondes ✅ (menu généré) ; distribution intégrée ❌ (aucun partage identifié).
5. **Ce qui manque** : `avis non consultés` (fiche en 402). Sources web : plaintes sur les charges surprises, le paywall caché, les allergies non gérées ; une source agrégée donne 58,3 % d'avis négatifs sur 204 avis écrits US pour TapCook, avec la citation « charged for the entire amount on the 4th day of a 7-day trial ». TapCook n'accepte que le code postal US.
6. **Acquisition** : `pubs Meta non trouvées` (402). Le nom « TapCook » vient de « make what you scroll » : acquisition par vidéos de recettes, `estimation`.
7. **Stack** : `non disponible` ; React Native ou natif iOS + backend de recettes et LLM, `estimation`.
8. **Réplication** : complexité 4/10. Niche : 3/10 prenables sur « meal planner » (PrepUp 0 avis, Meal Planner & Weekly Menu), et en France 8/10 prenables sur « planificateur de repas » (Jow 49 946 avis est le seul gros). Angle Kyle : planificateur en français avec prix annuel affiché avant le paywall. Dev : 4 à 5 semaines.

## 🔬 App creusée #2 : AppClose (co-parentalité)
1. **Identification** : [AppClose](https://apps.apple.com/us/app/appclose/id1019290876), sortie 2016-05-17, productivity, 39 854 avis 4,7★, top grossing #23 le 12-11, montée 46→26 en 7 j. Fondateurs : non identifiés.
2. **Valeur** : calendrier de garde, messagerie et dépenses entre parents séparés. Gratuit pendant 10 ans, abonnement unique de 8,99 $/mois dans l'app depuis le 1er janvier 2026 ([FinanceAidaily](https://financeaidaily.com/blog/ourfamilywizard-vs-appclose-vs-cent-2026/)). OurFamilyWizard : 110 à 300 $/an par parent ; TalkingParents : 7 à 32 $/mois.
3. **Les 3 décisions** : fin du gratuit comme levier de conversion (`estimation` de l'effet) ; paywall à l'ouverture des fonctions de dépenses et d'export ; retour par le calendrier partagé que l'autre parent doit aussi utiliser.
4. **3 traits** : émotion ✅ (conflit, besoin de preuve) ; résultat en quelques secondes ❌ ; distribution intégrée ✅ (l'autre parent doit installer l'app).
5. **Ce qui manque** : `avis non consultés` (fiche en 402). Source web ([ParentingPath](https://www.parentingpath.net/blog/best-co-parenting-apps-2026), 969 avis, agrégat tiers) : crashes 33,7 %, prix 25,4 %, calendrier mal adapté aux gardes non standard 16,6 %. Dernière MAJ d'AppClose il y a 72 j.
6. **Acquisition** : `pubs Meta non trouvées`. Canaux : SEO « co-parenting app », recommandation par avocats, `estimation`.
7. **Stack** : `non disponible` ; calendrier, messagerie horodatée, export PDF.
8. **Réplication** : complexité 5/10. Test « co-parenting calendar » : 9/10 prenables mais une seule app gagne (AppClose) et la demande ❌ (1 app à plus de 1 000 avis). Régulation légère (usage judiciaire). Angle : gardes non standard, export fiable, en français (garde alternée). Dev : 6 semaines.

## 🔬 App creusée #3 : Roame (vols en points)
1. **Identification** : [Roame](https://milesopedia.com/en/reviews/products/roame/), recherche de vols en points et miles, app iOS top grossing travel #29 (45→29 en 9 j, 3 997 avis, 4,8★). Fondateurs et date : non vérifiés.
2. **Valeur** : trouver les places « award » les moins chères sur plusieurs programmes. Gratuit en base ; plan payant environ 110 $/an (109,99 $), niveaux à 299,99 $ et un plan entreprise à 3 499,99 $/an ; revenus aussi par commissions de réservation ([AwardWallet](https://awardwallet.com/travel/roame-travel-review/), [Flightpoints](https://flightpoints.com/blogs/is-roame-legit-review-pricing-features/)).
3. **Les 3 décisions** : recherche gratuite d'abord puis paywall sur les filtres avancés (`estimation`) ; émotion de l'économie (vol en business pour peu de points) ; retour par les alertes.
4. **3 traits** : émotion ✅ ; résultat en quelques secondes ✅ ; distribution ❌ (bouche-à-oreille des blogs de voyage, pas intégré).
5. **Ce qui manque** : `avis non consultés`. Aucune plainte chiffrée trouvée.
6. **Acquisition** : `pubs Meta non trouvées`. Canal principal : blogs de voyage et codes promo via médias partenaires.
7. **Stack** : scraping des programmes de fidélité, `estimation`. Dépend de données de compagnies, fragile.
8. **Réplication** : complexité 8/10 (accès aux données). Pas de test `keywords` abouti (« award flights » en 402). Angle francophone (Flying Blue, miles européens) possible mais non testé. Dev : plus de 3 mois. Preuve d'argent moyenne.

## 📈 Tendances Émergentes
**Accroches publicitaires** : `non disponible` (pubs Meta en 402). Seule accroche relevée : « Stop overspending on groceries » (écran d'onboarding TapCook, [Citron](https://www.citronapp.co/en/guides/tapcook-review-alternative)).

**Autres signaux**
- Les planificateurs de repas jeunes (moins de 7 mois) occupent 4 places du top 7 food : l'argent arrive vite sur des apps à 2 000-10 000 avis.
- Le gratuit se ferme : AppClose et TalkingParents ont supprimé leur offre gratuite en 2026, d'où des avis négatifs et une place pour un concurrent au prix visible.
- Hard paywall + Facebook décrit par [Simon Turkovic](https://x.com/simon_turkovic/status/2130332563155640470) (50 k$/mois, déclaré) ; le 72 h non confirmé a échoué pour [RyanWolo](https://x.com/RyanWolo/status/2131415408507027853) (0 $ MRR).
- GitHub Trending (semaine) : moteurs d'inférence locaux ([magnitude](https://github.com/magnitudedev/magnitude)), agents (LangBot, openworker), orchestrateurs (orca). Rien de directement monétisable en app grand public.
- Hacker News : GPT-6.3 Astra (1 720 pts), preuves mathématiques d'OpenAI ; grands groupes, exclus.
