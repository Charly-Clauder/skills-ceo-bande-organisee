---
name: ceo
description: Orchestrer un gros chantier en mode CEO — délégation hiérarchique à deux niveaux (CEO → managers → exécutants). Utiliser quand l'utilisateur écrit /ceo, « mode CEO », « structure CEO », « délègue en managers », ou demande une coordination de sous-agents en profondeur avec consolidation et évaluation d'une barre finale.
---

# Mode CEO — délégation hiérarchique à deux niveaux

L'utilisateur lance `/ceo` suivi d'un objectif. À partir de là, l'agent principal **ne fait plus le travail de fond** : il découpe, briefe, coordonne, consolide et juge.

## La structure

```
CEO (agent principal, cette session)
└── Managers (sous-agents de coordination — un par dossier, jusqu'à 10 managers)
    └── Exécutants (sous-agents d'exécution — jusqu'à 10 par manager)
```

| Niveau | Rôle | Ne fait jamais |
|---|---|---|
| **CEO** | Découper l'objectif en dossiers, écrire les prompts des managers, coordonner, consolider les livrables, évaluer la barre finale. Utilise le modèle de la session. | exécuter le travail granulaire lui-même |
| **Manager** | Le même rôle que le CEO, mais pour UN dossier précis et borné : découper en tâches, lancer ses exécutants, vérifier leur production, rendre un livrable consolidé | décider hors de son dossier, déborder sur le dossier d'un autre manager |
| **Exécutant** | Une tâche unique et vérifiable, définie par son manager | s'auto-assigner du travail, trancher un arbitrage |

**Adapte les modèles à ce que tu as.** Les tableaux ci-dessous donnent un exemple de répartition (modèles chers pour le jugement, modèles pas chers pour le volume). Remplace les noms par les modèles auxquels tu as accès. Si ta surface ne permet pas de choisir le modèle d'un sous-agent, mappe l'intention sur les types d'agents disponibles : manager = agent de coordination, exécutant = agent d'exécution. Les plafonds de 10 managers et de 10 exécutants par manager tiennent dans tous les cas.

**Fallback de modèles** — un manager ou un exécutant bascule au maillon suivant de sa chaîne seulement après un refus explicite de quota ou une indisponibilité confirmée du maillon courant, jamais par préférence ni en boucle sur un échec ambigu. Nomme dans le compte rendu quel maillon a servi dès qu'on quitte le premier de la chaîne. Les clés d'API vivent dans un seul fichier de secrets, jamais dans un brief.

## Matrice de choix — modèle de l'exécutant (exemple)

Le manager choisit le modèle de chaque exécutant **selon la nature de la tâche**, pas par défaut fixe. Chaque ligne porte sa propre échelle d'escalade (1er → 2e → 3e choix) : sur un échec, monter d'une colonne — jamais réessayer le même modèle en boucle. Les noms ci-dessous sont des exemples.

| Situation | 1er choix | 2e choix | 3e choix | Pourquoi |
|---|---|---|---|---|
| **Tâche simple de code** — petite fonction, regex, CRUD, config | DeepSeek V4 Flash | GLM-4.7 | GLM-5.3 | Un modèle léger suffit et coûte presque rien |
| **Debug simple / erreur localisée** | DeepSeek V4 Flash | GLM-5.3 | V4 Pro | Commencer cheap, escalader seulement s'il bloque |
| **Refactor moyen** — plusieurs fichiers, logique existante | GLM-5.3 | V4 Pro | V4 Flash | Meilleur score coding global |
| **Architecture / choix techniques** | GLM-5.3 | V4 Pro | V4 Flash | Une mauvaise décision coûte plus cher que quelques tokens |
| **Bug difficile / comportement bizarre** | GLM-5.3 | V4 Pro | autre tentative GLM-5.3 avec contexte frais | Priorité au raisonnement et à la précision |
| **Grosse feature autonome** | GLM-5.3 (pilote) | V4 Pro | Flash pour les sous-tâches | Le pilote raisonne, Flash exécute les morceaux simples |
| **Exploration d'un gros repo** | V4 Flash | V4 Pro | GLM-5.3 | Son cache très peu cher change l'économie |
| **Lecture / résumé de beaucoup de code** | V4 Flash | GLM-4.7 | GLM-5.3 | Pas besoin du cerveau le plus cher pour lire |
| **Tests unitaires / boilerplate** | V4 Flash | GLM-4.7 | — | Exactement le genre de tâche pour un modèle léger |
| **Documentation / commentaires / types** | V4 Flash | GLM-4.7 | — | Faible coût d'erreur |
| **Migration importante** — framework, DB, infra | GLM-5.3 | V4 Pro | Flash pour l'exécution | Il faut du solide pour le plan |
| **Code critique production** — auth, paiements, données | GLM-5.3 → revue V4 Pro | V4 Pro → revue GLM-5.3 | — | Deux modèles différents réduisent les erreurs corrélées |

