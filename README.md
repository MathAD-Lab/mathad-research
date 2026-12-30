# MathAD-Lab — L'intelligence de l'erreur au service des apprentissages mathématiques

**Projet de recherche et de développement pédagogique porté par Pierre ADOLPH, professeur de mathématiques en lycée et créateur de MathAD.**

[Découvrir MathAD](https://www.mathad.fr/) · [L’erreur comme levier d’apprentissage](https://www.mathad.fr/recherche/) · [Charte pédagogique](CHARTE.md) · [Protocole](PROTOCOLE.md) · [Premiers résultats](RESULTATS.md) · [Exemple didactique](EXEMPLE.md) · [Contribuer](CONTRIBUTING.md)

## Pourquoi ce projet ?

L'erreur occupe une place centrale dans les apprentissages mathématiques. Loin de constituer uniquement un écart à la réponse attendue, elle peut révéler une représentation, une conception, une démarche ou un obstacle rencontré par l'élève dans la construction de ses connaissances.

Une réponse fausse n'est pas nécessairement le signe d'une connaissance absente. Elle peut traduire une confusion entre notions, une procédure inadaptée, une erreur de calcul, une difficulté de représentation ou une simple erreur de transcription. Une même réponse peut résulter de plusieurs démarches.

**L'ambition de MathAD-Lab est de faire de l'erreur un véritable levier d'apprentissage.**

Il ne s'agit pas seulement de signaler ou de corriger une erreur, mais de chercher à en comprendre l'origine, d'amener l'élève à interroger son raisonnement et de lui proposer des situations favorisant la reconstruction et la consolidation de ses connaissances.

Dans cette perspective, l'évaluation dynamique de la maîtrise, la personnalisation des parcours et les révisions espacées constituent des prolongements de la pédagogie de l'erreur. Elles permettent d'inscrire la remédiation dans le temps et d'accompagner chaque élève selon ses besoins.

L'intelligence artificielle et les outils numériques ne constituent pas une finalité. Ils sont mobilisés au service de cette ambition didactique, lorsque leur pertinence peut être établie.

**Essayer → Se tromper → Comprendre → Se corriger → Réinvestir → Consolider → Progresser.**

## La question centrale

> Que peut nous apprendre cette erreur sur les connaissances de l'élève, et quelle situation mathématique pourrait l'aider à progresser ?

## Les axes de recherche et de développement

### 1. L'intelligence de l'erreur : le cœur du projet

Les travaux portent sur une bibliothèque didactique d'erreurs plausibles, d'obstacles conceptuels et procéduraux, de prérequis, de questions discriminantes, d'aides et de remédiations ciblées.

Une réponse ne permet pas toujours de déterminer le raisonnement qui l'a produite. Le système doit reconnaître cette incertitude, rechercher des indices complémentaires et s'abstenir de poser un diagnostic injustifié.

La correction n'est pas une fin en soi : le réinvestissement dans une situation nouvelle doit permettre d'examiner si la difficulté a été surmontée.

### 2. De l'erreur à l'évaluation dynamique de la maîtrise

Une réponse juste ne constitue pas nécessairement une preuve de maîtrise : elle peut résulter d'une aide, d'une procédure reproduite mécaniquement ou du hasard dans un QCM.

Les modèles étudiés prennent en compte les erreurs, les réussites autonomes ou accompagnées, la diversité des situations, les réponses construites et la mobilisation des connaissances dans le temps.

Une compétence non évaluée ne doit jamais être assimilée à une compétence non maîtrisée. Une réussite ponctuelle ne suffit pas à établir une maîtrise durable.

### 3. De la remédiation au parcours personnalisé

Le chantier « Mon parcours MathAD » vise à prolonger la pédagogie de l'erreur au-delà d'un exercice isolé.

À partir d'un référentiel de compétences, il s'agit de permettre à l'élève de visualiser ses acquis, de choisir librement ses entraînements, de bénéficier de recommandations adaptées à ses difficultés et de suivre ses progrès.

Le cycle 4 constitue le parcours pilote, avant une extension progressive aux différents enseignements de mathématiques du lycée.

Le dispositif est conçu pour rester facultatif, sans compte obligatoire.

### 4. Du réinvestissement à la consolidation durable

Surmonter une erreur à un instant donné ne garantit pas que la connaissance sera disponible ultérieurement.

MathAD-Lab explore les révisions espacées, la diversification des situations mathématiques et la réactivation des acquis. L'objectif est de mieux orienter les remédiations et les révisions sans imposer un rythme uniforme.

### 5. Des outils numériques et de l'IA au service de la didactique

L'approche associe :

- Un moteur mathématique déterministe contrôlant les résultats et les conditions de validité.
- Une bibliothèque didactique structurant les erreurs plausibles, les prérequis, les questions discriminantes et les aides.
- Des règles explicites d'évaluation de la maîtrise et de recommandation.
- Des modèles d'intelligence artificielle lorsque leur valeur ajoutée peut être démontrée.
- Des garde-fous imposant la prudence et l'abstention en cas d'incertitude.

Une solution déterministe est privilégiée lorsqu'elle apporte une réponse suffisamment fiable et pertinente.

## Principes fondamentaux

- **Rigueur mathématique :** vérifier les contenus, raisonnements, corrections et rétroactions.
- **Respect du raisonnement :** accompagner l'élève sans faire l'exercice à sa place.
- **Prudence diagnostique :** distinguer les observations des hypothèses sur l'origine des erreurs.
- **Autonomie :** laisser l'élève acteur de ses apprentissages et libre de suivre les recommandations.
- **Confidentialité :** privilégier le traitement local, la sauvegarde facultative et la maîtrise des données par l'utilisateur.
- **Accessibilité :** soigner les écritures mathématiques, la lisibilité et l'utilisation sur différents supports.
- **Sobriété technologique :** justifier la complexité informatique et le recours à l'IA par leur intérêt pédagogique.

## État de la recherche — décembre 2026

Le projet est en phase expérimentale, sans données réelles d'élèves dans les essais IA. Les premiers résultats montrent qu'un modèle de raisonnement avancé réussit mieux qu'une configuration antérieure sur un petit ensemble fictif, mais ne démontrent pas une supériorité sur un moteur déterministe.

Les développements engagés portent également sur la cartographie des compétences du collège au lycée, la validation des réponses construites, les modèles de maîtrise, les recommandations personnalisées, les prototypes de tableaux de bord et les mécanismes de sauvegarde locale facultative.

Ces travaux présentent des degrés de maturité différents. Les parcours de cycle 4, de seconde et de première spécialité sont accessibles en version bêta depuis [l’accueil de MathAD](https://www.mathad.fr/). En seconde et en première spécialité, l’enregistrement des progrès est facultatif et local. Les réponses et résultats de ces parcours ne sont pas transmis à l’enseignant. Les fonctionnalités envisagées ne doivent pas être confondues avec celles effectivement disponibles sur MathAD.

### Deux exemples dans le parcours de seconde

Le [parcours de seconde](https://www.mathad.fr/beta/seconde/) propose 146 compétences réparties en 11 chapitres. L’élève peut y travailler gratuitement, sans compte. Pour certaines réponses courtes, le moteur repère une erreur possible, propose de vérifier une étape et réexamine la réponse après modification.

Dans [l’atelier sur les puissances](https://www.mathad.fr/beta/seconde/atelier#theme=s2-power-negative), imaginons qu’un élève réponde $-4$ pour $2^{-2}$. Sa réponse coïncide avec $-2^2$. Cette observation suggère une confusion entre opposé et inverse, sans permettre de conclure sur sa démarche. L’atelier lui demande d’abord si un exposant négatif entraîne nécessairement un résultat négatif. Le premier indice porte sur le signe de la puissance. Le deuxième rappelle que $a^{-n}=\frac{1}{a^n}$ pour tout réel $a\ne 0$ et tout entier naturel non nul $n$.

Pour le carré d’une différence, la réponse $x^2-4x-4$ à la consigne « Développe et réduis $(x-2)^2$ » donne un autre exemple. Les deux premiers termes sont justes. L’aide attire l’attention sur le signe de $b^2$ dans l’identité remarquable, sans supposer que l’élève a mal calculé le carré de $2$.

## Une démarche expérimentale

La démarche distingue plusieurs niveaux de validation :

1. La validité mathématique.
2. La fiabilité informatique.
3. La pertinence didactique.
4. L'ergonomie et l'accessibilité.
5. L'efficacité pédagogique en situation réelle.

La réussite des tests techniques ne permet pas de présumer de l'efficacité pédagogique. **Aucun gain d'apprentissage n'est établi à ce stade.** Les résultats négatifs et les limites identifiées sont aussi utiles que les résultats positifs.

## Perspectives de collaboration

MathAD-Lab souhaite ouvrir un dialogue avec les enseignants, les IREM, les chercheurs en didactique et en sciences de l'éducation, les spécialistes de l'IA appliquée à l'éducation et les acteurs du numérique éducatif.

Les échanges pourront notamment porter sur le rôle de l'erreur dans les apprentissages, la pertinence des remédiations, l'évaluation de la maîtrise et la construction de protocoles expérimentaux.

Aucun partenariat ni soutien institutionnel n'est revendiqué à ce stade.

## Auteur et droits

Pierre ADOLPH — MathAD.

La bibliothèque complète et les développements techniques restent pour le moment dans un laboratoire privé. Ce dépôt a vocation à partager la démarche, les protocoles, les résultats et des exemples sélectionnés, dans le respect des droits de diffusion.

Ce dépôt de présentation ne constitue pas une publication de l'intégralité du logiciel ni une licence open source. Voir [DROITS.md](DROITS.md). Les documents sont à lire avec leurs dates et leurs limites.

**MathAD-Lab — Comprendre l'erreur pour construire la réussite.**
