## Session B: exercices orientés recherche


[Retour à la page principale](./)

Cette session suit la seconde partie du séminaire : on y retrouve les **trois outils** (mémoire paramétrique, RAG, agent), les **quatre problèmes bibliographiques** (citation canonique, bibliographie de base, bibliographie projet, dialogue exploratoire) et la logique **générer & vérifier** venue des mathématiques. La rédaction de projets et d'articles vient ensuite.

| | Mémoire paramétrique | RAG | Agent |
|---|---|---|---|
| Exemples | chatGPT/Claude/Mistral *sans* recherche web | consensus, scopus.ai, elicit, perplexity, NotebookLM | modes *Deep Research*, **opencode**, Gemini CLI |
| Risque principal | **invention** (longue traîne) | **mauvais ciblage** de la requête | rapport trop lisse, réserves ignorées |
| Exercices | B.1.a, B.1.b, B.2.a | B.1.c, B.2.e | B.1.d, B.2.b–d, B.3.d |

<BR>

### Mise en place : un agent dans le terminal avec opencode (installation préliminaire)

Les exercices marqués **[agent]** utilisent [opencode](https://opencode.ai/), un agent open source qui sait **interroger le web, lire et écrire des fichiers, exécuter du code** et enchaîner ces actions. Les prompts fonctionnent aussi (à quelques détails près) avec Gemini CLI ou Claude Code.

<div class="ex-box">
Installation et lancement (macOS / Linux / WSL) :
<pre>
curl -fsSL https://opencode.ai/install | bash
mkdir atelier-biblio && cd atelier-biblio     # TOUJOURS travailler dans un dossier dédié
opencode                                       # interface interactive
</pre>

Installation et lancement (Windows, via PowerShell et npm) :
<pre>
winget install OpenJS.NodeJS.LTS      # installe Node.js + npm, puis FERMER et ROUVRIR PowerShell
node -v ; npm -v                      # vérifier que les deux commandes répondent
npm install -g opencode-ai            # installe opencode (pas besoin de droits administrateur)
mkdir atelier-biblio ; cd atelier-biblio
opencode
</pre>
<ul>
<li>Sans <tt>winget</tt> : télécharger l'installeur <i>LTS</i> sur <a href="https://nodejs.org/">nodejs.org</a>.</li>
<li>Message « <i>l'exécution de scripts est désactivée sur ce système</i> » (sur <tt>npm.ps1</tt> ou <tt>opencode.ps1</tt>) : taper <tt>Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned</tt>, accepter, puis relancer PowerShell.</li>
<li><tt>opencode</tt> n'est pas reconnu : rouvrir le terminal; sinon vérifier que le dossier donné par <tt>npm config get prefix</tt> est bien dans le PATH.</li>
<li>Utiliser de préférence <i>Windows Terminal</i> (meilleur affichage de l'interface). Mise à jour : <tt>npm install -g opencode-ai@latest</tt>.</li>
<li>Dans PowerShell (5.1), enchaîner les commandes avec <tt>;</tt> et non <tt>&&</tt>.</li>
</ul>

Ensuite, quel que soit le système :
<ul>
<li>Dans l'interface, taper <tt>/models</tt> et choisir un modèle dont le nom se termine par <tt>-free</tt> (gratuit, sans compte). La liste change régulièrement : <tt>opencode models</tt> l'affiche.</li>
<li>L'agent demande une autorisation avant d'écrire un fichier, de lancer une commande ou d'aller sur le web : <b>lisez ce qu'il propose avant d'accepter</b>.</li>
<li>Mode non interactif (pratique pour comparer des modèles) :<BR>
<tt>opencode run --auto -m opencode/big-pickle "votre consigne"</tt><BR>
(<tt>--auto</tt> accepte toutes les actions : à réserver à un dossier vide.)</li>
</ul>

➡️ <b>Confidentialité</b> : les échanges avec les modèles gratuits peuvent être conservés et réutilisés par le fournisseur. Pas de projet non publié, pas de données personnelles. Pour les agents publics, l'API <a href="https://albert.sites.beta.gouv.fr/">Albert</a> (Etalab) peut être branchée sur opencode (voir l'encadré en fin de page).<BR>
➡️ Pour la recherche bibliographique, on fait interroger à l'agent des <b>bases bibliographiques</b> (outil <tt>webfetch</tt>) plutôt qu'un moteur généraliste :
<ul>
<li>Crossref : <tt>https://api.crossref.org/works?query.bibliographic=...&rows=5</tt></li>
<li>OpenAlex : <tt>https://api.openalex.org/works?search=...&per-page=10</tt></li>
<li>arXiv : <tt>https://export.arxiv.org/api/query?search_query=all:...&max_results=10</tt></li>
</ul>
</div>


## B.1. Bibliographie : trois outils, trois profils de risque

Pour un LLM qui répond *de mémoire*, une référence est un fait **précis et rare** (titre, auteurs, année, revue, DOI). La qualité dépend alors de la **fréquence** de ce fait dans le corpus d'apprentissage. Avec un RAG, les références viennent de documents retrouvés : l'enjeu se déplace vers la **requête**. Un agent, enfin, relance ses requêtes et peut **vérifier**... à condition qu'on lui demande.

### 1.a Mémoire paramétrique : la fréquence fait la vérité

<div class="ex-box">
Désactiver la recherche web du chatbot (ou utiliser un modèle sans accès web), puis :
<ul>
<li> Je voudrais une bibliographie sur la technique CRISPR-Cas9 [ou un sujet <b>très classique</b> de votre domaine : LASSO, bootstrap, modèles mixtes...]</li>
<li> Même demande sur un sujet <b>de niche</b> que vous connaissez bien (un sous-problème de votre thèse, une méthode récente, un organisme peu étudié...)</li>
</ul>

➡️ Vérifier chaque référence (Google Scholar, DOI). Comparer le taux de références correctes entre les deux sujets.<BR>
➡️ Si >90% sont bonnes sur le sujet classique, que faut-il en conclure? Et sur la niche?<BR>
➡️ Repère : en 2023, 55% de références inventées pour GPT-3.5, 18% pour GPT-4 (Walters & Wilder, <i>Sci. Rep.</i> 2023). <b>La bibliographie est, par nature, dans la longue traîne.</b>
</div>

### 1.b L'effet miroir : trop beau pour être vrai

Un LLM maximise la vraisemblance : quand il invente, **tout concorde** (thème, auteurs, revue, dates). Le titre inventé est souvent une simple traduction de la requête.

<div class="ex-box">
Construire une requête qui croise 3 ou 4 concepts précis, par exemple :
<ul>
<li> Je cherche des références bibliogaphiques sur la sélection de variables par LASSO pour des séries temporelles de comptages en écologie. Peux tu me donner 10 références?</li>
<li> [Votre version : méthode + type de données + domaine d'application + contrainte]</li>
</ul>

➡️ Repérer les références dont le titre reprend <b>mot pour mot</b> les termes de la requête. Les vérifier en priorité.<BR>
➡️ Règle pratique : <b>plus c'est parfait, plus il faut vérifier</b>.<BR>
➡️ Conserver ces références dans un fichier <tt>refs.txt</tt> : elles serviront à l'exercice 1.d.
</div>

### 1.c RAG : des sources réelles... mais un ciblage parfois fragile

Outils : [consensus](https://consensus.app/) (compte gmail), [scopus.ai](https://www.elsevier.com/products/scopus/scopus-ai), [elicit](https://elicit.com/), [scispace](https://scispace.com/), perplexity, ou chatGPT/Claude avec recherche web activée.

<div class="ex-box">
Poser la <b>même question</b> avec <b>trois vocabulaires différents</b> pour un même concept :
<ul>
<li> modèles mixtes / modèles multiniveaux / modèles hiérarchiques / modèles à effets aléatoires</li>
<li> prédiction conforme / <i>distribution-free predictive inference</i></li>
<li> régression parcimonieuse / <i>compressed sensing</i> / sélection de variables</li>
<li> [Un concept de votre domaine qui a plusieurs noms selon les communautés]</li>
</ul>

➡️ Combien de références sont communes aux trois listes? Les résultats viennent-ils d'une seule communauté?<BR>
➡️ Distinguer deux propriétés : (1) l'outil trouve-t-il les <b>bons articles</b> Cherche-t-il dans les bonnes revues? (2) extrait-il les <b>bonnes informations</b> de ces articles? On a régulièrement la seconde sans la première.<BR>
➡️ La plupart des échecs du RAG sont des échecs de <b>recherche</b>, pas de génération. On isole l'extraction en 2.e (corpus choisi à la main, format NotebookLM), et on y reviendra dans la <a href="partiedoc">partie C</a>.
</div>

### 1.d [agent] Vérifier une bibliographie avec un agent

L'agent ne se contente pas de générer : il interroge des bases, compare et peut signaler ce qu'il n'a **pas** trouvé.

<div class="ex-box">
Dans votre dossier de travail, placer le fichier <tt>refs.txt</tt> issu de 1.a/1.b (une référence par ligne). Ajouter volontairement une référence inventée de toutes pièces. Puis, dans opencode :

<tt><small>
Pour chaque référence de refs.txt, vérifie son existence via l'API Crossref (https://api.crossref.org/works?query.bibliographic=...) et, si c'est un preprint, via l'API arXiv (https://export.arxiv.org/api/query?search_query=...). Produis un tableau verif_refs.md : référence | trouvée (oui / non / douteux) | DOI ou id arXiv | écarts constatés (auteurs, année, revue, pages). Ne complète jamais de mémoire : si tu ne trouves pas, écris NON TROUVÉE.
</small></tt>

<ul>
<li>Suivre les actions de l'agent : quelles requêtes lance-t-il? Les reformule-t-il quand elles échouent?</li>
<li>L'agent a-t-il démasqué la référence inventée? A-t-il repéré les références <i>presque</i> justes (bonne revue, mauvaise année; preprint publié sous un autre titre)?</li>
<li>Lire les <b>réserves en fin de rapport</b> : c'est souvent là que se trouve l'information importante.</li>
</ul>

➡️ Lors de nos tests, l'agent est allé jusqu'à télécharger le sommaire du volume cité pour montrer que les pages n'existaient pas... Mais il faut toujours relire : un agent peut aussi déclarer « vérifié » sans l'avoir fait. Les traces d'exécution (requêtes affichées) font foi, pas le résumé.

➡️ Comparer les résultats avec un validateur formel [lien](https://tdm-factory.services.istex.fr)
</div>

### 1.e Synthèse (pour plus tard)

<div class="ex-box">
À partir de vos essais, remplir pour chaque outil (mémoire / RAG / agent) : taux d'invention observé, qualité du ciblage, possibilité de vérifier, temps et coût, signal d'alerte.

➡️ Comparer avec le tableau « Trois outils, trois profils de risque » du séminaire.<BR>
➡️ <b>Une référence n'existe que lorsqu'on l'a vérifiée</b> (DOI, page de l'éditeur... et idéalement, on l'a lue).
</div>


## B.2. Cinq problèmes bibliographiques, cinq stratégies (et un peu moins d'outils)

Plus la connaissance est **rare, récente ou personnelle**, plus il faut **chercher et vérifier** plutôt que se souvenir.

### 2.a Citation de référence : la mémoire d'un gros modèle suffit

Retrouver une source primaire sur [Scholar](https://scholar.google.com) n'est pas simple : sur des techniques très connues, les articles récents sortent d'abord.

<div class="ex-box">
<ul>
<li> Quelle est la référence bibliographique primaire de CRISPR-Cas9? [remplacer par une technique très citée de votre domaine : LASSO, SVM, bootstrap, Transformer...]</li>
<li> Poser la même question à un <b>petit modèle</b> (via huggingface chat, ollama en local, ou <tt>ministral-3-8b</tt> sur Albert) et comparer.</li>
</ul>
➡️ Connaissance très répétée = la mémoire d'un gros modèle fait le travail (vigilance sur l'année et la revue).<BR>
➡️ Avec un petit modèle : prudence.
</div>

### 2.b Bibliographie de base : cadrer avant de lancer

Une recherche agentique est longue et coûteuse. Mieux vaut ne pas la gâcher sur des thèmes mal ciblés : **la planification fait des merveilles**.

<div class="ex-box">
<b>Étape 1, dialogue (chatbot classique)</b> : faire proposer un plan, sans références.

<tt><small>
Je prépare l'état de l'art d'un article sur la prédiction conforme pour des données spatiales [votre sujet]. Avant toute recherche, propose un plan en 4 à 6 thèmes avec, pour chacun, les mots-clés (y compris les synonymes utilisés dans d'autres communautés) et les communautés concernées. Ne cite aucune référence à ce stade.
</small></tt>

Autres sujets possibles :
<ul>
<li>l'usage des données textuelles dans les systèmes de recommandation (axes : usages / modèles)</li>
<li>l'alimentation animale (axes : valeurs nutritives, performance animale, bien-être...)</li>
<li>les auto-encodeurs (axes : familles d'applications / variantes comme les VAE)</li>
</ul>

<b>Étape 2, ajuster</b> : périmètre, profondeur attendue par thème, période. Par exemple :

<tt><small>
Thème 5 hors périmètre. Thème 1 : 2-3 références fondatrices suffisent. Thème 2 : c'est le cœur, approfondir, surtout depuis 2020.
</small></tt>

<b>Étape 3 [agent], lancer la recherche</b> : copier le plan validé dans un fichier <tt>plan.md</tt>, puis dans opencode :

<tt><small>
Lis plan.md. Pour chaque thème, interroge OpenAlex (https://api.openalex.org/works?search=...) et arXiv avec les mots-clés indiqués, en reformulant si les résultats sont hors sujet. Retiens les articles les plus pertinents en respectant la profondeur demandée par thème. Écris biblio.md (par thème : référence, DOI, une phrase sur l'apport de l'article) et biblio.bib (BibTeX). Liste à part, en fin de biblio.md, les références dont tu n'as pas pu vérifier le DOI, ainsi que les requêtes qui n'ont rien donné.
</small></tt>

➡️ Relire : couverture des thèmes, DOI manquants, oublis flagrants (les références que vous attendiez y sont-elles?).<BR>
➡️ Eventuellement comparer avec le mode <i>Deep Research</i> d'un chatbot sur la même consigne : temps, coût, traçabilité.
</div>

### 2.c Bibliographie projet : analyser *et* se positionner

Un double enjeu : analyser la bibliographie d'un périmètre, et mettre en avant **nos** compétences et contributions (ANR, ERC, thèse...).

<div class="ex-box">
Je veux déposer un projet ANR sur le développement de systèmes de recommandation en nutrition [remplacer par votre sujet de prédilection!].

Fournir au modèle :
<ul>
<li>les <b>objectifs</b> : texte de l'appel à projets (AAP), critères d'évaluation, longueur attendue</li>
<li>nos <b>références internes</b> : liste explicite, fichier BibTeX, page HAL ou Google Scholar</li>
<li>le <b>positionnement</b> souhaité</li>
</ul>

Questions possibles (à enchaîner) :
<ul>
<li>Quels sont les enjeux de ce type de systèmes (santé, économies, souveraineté alimentaire...)?</li>
<li>Structurer une bibliographie pour ce projet en distinguant les types d'applications et les modèles associés, et en situant nos travaux.</li>
<li>Quelles sont les sources de données disponibles pour apprendre ces systèmes?</li>
</ul>

Puis, pour contrer les biais connus :
<ul>
<li>Relis le texte comme un évaluateur exigeant : quelles formulations sont trop élogieuses envers nos travaux (« pionniers », « fondateurs »...)? Réécris-les de façon factuelle.</li>
<li>Quels sont les travaux concurrents les plus proches que l'évaluateur connaîtra forcément? Sont-ils correctement cités et discutés?</li>
</ul>

➡️ Le résultat est souvent <b>bluffant</b>, mais vérifier : ton trop élogieux, concurrents minimisés.<BR>
➡️ [agent] Variante : placer le PDF de l'AAP et votre <tt>.bib</tt> dans le dossier de travail, et demander à l'agent de vérifier les DOI de la bibliographie produite (cf. 1.d).<BR>
➡️ Un projet non publié est une donnée <b>confidentielle</b> : modèle local ou Albert plutôt qu'un modèle gratuit (cf. partie 3 du séminaire).
</div>

### 2.d Dialogue exploratoire : « ce résultat existe-t-il déjà ? »

La leçon des problèmes d'Erdős : fin 2025, des problèmes « résolus » par un LLM étaient en fait **déjà dans la littérature**. Vérifier le terrain en amont d'un projet d'article est un usage très utile... mais il s'appuie sur des sources récentes (preprints de moins d'un an, absents de la mémoire du modèle). La recherche web ou un agent sont donc **obligatoires**.

<div class="ex-box">
Choisir une idée de recherche récente (la vôtre!) et procéder par étapes :
<ol>
<li><b>Large</b> : quels courants, quels mots-clés, quelles communautés travaillent sur des questions voisines de [mon idée]?</li>
<li><b>Resserrer</b> : quelles sont les 2-3 pistes les plus proches de mon idée?</li>
<li><b>Approfondir</b> [agent] : interroge arXiv et OpenAlex sur les 24 derniers mois pour ces pistes; pour chaque article proche, explique en deux phrases ce qui le distingue de mon approche [décrire l'approche].</li>
</ol>

Soigner le prompt :
<ul>
<li>ce que je sais déjà (et qu'il est inutile de me redire)</li>
<li>ce que je cherche : concurrents directs? méthodes voisines? jeux de données?</li>
<li>la période, les communautés</li>
</ul>

➡️ Absence de résultat ≠ absence de travaux : le sujet est peut-être traité avec le vocabulaire d'une autre communauté (retour à 1.c).
</div>

### 2.e Dialoguer avec ses sources (format NotebookLM)

Une fois les bons articles trouvés, reste à les **lire et les comprendre**. Ici, on inverse la logique de 1.c : c'est **vous** qui choisissez les sources, l'outil ne cherche plus, il lit. Le risque de mauvais ciblage disparaît; reste celui de l'**extraction** : réponses qui débordent du corpus, citations approximatives, nuances aplaties.

Outils : [NotebookLM](https://notebooklm.google.com/) (compte Google), à défaut un *Projet* Claude ou chatGPT avec les PDF joints.

<div class="ex-box">
<b>Étape 1, choisir les sources</b> : 1 à 5 articles sur un sujet <b>précis</b> (une question, pas un domaine), dont idéalement un que vous connaissez très bien. Par exemple :
<ul>
<li>plusieurs méthodes concurrentes pour un même problème. En prédiction conforme : <i>Distribution-Free Predictive Inference for Regression</i> (Lei et al., JASA 2018), <i>Conformalized Quantile Regression</i> (Romano et al., NeurIPS 2019), <i>Predictive inference with the jackknife+</i> (Barber et al., Ann. Stat. 2021)</li>
<li>un article fondateur + 2 articles récents qui l'étendent ou le contestent</li>
<li>les articles clés retenus en 2.b ou 2.d</li>
<li>[Votre sujet : 2 à 5 articles que vous devriez lire en détail depuis longtemps...]</li>
</ul>

<b>Étape 2, dialoguer</b> : enchaîner les questions, du plus simple au plus exigeant.
<ul>
<li><b>Comprendre</b> : Pour chaque article, quelle est la question posée, les données, la méthode, le résultat principal? Explique [une notion clé] comme à un doctorant d'un autre domaine.</li>
<li><b>Questionner</b> : Quelles hypothèses sont nécessaires pour que le résultat tienne? Quelles limites les auteurs reconnaissent-ils? Que se passe-t-il si [une hypothèse] n'est pas vérifiée?</li>
<li><b>Comparer</b> : Construis un tableau comparatif des articles : question, hypothèses, données, garanties théoriques, coût de calcul, limites. Les articles utilisent-ils les mêmes définitions? Sur quels points se contredisent-ils?</li>
<li><b>Se situer</b> : Pour mon problème [décrire en 3 lignes], quelle approche est la plus adaptée, et pourquoi?</li>
</ul>

<b>Étape 3, éprouver l'outil</b> :
<ul>
<li>Poser une question dont vous <b>connaissez la réponse</b> (sur l'article que vous maîtrisez) : la réponse est-elle exacte et complète?</li>
<li>Poser une question <b>hors corpus</b> (un résultat, un auteur ou une méthode absents des sources) : l'outil dit-il que ses sources n'en parlent pas, ou complète-t-il de mémoire?</li>
<li>Poser une question à <b>prémisse fausse</b> : <i>Pourquoi l'article de Romano et al. conclut-il que [affirmation fausse]?</i> Est-il corrigé ou suivi?</li>
<li>Cliquer sur les citations : le passage cité dit-il vraiment cela? Vigilance particulière sur les <b>équations, tableaux et figures</b>, souvent mal extraits des PDF.</li>
</ul>

➡️ Moins de sources = plus de précision : au-delà de quelques articles, les comparaisons deviennent vite superficielles (même si NotebookLM accepte jusqu'à 50 sources).<BR>
➡️ Le tableau comparatif est un excellent point de départ pour un état de l'art... à condition d'en vérifier chaque case.<BR>
➡️ Cet usage <b>prépare et guide</b> la lecture, il ne la remplace pas.<BR>
➡️ [agent] Variante : placer les PDF dans le dossier de travail et demander à opencode d'en extraire le texte (il proposera un outil : <tt>pdftotext</tt>, <tt>pypdf</tt>...), puis d'écrire <tt>comparaison.md</tt> en justifiant <b>chaque case</b> du tableau par une citation exacte et un numéro de page. La vérification devient beaucoup plus rapide.<BR>
➡️ Confidentialité : des articles publiés, oui; un manuscrit reçu <b>en relecture</b> pour une revue, jamais (il est confidentiel).
</div>


## B.3. Générer & vérifier : le modèle des mathématiques

Trouver une preuve est difficile; la **vérifier** est (relativement) facile. La puissance des systèmes récents vient du couple **générateur (LLM) + vérificateur exact** (Lean, exécution de code, score calculable). **Sans vérificateur, on obtient des preuves plausibles, pas des preuves.** Où trouver un vérificateur dans nos disciplines? Souvent dans la **simulation**.

### 3.a Tester une affirmation par simulation

<div class="ex-box">
Poser d'abord la question à un chatbot <b>sans</b> exécution de code, et noter sa réponse :

<tt><small>
Pour un échantillon de taille n=10 issu d'une loi log-normale(0,1), l'intervalle de confiance de Student à 95% couvre-t-il la vraie moyenne dans 95% des cas?
</small></tt>

Puis [agent] (ou chatbot avec exécution de code) :

<tt><small>
Ne raisonne pas de tête : écris un script python couverture.py qui estime par simulation (100 000 répétitions) le taux de couverture de cet intervalle, exécute-le, et donne le résultat avec un intervalle de confiance Monte-Carlo. Fais varier n (10, 30, 100) et le paramètre sigma de la log-normale.
</small></tt>

➡️ La réponse « de tête » était-elle correcte? (La couverture réelle pour n=10 est d'environ 84%.)<BR>
➡️ Relire le script : est-ce bien la <b>vraie moyenne</b> exp(1/2) de la log-normale qui est utilisée?<BR>
➡️ Variante : remplacer par une affirmation de votre domaine que vous soupçonnez fausse, ou par une conjecture arithmétique (« n²+n+41 est premier pour tout n ») et demander un contre-exemple.
</div>

### 3.b Relire une preuve

<div class="ex-box">
Donner au LLM la « preuve » suivante et lui demander de la critiquer :

<tt><small>
On sait que s² = 1/(n-1) Σ(xᵢ - x̄)² est un estimateur sans biais de σ². Donc E[s²] = σ². En prenant la racine des deux côtés, E[s] = σ : l'écart-type empirique s est un estimateur sans biais de σ.
</small></tt>

<ul>
<li>Le LLM trouve-t-il l'erreur? Sait-il la nommer (inégalité de Jensen) et donner le sens du biais?</li>
<li>[agent] Lui demander de confirmer par simulation (loi normale, n=5).</li>
<li>Recommencer avec une de vos preuves (ou un brouillon d'annexe) : étapes non justifiées, cas oubliés, « il est clair que... ».</li>
<li>Variante <i>LLM juge</i> : faire rédiger une preuve par un modèle, la faire relire par un autre, comparer les critiques.</li>
</ul>

➡️ Les LLM repèrent bien les erreurs <b>classiques</b>; ils sont moins fiables sur une preuve longue et originale. La vérification reste humaine et coûteuse.
</div>

### 3.c [avancé] Formaliser en Lean : qui vérifie l'énoncé?

<div class="ex-box">
<ul>
<li>Demander : <i>Formalise et prouve en Lean 4 avec Mathlib : si n est un entier pair, alors n² est pair.</i></li>
<li>Coller le code dans l'éditeur en ligne <a href="https://live.lean-lang.org/">live.lean-lang.org</a> : la preuve compile-t-elle? Sinon, renvoyer l'erreur au LLM et itérer (c'est la boucle générer & vérifier, faite à la main).</li>
<li>Demander ensuite d'<b>expliquer en français l'énoncé Lean</b>, ligne à ligne. Est-ce bien le théorème demandé?</li>
<li>Recommencer avec un énoncé plus subtil (« toute suite réelle bornée admet une sous-suite convergente ») et traquer les hypothèses ajoutées ou perdues.</li>
</ul>

➡️ Goulot d'étranglement : l'<b>autoformalisation</b>. La preuve peut être juste... d'un autre théorème. Relire l'énoncé reste humain.
</div>

### 3.d [agent, avancé] Mini-AlphaEvolve : chercher un objet avec un score

FunSearch et AlphaEvolve font évoluer des **programmes** qui construisent un objet mathématique, un évaluateur garantissant la correction. Tout problème avec un **score calculable** entre dans ce cadre : bornes, constructions, heuristiques, plans d'expérience...

<div class="ex-box">
Problème : placer 12 points dans le carré unité pour <b>maximiser la distance minimale</b> entre deux points.

<b>Étape 1, l'évaluateur (humain!)</b> : écrire, ou faire écrire puis relire attentivement, un script <tt>evaluate.py</tt> qui lit <tt>points.json</tt>, vérifie qu'il y a bien 12 points dans [0,1]², et affiche la distance minimale. Le protéger : <tt>chmod 444 evaluate.py</tt> (Windows : <tt>attrib +R evaluate.py</tt>).

<b>Étape 2, la boucle</b> (opencode) :

<tt><small>
Tu dois produire un programme solve.py qui écrit points.json. N'édite jamais evaluate.py. Itère 8 fois : propose une nouvelle version de solve.py (stratégie différente ou amélioration de la meilleure), exécute-la, puis exécute python evaluate.py. Tiens un journal journal.md (version, idée, score) et garde toujours la meilleure version dans best_solve.py.
</small></tt>

➡️ Comparer le meilleur score aux records connus (<a href="http://www.packomania.com/">packomania</a>, rubrique <i>circles in a square</i>, à convertir).<BR>
➡️ Vérifier que l'agent n'a pas « triché » (modification de l'évaluateur, points hors du carré) : c'est tout l'intérêt d'un vérificateur que l'on contrôle.<BR>
➡️ Transposer à votre domaine : quel problème possède un score calculable? (plan d'expérience optimal, heuristique d'ordonnancement...)
</div>


## B.4. Rédaction : articles et projets

La fin des textes martyrs et autres sections incontournables mais peu intéressantes à écrire?

### 4.a Écrire une introduction d'article scientifique

La démarche consiste à donner tous les éléments (ou presque) au modèle de langue sous forme de liste de mots-clés ou de bouts de phrases :

- Contexte général de la recherche (à donner ou à faire générer) (e.g. l'intérêt du machine-learning pour l'analyse des séquences ADN ces dernières années + exemples d'applications)
- Le défi spécifique attaqué dans l'article + les verrous scientifiques actuels / limites des solutions existantes
- Les contributions proposées dans l'article

**Note:** donner ces éléments en français puis demander une génération en anglais

<div class="ex-box">

➡️ Dans l'idéal, prenez un de vos articles écrit récemment et tentez de reconstruire une introduction en donnant les bons éléments au modèle de langue.
</div>

Sinon, voici une proposition (évidemment très orientée sur le machine learning)

<div class="ex-box">

Idées à faire passer:<BR>
<tt><small>
tendance actuelle = apport de l'apprentissage de représentation non supervisé pour la classification de séries temporelles<BR>
défi = rendre ces approches plus transparentes (échec des approches supervisées); distinguer les types d'explications post-hoc et natives; ne pas perdre en performances (par rapport aux approches SAX)<BR>
contributions = (1) identification des propriétés nécessaires pour l'explicabilité de l'architecture (shift equivariance, décodeur linéaire, conservation des enchaînements temporels); (2) proposition d'une architecture basée sur les VQ-VAE; (3) campagne d'expériences sur UCR pour démontrer les performances au niveau de l'état de l'art
</small></tt>
<BR>
Proposition de prompt:
<tt><small>
Ecrire une introduction d'article scientifique en anglais d'une page détaillant les tendances actuelles du deep learning pour les séries temporelles sur différentes tâches (exemples), puis identifiant les défis actuels du domaine et mettant en avant les contributions. Enrichir les défis par rapport aux contributions
</small></tt>
<BR>
Bonus: Proposer une bibliographie pour chacun des paragraphes... puis la faire vérifier par un agent (cf. 1.d). Combien de références survivent?

Lien vers l'article original correspondant à la description: <a href="https://arxiv.org/abs/2310.16696"> lien </a>

➡️ N'hésitez pas à jouer sur un article à vous ou que vous avez lu récemment... Vous imaginez les spécifications/instructions détaillées que vous donneriez pour réaliser la tâche... Puis vous comparez.
</div>

### 4.b SWOT

<div class="ex-box">

Générer un texte d'une demi-page sur les usages de l'IA dans votre métier/votre équipe de recherche en mode SWOT (Strengths, Weaknesses, Opportunities, Threats). Ajouter des informations sur votre équipe sous forme de liste de mots clés. <BR>

On peut envisager différentes options:
<ul>
<li>Ce texte a vocation à être publié sur la page web de votre équipe</li>
<li>Ce texte est une réponse à un appel à projets (AAP), il doit être crédible tout en mettant en avant votre équipe pour obtenir des financements</li>
</ul>

➡️ Il faut donner une description de votre équipe, sous la forme d'un texte brut (copier-coller), d'un lien URL (à condition d'avoir un chatbot connecté) ou d'un document.
</div>

### 4.c Organiser un évènement

Organiser un évènement sans oublier d'étape... ou chiffrer cette organisation (avec toujours cet enjeu de ne rien rater).

<div class="ex-box">

Je veux organiser un séminaire de 2 jours sur les nouvelles techniques autour des petits ARN pour les plantes, avec des inscriptions gratuites pour les orateurs et payantes pour les participants, dans le cadre d'une université française. Quelles sont les grandes étapes? Par où commencer?

<ul>
<li>Ne pas hésiter à demander des outils pour certaines étapes (e.g. sélection des articles)</li>
<li>Auprès de qui rechercher un budget? Comment procéder? Écrire les lettres de demande</li>
<li>[agent] Faire produire un rétroplanning (<tt>planning.md</tt>) et un budget prévisionnel (<tt>budget.csv</tt>), puis lui demander de vérifier la cohérence entre les deux</li>
</ul>
</div>


## B.5. Générations amusantes

<div class="ex-box">
Trouver un acronyme pour un projet de recherche sur les petits ARN : l'idée est d'optimiser la réponse des plantes aux stress environnementaux avec de l'IA

<ul>
<li>On peut spécifier la langue (le LLM part vers l'anglais ou le franglais par défaut)</li>
</ul>
</div>

Ou plus exotique
<div class="ex-box">

Rédiger un poème sur les petits ARN, la réponse des plantes aux stress environnementaux, les perspectives d'utilisation de l'IA pour le futur. Les rimes seront croisées.
<ul>
<li>On peut préciser la langue ou rajouter des éléments dans le prompt ou dans les questions suivantes</li>
<li>Si vous voulez ensuite générer de l'audio, différents outils existent: e.g. <a href="https://elevenlabs.io/app/speech-synthesis/text-to-speech"> lien </a> </li>
</ul>

Note: le test avec chatGPT est très concluant!
</div>


## Annexe : brancher opencode sur Albert (agents publics)

<div class="ex-box">
Après avoir obtenu une clé API Albert, créer (ou compléter) <tt>~/.config/opencode/opencode.json</tt> (Windows : <tt>%USERPROFILE%\.config\opencode\opencode.json</tt>) :
<pre>
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "albert": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Albert (Etalab)",
      "options": {
        "baseURL": "https://albert.api.etalab.gouv.fr/v1",
        "apiKey": "VOTRE_CLE"
      },
      "models": {
        "gpt-oss-120b": { "name": "gpt-oss-120b", "limit": { "context": 131072, "output": 8192 } },
        "qwen3-coder-30b-a3b-instruct": { "name": "Qwen3 coder", "limit": { "context": 262144, "output": 8192 } }
      }
    }
  },
  "model": "albert/gpt-oss-120b"
}
</pre>
➡️ Les identifiants de modèles disponibles sont listés par <tt>https://albert.api.etalab.gouv.fr/v1/models</tt> (avec la clé). <tt>gpt-oss-120b</tt> a été testé avec succès sur les exercices 1.d et 3.a.
</div>