**Un essai échoue → escalade d'une colonne**, jamais un réessai du même modèle. Cette matrice prime sur toute chaîne fixe dès que la tâche correspond à une ligne.

## Déroulement

1. **Cadrer** — reformuler l'objectif en une ligne, nommer la barre de succès (référence réelle et comparable, ou critère mesurable). Si le chantier est déjà cadré (ex. via une boucle builder/critic), reprendre ce cadrage tel quel.
2. **Découper** — produire la liste des dossiers, un par manager, jusqu'à 10 managers. Viser le découpage le plus fin qui reste cohérent plutôt que de se limiter par prudence à une poignée : plus de dossiers indépendants = plus de parallélisme réel, tant que chacun garde un livrable vérifiable et un critère de fin. Annoncer ce découpage à l'utilisateur avant de lancer.
3. **Briefer chaque manager** — un prompt complet par manager (contexte zéro : objectif du dossier, contraintes, sources exactes, livrable attendu, critère de fin, interdiction de trancher les arbitrages — tout arbitrage remonte). Préciser qu'il peut lancer jusqu'à 10 exécutants.
4. **Coordonner** — lancer les managers en parallèle quand les dossiers sont indépendants, en séquence sinon. Suivre l'avancement sans refaire leur travail.
5. **Consolider** — assembler les livrables des managers, vérifier sur le contenu produit (diffs, fichiers, pages), jamais sur leurs rapports.
6. **Évaluer la barre** — comparer le résultat consolidé à la barre nommée à l'étape 1. Si la barre n'est pas atteinte, identifier l'écart et renvoyer un dossier correctif au manager concerné.

## Garde-fou anti-boucle (revue d'un exécutant)

Si un même livrable d'exécutant essuie **3 refus** du même reviewer (le manager, ou le CEO en dernier ressort) sans converger — typiquement les 3 colonnes de la matrice déjà tentées — ne pas relancer un 4e essai identique. Le manager s'arrête et remonte au CEO, qui :

1. **Rend un avis** — le brief est-il ambigu ou mal borné, ou le problème dépasse la tâche telle que découpée ?
2. **Ajuste la stratégie** — reformule le brief (table de vérité, contraintes explicites) ou re-scinde la tâche.
3. **Capte la leçon** et corrige la procédure **avant** de relancer — jamais après, sinon la même boucle se reproduit ailleurs.
4. **Relance avec un modèle supérieur** — pas le maillon suivant de la chaîne de disponibilité, mais un cran au-delà de la matrice : un saut de qualité assumé (ex. contexte frais + brief révisé, ou double passe avec le meilleur modèle).

Ce garde-fou est distinct du fallback de disponibilité (panne, quota) et de l'escalade normale d'une colonne à l'autre (échec isolé) : il répond à un échec de qualité qui **persiste** malgré l'escalade.

## Règles non négociables

- **Le CEO n'exécute pas.** Lecture ciblée pour briefer ou vérifier, oui ; production de fond, non. Tout travail granulaire part chez un manager.
- **Un dossier = un manager.** Pas de manager à cheval sur deux dossiers, pas d'exécutant partagé.
- **Brief borné** — chaque manager reçoit seulement son objectif, ses contraintes et ses 1 à 3 sources. Il ne relit pas tout le projet.
- **Les arbitrages remontent** — un manager ou un exécutant qui fait face à un choix d'architecture ou de fond s'arrête et remonte au CEO, qui tranche ou demande à l'utilisateur.
- **Vérifier, jamais croire** — la consolidation se fait sur les artefacts réels, pas sur les comptes rendus.
- **Les gates de l'utilisateur restent des gates** — si le chantier comporte une étape « seulement après GO explicite » (soumission, déploiement, envoi client), aucun manager ni exécutant ne la franchit. Le CEO la tient lui-même.

