# Verba Viva — Note de conception

*Chia-Yun Chang — prototype conçu par moi, réalisé avec l'aide d'outils d'IA*
*Démo : https://ariel-chiayun.github.io/verba-viva/*

## Le problème que je connais de l'intérieur

Je suis arrivée en France avec le chinois comme langue maternelle, et j'apprends le français pour l'école. Bien sûr, il faut savoir communiquer à l'oral, mais dans des matières comme la philosophie, j'ai besoin d'un vocabulaire et d'usages précis, par exemple *la problématique*. J'ai utilisé beaucoup d'applications et de sites pour apprendre des langues, et je me suis heurtée à trois limites.

D'abord, la langue de départ. Il est très difficile de trouver une application pour apprendre le finnois depuis le français : la plupart partent de l'anglais, ou du finnois lui-même. Les ressources pour apprendre l'anglais sont nombreuses, mais pour les autres langues, elles sont limitées. Ensuite, l'objectif affiché n'est pas respecté : même quand je choisis l'objectif « études », Duolingo comme les autres continuent de me proposer des contenus du quotidien, et je n'atteins pas le niveau dont j'ai besoin pour l'école. Enfin, en dehors des cours particuliers avec un vrai professeur, les applications gratuites atteignent vite une limite : elles donnent du vocabulaire ou des phrases courtes, et pour vraiment retenir, il ne reste que l'autodiscipline. Or beaucoup de gens n'ont pas cette capacité.

Verba Viva est ma réponse à ces trois limites. Elle est gratuite aussi, donc ce n'est pas le prix qui la distingue : c'est que l'objectif choisi change réellement le contenu, et que la progression est vérifiée au lieu d'être supposée.

## Mes choix de conception

**La langue maternelle d'abord, le même contenu pour toutes.** La première question demande la langue maternelle, et toute l'interface bascule dans cette langue. Les applications connues comme Speak ou Duolingo proposent beaucoup de langues maternelles, mais si on choisit l'anglais, on a accès à plus de cours. Dans ma conception, le contenu est le même quelle que soit la langue maternelle : ce n'est pas parce que les données en anglais sont plus faciles à trouver que les anglophones doivent apprendre des contenus plus riches. C'est un choix d'égalité d'accès, assumé comme principe de conception.

**Plusieurs langues en parallèle, chacune à son niveau et avec son objectif.** On peut apprendre plusieurs langues en même temps, passer de l'une à l'autre à tout moment, et chaque langue garde sa propre progression, son propre niveau (de A1 à C1) et son propre objectif : voyage, vie quotidienne, travail, études ou conversation. Le vocabulaire est classé par objectif et par niveau, donc un élève qui apprend pour l'école commence par les mots de l'école, à son niveau, pas par des phrases de voyage.

**Vérifier au lieu de faire confiance.** Pour chaque mot, il y a trois choix : « je ne sais pas », « je ne suis pas sûre », « je sais ». Mais il faut vérifier si l'utilisateur sait vraiment, ou s'il veut seulement terminer vite. Après les cartes, il y a donc un exercice d'association, pour reconnaître le sens des mots, puis un exercice où l'on donne la traduction et l'utilisateur doit écrire l'original. C'est le principe du rappel actif : on retient mieux ce qu'on a dû produire soi-même que ce qu'on a seulement relu. Ces exercices testent la compréhension réelle, pas un geste par erreur ou l'envie de finir le thème rapidement.

**Un examen qui bloque, et qui renvoie au bon endroit.** À la fin d'un thème, il y a un examen : si on ne le réussit pas, on ne peut pas passer à l'étape suivante. Si l'examen montre qu'on bloque sur un contenu précis, on retourne réapprendre ce cours-là, jusqu'à réussir. L'idée vient d'un constat simple : sans vérification, on avance dans l'application sans avancer dans la langue.

**Le nom s'apprend avec son article.** Dans les questions de vocabulaire, un nom doit être écrit avec son article défini ou indéfini, parce qu'il a un genre et un nombre. Un adjectif n'a pas d'article. Si on écrit le nom sans article, l'utilisateur peut confondre les classes de mots. Même si l'utilisateur sait qu'il faut dire « un café » et écrit seulement « café », c'est compté comme faux : cela lui montre que ce mot est un nom, et il apprend le genre en même temps que le mot.

**Apprendre dans des phrases qui comptent.** Le module « Scènes célèbres » propose de grandes phrases de la littérature, classées par niveau, qu'on peut démonter mot à mot : on touche un mot, on voit son sens, on l'entend, puis on réécrit la phrase entière. Une phrase qu'on a comprise morceau par morceau, dans son contexte, se retient autrement qu'une liste de mots isolés.

## Ce que j'ai testé, et retiré

J'ai essayé d'ajouter une notation automatique de la prononciation : l'utilisateur répétait la phrase, et l'application donnait un score. Je l'ai testée moi-même, le résultat n'était pas fiable, et je l'ai retirée. Un score faux est pire que pas de score : il donne une confiance ou un découragement qui ne reposent sur rien. Je préfère un prototype plus petit mais honnête sur ce qu'il sait faire.

## Limites assumées et suite

Le périmètre est volontairement réduit : c'est un prototype qui sert à valider ces choix de conception, pas un cours complet. Si un utilisateur part de zéro et veut aller jusqu'au niveau C1, le contenu actuel ne va pas assez loin, et il devra être approfondi niveau par niveau.

Je ne parle pas toutes les langues que j'ai choisies, donc je ne peux pas toujours savoir ce qui est idiomatique et ce qui ressemble à une traduction mot à mot. Le principe « même contenu pour toutes les langues maternelles » ne vaut que si la qualité suit : la suite du projet, c'est une relecture par des locuteurs natifs de chaque langue.

Mon idée de départ allait plus loin : de courts extraits audio ou vidéo, de moins d'une minute, avec transcription, où l'on touche un mot inconnu pour voir sa classe grammaticale, son sens et des exemples, puis un exercice d'écoute et de répétition (*shadowing*) dont les phrases seraient réutilisées dans l'entraînement de conversation. Les fichiers seraient trop lourds et il faudrait des connexions externes : c'est la direction que je veux explorer ensuite, en commençant par comprendre comment la mémoire et l'attention fonctionnent vraiment. C'est exactement ce que je veux étudier.
