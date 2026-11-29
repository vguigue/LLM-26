

## Tutoriels sur l'usage des modèles de langage (LLMs)



Supports du séminaire SFDS:
1. Introduction aux modèles de langue [lien](cours/SFDS-1-modeles-langue.pdf)
2. Limites et usages des LLM [lien](cours/SFDS-2-limites-usages.pdf)
3. Réflexions éthiques [lien](cours/SFDS-3-ethique.pdf)
4. Tests [lien](cours/SFDS-4-tests.pdf)

Support: 
1. Intorduction générale sur le machine learning et les modèles de langage [lien](cours/GIPE-1-modeles-langue-26.pdf)
2. Usages des LLM [lien](cours/GIPE-2-taches-usages-26.pdf)
3. Reflexions éthiques [lien](cours/GIPE-3-ethique-26.pdf)

<!-- Support du séminaire introductif : [lien](https://github.com/vguigue/vguigue.github.io/blob/main/pres/26-CIRM-LLM.pdf)<BR>
<!-- Elargissement de la discussion sur l'IA [lien](https://github.com/vguigue/vguigue.github.io/blob/main/pres/aftaa-26.pdf)-->
<!-- Support du séminaire de reflexion : [lien](https://github.com/vguigue/vguigue.github.io/blob/main/pres/26-CIRM-LLM-2.pdf)<BR> --> 


## Les LLMs sur les lesquels nous allons travailler

<div class="ex-box">
➡️ Nous allons jouer avec quelques uns des LLM grand public assez connus. Vous pouvez ouvrir plusieurs onglets avec différentes solutions pour comparer les résultats (jouer avec 2 LLMs est intéressant, mais plus, on risque de s'y perdre).
</div>
<BR>
<BR>


- **chatGPT**: le modèle à l'origine de l'ouverture des LLM au grand public [lien](https://chatgpt.com/)
    - lien avec internet
    - possibilité de générer des images
- **huggingface**: directement lié à la bibliothèque qu'utilise les chercheurs [lien](https://huggingface.co/chat/)
    - tester différents modèles (plus) ouverts (il est possible de sélectionner le LLM de votre choix en cliquant sur la petite roue dengrenage (=paramètres))
    - modèles de raisonnement
    - **ATTENTION:** il faut commencer à taper une requête pour voir l'écran de connexion apparaitre.
- **Claude**: le modèle d'Anthropic [lien](https://claude.ai/)
    - le chatbot qui monte. Des initiatives du coté de l'éthique + l'état de l'art pour le codage informatique.
- **Perplexity**: une alternative à chatGPT [lien](https://www.perplexity.ai/)
- **Mistal**: le chat, réputé champion français [lien](https://chat.mistral.ai/)
- **Meta/Facebook**: [lien](https://www.meta.ai/)

Deux modèles chinois, très performants mais présentant un alignement différent
- **DeepSeek** [lien](chat.deepseek.com) 
- **Qwen** [lien](chat.qwen.ai)

Les sites de comparaison directe de modèles:

- **Site gouvernemental**: [lien](https://www.comparia.beta.gouv.fr)
    - etimation de la consommation des LLMs (en plus de la comparaison des résultats)
    - **ATTENTION:** Malgré l'intérêt évident de l'outil, il ne tient pas la charge actuellement.
- **lmarena**: le site historique de benchmark humain [lien](https://lmarena.ai) 

Les LLM en mode RAG, pour dialoguer avec des documents:

- **NotebookLM**: [lien](https://notebooklm.google.com/)

Les LLM agentiques, capables d'agir (lire/écrire des fichiers, exécuter du code, enchaîner des tâches):

- **opencode**: agent de codage open source, utilisable dans le terminal [lien](https://opencode.ai/)
- **Gemini CLI (Google)** : open source, avec un quota gratuit généreux via un simple compte Google. C'est probablement le plus simple pour un tuto. [lien](https://geminicli.com/)



### Et ceux, intéressants, que vous pourrez tester après la session de formation


- **ollama**: pour faire tourner des LLMs en local sur votre ordinateur [lien](https://ollama.com/)
    - Télécharger, lancer, ouvrir une console, lancer un modèle dans la console (attention, le téléchargement du LLM a lien à ce moemnet là).
    - Idéal pour les données sensibles, les chaines de traitements de pdf ou autres
- **Grok**: pour voir la différence avec des modèles libertariens (est-ce vraiment le bon adjectif?) [lien](https://grok.com)



## A. Introduction aux modèles de langage

Fléchage spécifique des exercices à faire en priorité (=30-40 minutes): A.1; 2.b; 3.b; 3.c; 5.a; 5.b; 7.a; 7.c <BR>
<p style="color: red;">Ne PAS faire les exercices dont vous connaissez déjà la réponse</p>

[Support introductif](partieintro)

## B. Exercices orientés recherche: création de contenus

Fléchage spécifique des exercices à faire en priorité (=20-30 minutes): 1.a; 1.b; 2.b (étapes 1-2); 3.a; 4.a <BR>
Avec un agent (opencode), pour aller plus loin: 1.d; 2.b (étape 3); 3.d

[Quelques questions de recherche](partierecherche)

## C. Exercices orientés recherche: analyse de documents et d'articles

Fléchage spécifique des exercices à faire en priorité (=30-40 minutes): 2.b; C.3; C.4; C.5

[Analyse de documents, lecture d'articles](partiedoc)

## D. Exercice de codage

Fléchage spécifique des exercices à faire en priorité (=30-40 minutes): 1.a; 2.a; 2.b; 4.a <BR>
Avec un agent (opencode), pour aller plus loin: 3.a; 3.c; 4.c

[Codage avec des LLM](partieCode)

## E. Exercices orientés sur la pédagogie et le métier d'enseignant

[Questions pédagogiques & analyse de documents](partiepedago)


<!-- 
## D. Exercices avancés (référentiel de compétence, détection IA...) - Ales

[Session pratique](Ales)

## E. Exercices avancés - Montpellier

[Session pratique](Montpellier) -->