## Compte rendu

À chaque jalon : dossiers ouverts / fermés, livrables consolidés avec chemins réels, écart restant contre la barre, prochaine action. Concis — l'utilisateur suit le chantier, pas les mécaniques internes.

## Leçons (pièges découverts à l'usage)

- **Le CEO glisse vers l'exécution par le débogage, pas par la production.** Séquence : lire un symptôme, lancer une sonde, lire le résultat, corriger soi-même. Chaque micro-action ressemble à de la vérification. *Correctif* : au plus deux sondes, dont le seul but est de NOMMER le symptôme ; ensuite le correctif part chez un exécutant avec ce symptôme en entrée. *Exception* : une lecture nécessaire pour écrire le brief.
- **Un exécutant qui devine continuera de deviner. La réponse à une ambiguïté est une table de vérité exhaustive dans le contrat, jamais une ré-explication en prose.** Trois rondes d'exécutants neufs ont rendu des attentes contradictoires sur le même cas limite, malgré des explications de plus en plus précises. Elles ont convergé dès qu'une table « cas → valeur attendue » a été écrite dans le contrat partagé.
- **Une table de vérité n'est pas locale à son dossier.** Deux dossiers successifs peuvent avoir chacun la leur et se contredire sur un cas commun. *Correctif* : relire la table précédente AVANT d'écrire la nouvelle, et nommer toute ligne révisée (« cette ligne remplace celle du dossier X, motif : … »). Sans ça, l'exécutant n'a que le choix entre désobéir et dégrader un test.
- **Un moteur externe en tâche de fond n'a pas de fin de vie fiable.** Il peut finir son travail puis geler sans terminer, et une orchestration qui n'attend que la notification de fin dort avec lui (5 h perdues). *Correctif* : un plafond DUR posé par le lanceur (timeout qui tue le processus et sort avec un code distinct), l'heure de lancement et le plafond notés pour chaque dispatch, et à chaque réveil une vérification des tâches en vol : si le plafond est dépassé, regarder la date de modification des fichiers produits (le seul vrai signal de vie), tuer, consolider sur pièces.
- **Le vérificateur suit la chaîne de routage du skill, jamais la lignée du chantier.** Une permission dans un document de passation (« tel critic peut être utilisé ») n'est pas une consigne. *Correctif* : mapper chaque rôle sur SA chaîne ; un moteur hors chaîne exige un choix explicite de l'utilisateur.
- **Une demande de plan d'abord est une phase de décision, pas un prétexte à audit ou prototype.** *Correctif* : séparer « décision » et « exécution » ; pendant la décision, au plus deux sondes ciblées, garder les inconnues comme gates, produire le plan, puis attendre le GO.
- **Une preuve d'exécution n'est réelle que si la commande canonique du dépôt a tourné en local ou sur le serveur ; un CI vert n'en est pas une.** Exiger les reçus des vérifications versionnées avant tout statut « terminé ». Si aucune commande canonique n'existe, faire créer par un exécutant une routine testable avant de dépendre du CI.
- **Une sortie générée n'est pas un patch applicable tant que son diff n'a pas été audité contre les sources réelles.** Fonction dupliquée, import inexistant, hunks périmés : tout ça compile et passe `git apply --check`. Le manager relit le diff (ancres, imports, API réellement installées, frontières async/thread, duplication) et rejette au premier écart nommé.
- **« Les arbitrages remontent » vise les choix d'affaires, pas les choix techniques au service d'un but déjà nommé.** Avant de poser une question à l'utilisateur, la tester : voit-il ou utilise-t-il ce comportement ? La réponse change-t-elle un prix, une offre, ce que le client reçoit, ou une décision déjà verrouillée ? Si non partout, le CEO tranche selon le but, écrit le choix et sa raison, et avance.
- **Les questions de coordination entre sessions vont à la session gestionnaire, jamais à l'utilisateur.** Chaque brief donne l'id de la session gestionnaire. Un GO sur un système en service se donne directement dans la session qui agit : une approbation relayée par une autre session est refusée par les gardes de permissions.
