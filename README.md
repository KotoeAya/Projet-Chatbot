## Chatbot Java - Agent Conversationnel & Apprentissage Dynamique

Développement d'un agent conversationnel (chatbot) de culture générale en mode textuel. Conçu entièrement en Java sans bibliothèque IA externe, ce moteur dialogue en langage naturel, gère le contexte d'une conversation et enrichit sa base de connaissances de manière autonome grâce aux interactions avec l'utilisateur.

Contexte du projet : Réalisé dans le cadre de la SAE S1-01 (Implémentation d'un besoin client) - BUT Informatique (1ère année) à l'IUT2 de Grenoble.

## Compétences

- Langage Principal : Java

- Algorithmique : Algorithmes de recherche textuelle et d'indexation

- Structures de Données : Index inversés, dictionnaires et listes dynamiques

- Génie Logiciel : Lecture/Écriture de fichiers (I/O) et persistance des données

## Objectifs du Projet

- L'enjeu de cette SAE était de créer un programme capable de simuler une vraie discussion de manière fluide. Les objectifs consistaient à :

  - Comprendre l'intention de l'utilisateur en nettoyant la phrase saisie pour n'en garder que la substantifique moelle (les mots-clés).

  - Créer un système de mémoire à court terme pour que le robot comprenne les questions de suivi (ex: "Quel est son monument ?").

  - Rendre le robot évolutif en lui permettant de poser des questions pour apprendre ce qu'il ne connaît pas encore.

## Techniques et Savoir-faire Appris

- Ce projet a permis de manipuler des concepts fondamentaux du traitement de texte et de la gestion de données en Java :

  - Traitement du Langage Naturel
  - Filtrage des mots-outils : Nettoyage des phrases à l'aide d'une liste d'exclusion (mots-outils.txt) pour ignorer les déterminants, prépositions et verbes d'état (ex: le, la, est, dans).

  - Gestion d'un Thésaurus : Rapprochement des synonymes pour uniformiser les requêtes (ex: associer "bicyclette" à "vélo") afin d'élargir le taux de réussite des réponses.

- Algorithmique et Structures de Données Avancées
  
  - Index Inversé : Implémentation d'une structure d'indexation (Index.java) permettant de lier chaque mot-clé important aux réponses correspondantes, garantissant une recherche quasi instantanée dans un fichier de plus       de 500 entrées.

  - Sélection Aléatoire : Gestion d'une liste de réponses candidates pour une même question afin d'éviter la monotonie et de varier les formulations du chatbot.

- Gestion du Contexte

  - Implémentation d'une machine à états simple pour stocker la dernière question valide. Si l'utilisateur pose une question incomplète (ne contenant que des mots-outils comme "Et son président ?"), le chatbot utilise le      contexte mémorisé pour compléter la requête.

- Persistance des Données et Apprentissage à la Volée
  
  - Écriture Dynamique : Sauvegarde en temps réel des nouvelles connaissances acquises directement dans le fichier d'association pour que le chatbot s'en rappelle lors des prochaines sessions.

## Structure du projet

```
ProjetChatbot/
├── src/
│   ├── Chatbot.java          # Point d'entrée — Boucle principale (CLI) et logique d'état
│   ├── Utilitaire.java       # Parsing des fichiers, tokenisation et recherche de correspondance
│   ├── Index.java            # Structure d'index inversé pour optimiser les performances
│   └── Thesaurus.java        # Module de substitution des synonymes
├── reponses.txt              # Base de données brute des connaissances (~500 entrées)
├── questions-reponses.txt    # Table de hachage logique entre mots-clés et index de réponses
├── mots-outils.txt           # Liste noire des mots à ignorer pour l'analyse sémantique
└── thesaurus.txt             # Dictionnaire des synonymes gérés
```

## Exemple d'utilisation

```
> J'attends tes questions de culture générale.
> Quelle est la capitale des Etats-Unis ?
> La capitale des Etats-Unis est Washington.

> Quel est son monument le plus célèbre ?
> La Maison Blanche est le monument le plus emblématique de Washington. (Interprété grâce au contexte : Washington)

> Qui a inventé le téléphone ?
> Je ne sais pas. Je vais te l'apprendre. Je t'écoute.
> Alexander Graham Bell en 1876
> Très bien, c'est noté. (Sauvegardé automatiquement dans le fichier)
```
