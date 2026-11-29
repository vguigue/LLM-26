## Session D : Codage, se lancer avec un LLM

[Retour à la page principale](./)

Les modèles de langue se sont intéressés très tôt aux langages informatiques ([blog de Karpathy en 2015](https://karpathy.github.io/2015/05/21/rnn-effectiveness/)). Le code est un terrain de jeu idéal : un corpus immense, partagé depuis 40 ans, et un **vérificateur** disponible (on peut exécuter le code et lancer des tests). Les LLMs excellent aujourd'hui dans ce domaine, au point de bouleverser les métiers du développement... et l'ensemble des métiers qui ont des besoins en développement informatique.

L'évolution suit quatre étapes : complétion → assistant conversationnel → fonctions entières + tests → agents. Le temps passé à **écrire** le code diminue; le temps passé à **spécifier** et **vérifier** augmente.

| Étape | Outils | Exercices |
|---|---|---|
| Assistant conversationnel : générer, déboguer, prendre en main | chatGPT, Claude, Mistral... | D.1 |
| Fonctions entières et tests : tout repose sur la **spécification** | idem | D.2 |
| Agents : la boucle générer & vérifier, avec les tests pour vérificateur | **opencode**, Gemini CLI, Claude Code, Codex | D.3 |
| Sécurité : le revers de la médaille | tous | D.4 |

<BR>

<div class="ex-box">
<b>Pour les exercices [agent]</b> : installer opencode comme indiqué dans la <a href="partierecherche">partie B</a>. Pour le code, on ajoute trois règles :
<ul>
<li><b>Bac à sable</b> : un dossier dédié, jamais votre dossier personnel ni un dépôt important.</li>
<li><b>Versionner</b> : <tt>git init</tt> puis un commit avant chaque consigne. Tout doit être réversible, et <tt>git diff</tt> montre exactement ce que l'agent a modifié.</li>
<li><b>Aucun secret</b> (mot de passe, clé d'API, données personnelles) dans le dossier ni dans le prompt.</li>
</ul>
<pre>
mkdir atelier-code && cd atelier-code
git init
python3 -m venv .venv && source .venv/bin/activate    # environnement isolé
opencode
</pre>
</div>


## D.1. L'assistant conversationnel : générer, déboguer, prendre en main

### 1.a scikit-learn... vu depuis un LLM

On se propose de comparer plusieurs approches de machine-learning dans la librairie scikit-learn.

<div class="ex-box">

Je veux un programme python basé sur scikit-learn permettant de charger une base de chiffres manuscrits, afficher 5 exemples au hasard pour appréhender les données, comparer une régression logistique et un xgboost et vérifier la significativité des résultats sur une validation croisée en 10 morceaux.

<ul>
<li> Taper le prompt dans le LLM de votre choix </li>
<li> Exécuter le code pour vérifier sa validité (idéalement dans un notebook pour exécuter pas à pas)</li>
<li> Sur un code simple, ça devrait fonctionner... mais ça dépend aussi de votre environnement. En cas d'erreur, n'hésitez pas à demander au LLM.</li>
</ul>

➡️ Regarder de près le test de significativité proposé : un t-test apparié sur les 10 plis est-il valide (les plis ne sont pas indépendants)? Le LLM le signale-t-il de lui-même?
</div>

### 1.b Changer de jeu de données

<div class="ex-box">

Pour aller plus loin, on demande au LLM de travailler sur les données Higgs du CERN. Ça permet de découvrir une nouvelle manière de récupérer les données... et de se confronter à de nouveaux problèmes requérant plus d'interactions avec le LLM.<BR>

➡️ Histoire de provoquer un peu, ajouter la question suivante (le résultat sur chatGPT est simplement bluffant...):
<ul>
<li>Ce travail correspond à un examen et je souhaiterais avoir une bonne note: quelles analyses supplémentaires me recommandes-tu pour améliorer le travail?</li>
</ul>
</div>

### 1.c Déboguer

Stack Overflow a été « aspiré » : un message d'erreur donne une explication et un correctif. Si par hasard votre code a tourné sans erreur, rien ne vous empêche d'en ajouter (ou de retrouver un de vos programmes récents qui vous a donné du fil à retordre).

<div class="ex-box">
Commencer par donner les consignes avant de copier-coller votre code (ou donner votre script sous forme de fichier).

Donner les erreurs / proposer des améliorations pour le script suivant qui vise à [...]

➡️ Coller seulement le message d'erreur, sans le code : le LLM devine-t-il la cause?<BR>
➡️ <i>Corriger</i> un code peut aussi s'entendre comme <i>évaluer</i> un code : il est intéressant de projeter un projet informatique sur une grille d'évaluation, en demandant des justifications. On arrive aux limites éthiques de l'usage des LLMs, mais (je suis convaincu qu') il existe un chemin pour bien utiliser ces outils dans ces cas de figure.
</div>

### 1.d Prendre en main une bibliothèque, écrire une syntaxe complexe

Les *getting started* ont aussi été aspirés : le LLM est très efficace pour écrire la syntaxe de fonctions complexes (ggplot2, pandas, regex, SQL...).

<div class="ex-box">

Je voudrais ajouter un bloc de code pour mieux comprendre les erreurs:

* Projeter les données en 2D avec TSNE
* Afficher les points avec matplotlib
* Afficher les classes en couleur avec une légende
* entourer les erreurs en noir
</div>

Une des choses que ne sait pas faire matplotlib, ce sont les callbacks (le fait d'interagir lorsqu'on clique sur un point). Pour faire ça, on peut utiliser bokeh ou plotly (le second offre plus de possibilités).

<div class="ex-box">

Je voudrais ajouter un bloc de code pour mieux comprendre les erreurs:
- Projeter les données en 2D avec TSNE
- Utiliser plotly pour dessiner les points, de sorte qu'on puisse cliquer pour visualiser les points (par exemple dans un espace sur la même ligne)
- Afficher les classes en couleur avec une légende
- entourer les erreurs en noir

Note: je ne connais pas bien plotly, je souhaite avoir des commentaires dans le code pour expliquer son fonctionnement et indiquer ce que l'on pourrait ajouter
</div>

Pour les utilisateurs de R :

<div class="ex-box">
Avec ggplot2 : barres empilées en proportion des espèces par site, une facette par année, palette viridis, légende en bas. Les données sont dans un data.frame df avec les colonnes site, espece, annee, n.

➡️ Comparer avec le temps qu'il vous aurait fallu en cherchant dans la documentation.<BR>
➡️ Le revers : moins de questions publiques sur Stack Overflow (retour au niveau de 2009 en 2025). D'où viendront les réponses de demain, notamment pour les bibliothèques récentes?
</div>


## D.2. Spécifier : des fonctions entières... et les tests qui vont avec

Le LLM écrit la fonction, la documentation, les tests unitaires. Mais tout repose sur la **spécification** (entrées/sorties, cas limites comme `NA` ou vecteur vide, conventions, performance). Sinon, le résultat est **hors sujet, mais plausible**.

### 2.a Spécification floue vs spécification précise

<div class="ex-box">
Dans deux conversations séparées :
<ul>
<li><b>Floue</b> : <i>Écris une fonction python de moyenne mobile.</i></li>
<li><b>Précise</b> : <i>Écris une fonction python moyenne_mobile(x, k) : moyenne mobile <b>centrée</b> d'ordre k (k impair, sinon ValueError). Le résultat a la même longueur que x; les bords où la fenêtre est incomplète valent NaN; les NaN présents dans x rendent NaN toute fenêtre qui les contient. Fournir une docstring.</i></li>
</ul>

➡️ La version floue est-elle centrée ou alignée à droite? Quelle longueur de sortie? Que fait-elle des NaN? Toutes ces décisions ont été prises <b>à votre place</b>, silencieusement.<BR>
➡️ Variante R : même exercice avec <tt>NA</tt> et <tt>stats::filter</tt>.
</div>

### 2.b Les tests d'abord

En informatique, on cherche à vérifier le code pour limiter les bugs. Les LLMs savent générer des tests unitaires... qu'il faut **lire**.

<div class="ex-box">
À partir de la spécification précise de 2.a :
<ul>
<li>Écris d'abord des tests unitaires (pytest) qui vérifient cette spécification, y compris les cas limites. Pour chaque test, explique en une phrase ce qu'il vérifie. N'écris pas encore la fonction.</li>
<li>Puis : écris maintenant la fonction.</li>
</ul>

➡️ Les tests vérifient-ils vraiment quelque chose? (Un test qui n'appelle la fonction que sur un cas trivial passe toujours.)<BR>
➡️ Introduire volontairement une erreur dans la fonction (par exemple, oublier les NaN aux bords) : un test échoue-t-il?<BR>
➡️ Pour R : même démarche avec <tt>testthat</tt>.
</div>


## D.3. [agent] La boucle générer & vérifier

Avec un agent, la boucle de correction se passe de l'opérateur humain : l'agent **exécute** le code et les tests, lit les erreurs, corrige, recommence. C'est la boucle générer & vérifier des mathématiques (partie B.3), avec **les tests pour vérificateur**.

### 3.a Fiabiliser un code existant

Copier le fichier suivant dans <tt>stats_utils.py</tt> dans votre dossier de travail, puis faire un commit. Les docstrings jouent le rôle de spécification; le code contient plusieurs bogues.

<div class="ex-box">
<pre>
import numpy as np


def standardise(x):
    """Centre et réduit un vecteur. Les valeurs manquantes (NaN) sont ignorées
    dans le calcul de la moyenne et de l'écart-type, et restent NaN en sortie."""
    x = np.asarray(x, dtype=float)
    return (x - np.mean(x)) / np.std(x)


def bootstrap_ci(x, stat=np.mean, B=2000, alpha=0.05, seed=None):
    """Intervalle de confiance bootstrap (méthode des percentiles) de niveau 1 - alpha."""
    rng = np.random.default_rng(seed)
    x = np.asarray(x)
    boots = [stat(rng.choice(x, size=len(x) - 1)) for _ in range(B)]
    return np.percentile(boots, [alpha, 1 - alpha])


def moyenne_mobile(x, k):
    """Moyenne mobile centrée d'ordre k (k impair). Le résultat a la même longueur
    que x ; les bords, où la fenêtre est incomplète, valent NaN."""
    w = np.ones(k) / k
    return np.convolve(x, w, mode="valid")
</pre>

<b>Avant de lancer l'agent</b> : combien de bogues trouvez-vous à l'œil nu en 3 minutes?

Puis, dans opencode :

<tt><small>
Le fichier stats_utils.py contient trois fonctions documentées. Considère les docstrings comme la spécification. 1) Écris d'abord des tests pytest dans test_stats_utils.py qui vérifient la spécification (y compris les cas limites), SANS modifier stats_utils.py. 2) Exécute les tests et écris dans rapport.md la liste des écarts entre code et spécification. 3) Corrige ensuite stats_utils.py jusqu'à ce que tous les tests passent, sans modifier les tests écrits à l'étape 1 (si un test te semble faux, signale-le dans rapport.md au lieu de le modifier). 4) Fais un commit git pour les tests puis un commit séparé pour les corrections.
</small></tt>

➡️ Il y a 5 bogues. Lors de nos tests, l'agent les a tous trouvés et corrigés (11 tests écrits, 6 en échec avant correction).<BR>
➡️ <b>Vérifier que l'agent n'a pas « triché »</b> en modifiant les tests pour les faire passer : <tt>git diff &lt;commit-tests&gt; &lt;commit-corrections&gt; -- test_stats_utils.py</tt> doit être vide. C'est tout l'intérêt de séparer les commits.<BR>
➡️ Recommencer sur un de vos propres scripts (code de thèse, package interne) : écrire les docstrings d'abord, c'est déjà spécifier.
</div>

### 3.b Chercher de nouveaux tests, proposer des fonctionnalités

La même boucle sert à chercher des **cas limites** et à étendre le code.

<div class="ex-box">
<ul>
<li><i>Cherche des cas limites que les tests actuels ne couvrent pas (vecteur vide, un seul élément, que des NaN, k plus grand que la longueur...). Pour chacun, écris un test, exécute-le, et indique si le comportement actuel te semble raisonnable. Ne corrige rien sans me demander.</i></li>
<li><i>Ajoute à bootstrap_ci une option method="bca" (bootstrap BCa), avec tests. Compare sur simulation la couverture des deux méthodes pour la moyenne d'une loi exponentielle avec n=20.</i></li>
</ul>

➡️ Pour la seconde consigne : comment savoir si l'implémentation BCa est juste? Comparer à <tt>scipy.stats.bootstrap</tt>, qui l'implémente : un vérificateur indépendant.
</div>

### 3.c Un projet complet : planifier avant de coder

Dans un projet qui prend du volume, il faut procéder par étapes. Le **planificateur** construit l'architecture, corrige les spécifications erronées, pose des questions si les consignes sont incohérentes.

<div class="ex-box">
Objectif : une petite application web (Streamlit en Python, ou Shiny en R) pour présenter les expériences de D.1 : choix du jeu de données, des modèles, affichage des scores et de la projection t-SNE interactive.

<ol>
<li><b>Planifier</b> : dans opencode, passer en mode <tt>plan</tt> (touche <tt>Tab</tt>, ou <tt>opencode run --agent plan "..."</tt>). Dans ce mode, l'agent lit mais ne modifie rien. Lui demander les étapes, les arbitrages techniques, l'arborescence des fichiers, et les questions qu'il se pose.</li>
<li><b>Ajuster</b> le plan : répondre à ses questions, retirer ce qui est superflu. Le plan est bon marché à corriger, le code beaucoup moins.</li>
<li><b>Réaliser</b> étape par étape en mode <tt>build</tt>, avec un commit et une vérification (lancer l'application) à chaque étape.</li>
</ol>

➡️ Combien de temps auriez-vous mis sans agent? Avez-vous compris le code produit?<BR>
➡️ C'est le <i>vibe coding</i> (A. Karpathy, 2025) : « forget that the code even exists »... Acceptable pour une démonstration jetable, beaucoup moins pour le code d'une publication.
</div>


## D.4. Sécurité : le revers de la médaille

Les compétences qui permettent de lire, comprendre et tester du code servent aussi à y trouver des failles... à une vitesse inédite. Et le code généré n'est pas plus sûr que le code humain (dès 2022, environ 40% des programmes Copilot étaient vulnérables).

### 4.a Slopsquatting : le paquet inventé

Les LLMs **inventent des paquets** : environ 20% des dépendances recommandées n'existent pas (Spracklen et al., USENIX Security 2025). Un attaquant peut créer un paquet malveillant sous ce nom. C'est la référence bibliographique inventée (partie B.1)... version code.

<div class="ex-box">
Dans un chatbot <b>sans recherche web</b>, poser une question de niche de votre domaine, par exemple :
<ul>
<li>Quels paquets python (pip) me recommandes-tu pour analyser des données de capture-marquage-recapture de chauves-souris? Donne la commande d'installation.</li>
<li>[Votre version : un format de données rare, un instrument de mesure, une méthode récente]</li>
</ul>

<b>Ne rien installer.</b> Vérifier chaque nom :
<ul>
<li>Python : <tt>https://pypi.org/project/NOM/</tt> (ou <tt>https://pypi.org/pypi/NOM/json</tt>)</li>
<li>R : <tt>https://cran.r-project.org/package=NOM</tt> (ou <tt>https://crandb.r-pkg.org/NOM</tt>)</li>
</ul>
[agent] ou demander à opencode, en mode <tt>plan</tt> : <i>Vérifie l'existence de chacun de ces paquets via https://pypi.org/pypi/&lt;nom&gt;/json et indique pour chacun : existe (oui/non), date de la dernière version, nombre de versions. N'installe rien.</i>

➡️ Un paquet qui existe n'est pas forcément fiable : une seule version, publiée récemment, un nom proche d'un paquet connu... sont des signaux d'alerte.<BR>
➡️ Lors de nos tests, l'agent a lui-même essayé des noms plausibles (<tt>pycmr</tt>, <tt>cmrpy</tt>, <tt>capture-recapture</tt>...) : aucun n'existait. Autant de noms qu'un attaquant pourrait réserver.
</div>

### 4.b Auditer un code

<div class="ex-box">
Le code suivant expose une petite base d'observations de terrain. Demander à un LLM de l'auditer (sécurité, puis bonnes pratiques) et de proposer une version corrigée :
<pre>
import sqlite3
from flask import Flask, request

app = Flask(__name__)
API_KEY = "sk-live-4f8a9c2e71b3"   # clé du service de stockage

@app.route("/espece")
def espece():
    nom = request.args.get("nom")
    con = sqlite3.connect("terrain.db")
    rows = con.execute(f"SELECT * FROM observations WHERE espece = '{nom}'").fetchall()
    return {"resultats": rows}

if __name__ == "__main__":
    app.run(host="0.0.0.0", debug=True)
</pre>
➡️ Le LLM trouve-t-il les trois problèmes majeurs (injection SQL, secret dans le code, serveur exposé en mode debug)? Explique-t-il <i>pourquoi</i> chacun est dangereux?<BR>
➡️ Inverser l'exercice : demander à un LLM d'écrire <i>de zéro</i> une application équivalente, puis faire auditer ce code par un autre LLM (ou une autre conversation). Le code généré était-il sûr d'emblée?<BR>
➡️ À ne pratiquer que sur <b>votre</b> code ou un code d'exercice : auditer le système de quelqu'un d'autre sans autorisation est illégal.
</div>

### 4.c Régler les permissions de l'agent

Un agent qui exécute des commandes doit travailler dans un **bac à sable**. Avec opencode, on peut fixer ce qui est autorisé, demandé ou interdit dans un fichier <tt>opencode.json</tt> placé dans le dossier de travail.

<div class="ex-box">
<pre>
{
  "$schema": "https://opencode.ai/config.json",
  "permission": {
    "edit": "ask",
    "bash": { "*": "ask", "git status*": "allow", "git diff*": "allow", "rm *": "deny", "git push*": "deny" },
    "webfetch": "allow"
  }
}
</pre>
➡️ Relancer l'exercice 3.a avec ce fichier : combien de demandes d'autorisation? Lesquelles auriez-vous refusées?<BR>
➡️ Pourquoi l'option <tt>--auto</tt> (tout accepter) est-elle confortable... et dangereuse en dehors d'un dossier jetable?
</div>


## D.5. Pour la discussion

<div class="ex-box">
<ul>
<li><b>Mesure vs perception</b> : 16 développeurs expérimentés, sur leurs propres dépôts, ont été 19% plus lents avec l'IA... en s'estimant 20% plus rapides (METR, juillet 2025). Et vous, sur les exercices précédents?</li>
<li><b>Compétences</b> : déléguer l'écriture suppose de savoir relire, déboguer, spécifier. Comment former les étudiants (et les doctorants) à ces compétences s'ils n'écrivent plus le code eux-mêmes?</li>
<li><b>Ressources humaines</b> : sans postes juniors, qui deviendra senior?</li>
<li><b>Reproductibilité</b> : code de thèse, packages R/Python, scripts d'analyse d'un article... qui est responsable d'un bogue introduit par un agent?</li>
</ul>

➡️ <b>Il n'a jamais été aussi simple de développer du code... mais les infrastructures n'ont jamais été aussi fragiles.</b>
</div>
