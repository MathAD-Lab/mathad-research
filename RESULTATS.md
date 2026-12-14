# Premiers résultats exploratoires

Date des essais : 14 décembre 2026. Synthèse de journaux expérimentaux MathAD-Lab. Les situations sont entièrement fictives ; les résultats ne concernent pas des élèves. Les jeux complets et journaux bruts restent privés à cette étape ; ces résultats ne sont donc pas intégralement reproductibles depuis ce seul dépôt.

## Étapes intermédiaires (10 cas)

| Configuration | Actions conformes à l'attendu | Sorties complètes |
| --- | ---: | ---: |
| Moteur mathématique et règle locale | 10/10 | 10/10 |
| Llama 3.3 70B | 6/10 | 10/10 |
| GPT-OSS 120B, raisonnement élevé | 9/10 | 9/10 |

Llama : quatre étapes incorrectes reconnues, aucune des quatre étapes correctes reconnue, deux étapes absentes correctement traitées. GPT-OSS : quatre étapes incorrectes reconnues, trois étapes correctes sur quatre, deux étapes absentes correctement traitées. Une réponse GPT-OSS incomplète compte comme un échec. La règle locale réussit par construction.

Les configurations ne sont pas comparées à paramètres identiques : Llama, température 0, limite de 64 tokens, modèle effectif signalé comme Llama 3.3 70B Instruct SD ; GPT-OSS 120B, raisonnement élevé, limite de 768 tokens de sortie, interface différente. Le temps moyen mesuré autour des appels est d'environ 0,60 s et 8,28 s respectivement ; ce n'est pas une mesure d'inférence isolée.

## Choix d'une remédiation à partir de traces (4 cas)

GPT-OSS 120B, raisonnement élevé, plafond de 1 024 tokens : 4 choix attendus sur 4. Les cas portent sur les puissances et la dérivation locale. Les aides étaient prédéfinies et les attendus fixés avant les appels. Les traces contenaient des indices explicites. Il n'y a pas de revue indépendante ni de comparateur adaptatif équivalent pour cette série.

## Conclusion provisoire

Un modèle plus puissant peut améliorer la conformité à des actions attendues dans ces petites situations. Il n'est pas démontré qu'il améliore la pertinence d'une remédiation par rapport aux règles locales, ni qu'il améliore les apprentissages.

Décision : conserver le moteur exact et poursuivre la comparaison avec et sans connaissances didactiques sur des situations inédites.

## État du corpus de conception

L'inventaire automatisé interne comprend 324 familles de générateurs d'automatismes, 1 271 situations fictives, 3 266 mauvaises réponses indexées et 682 réessais lycée. Ce ne sont ni des erreurs observées ni autant d'obstacles distincts. La dérivation locale comporte en complément un lot de 216 variantes et 24 automatismes importés ; recouvrements possibles. Les contrôles techniques ne remplacent pas la relecture didactique ni une étude en classe.

Ces données agrégées décrivent l'état du laboratoire à la date indiquée, sans exposer la bibliothèque complète.
