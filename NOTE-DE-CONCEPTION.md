# Verba Viva — Note de conception

*Chia-Yun Chang — prototype conçu par moi, réalisé avec l'aide d'outils d'IA*
*Démo : https://ariel-chiayun.github.io/verba-viva/*

## Le problème que je connais de l'intérieur

Je suis arrivée en France avec le chinois comme langue maternelle, et j'apprends le français pour l'école. Bien sûr, il faut savoir communiquer à l'oral, mais dans des matières comme la philosophie, j'ai besoin d'un vocabulaire et d'usages précis, par exemple *la problématique*. C'est pour ce besoin-là que j'ai essayé beaucoup d'applications et de sites d'apprentissage des langues. Et c'est là que je me suis heurtée à leurs limites.

La première, je l'ai vécue directement : l'objectif affiché n'est pas respecté. Même quand je choisis l'objectif « études », Duolingo comme les autres continuent de me proposer des contenus du quotidien, et je n'atteins pas le niveau dont j'ai besoin pour l'école. La deuxième limite concerne la langue de départ : dans beaucoup d'applications, le contenu accessible depuis l'anglais est plus riche et plus soigné que depuis les autres langues. Si je veux apprendre le finnois depuis le français, par exemple, je ne trouve presque rien : la plupart des applications partent de l'anglais, ou du finnois lui-même. La troisième limite, enfin : en dehors des cours particuliers avec un vrai professeur, les applications gratuites atteignent vite leur plafond. Elles donnent du vocabulaire ou des phrases courtes, et pour vraiment retenir, il ne reste que l'autodiscipline. Or beaucoup de gens n'ont pas cette capacité.

Verba Viva est ma réponse à ces trois limites. Elle est gratuite aussi, donc ce n'est pas le prix qui la distingue : c'est que l'objectif choisi change réellement le contenu, et que la progression est vérifiée au lieu d'être supposée. Voici comment.

## Mes choix de conception

**La langue maternelle d'abord.** Puisque la langue de départ décide souvent de la qualité du contenu, la première question de Verba Viva demande la langue maternelle, et toute l'interface bascule dans cette langue. Partir de sa langue maternelle ne devrait pas décider de ce qu'on peut apprendre.

**Plusieurs langues en parallèle, chacune à son niveau et avec son objectif.** On peut apprendre plusieurs langues en même temps, passer de l'une à l'autre à tout moment, et chaque langue garde sa propre progression, son propre niveau (de A1 à C1) et son propre objectif : voyage, vie quotidienne, travail, études ou conversation. Le vocabulaire est classé par objectif et par niveau, donc un élève qui apprend pour l'école commence par les mots de l'école, à son niveau, pas par des phrases de voyage. C'est la réponse directe au problème que je vivais : l'objectif choisi change vraiment ce qu'on apprend.

**Vérifier au lieu de faire confiance.** Reste la question de la rétention : comment savoir si on a vraiment appris ? Pour chaque mot, il y a trois choix : « je ne sais pas », « je ne suis pas sûre », « je sais ». Mais il faut vérifier si l'utilisateur sait vraiment, ou s'il veut seulement terminer vite. Après les cartes, il y a donc un exercice d'association, pour reconnaître le sens des mots, puis un exercice où l'on donne la traduction et l'utilisateur doit écrire l'original. C'est le principe du rappel actif : on retient mieux ce qu'on a dû produire soi-même que ce qu'on a seulement relu. Ces exercices testent la compréhension réelle, pas un geste par erreur ou l'envie de finir le thème rapidement.

**Un examen qui bloque, et qui renvoie au bon endroit.** Cette vérification va jusqu'au bout du thème : à la fin, il y a un examen, et si on ne le réussit pas, on ne peut pas passer à l'étape suivante. Si l'examen montre qu'on bloque sur un contenu précis, on retourne réapprendre ce cours-là, jusqu'à réussir. L'idée vient d'un constat simple : sans vérification, on avance dans l'application sans avancer dans la langue.

**Le nom s'apprend avec son article.** Dans les questions de vocabulaire, un nom doit être écrit avec son article défini ou indéfini, parce qu'il a un genre et un nombre. Un adjectif n'a pas d'article. Si on écrit le nom sans article, l'utilisateur peut confondre les classes de mots. Même si l'utilisateur sait qu'il faut dire « un café » et écrit seulement « café », c'est compté comme faux : cela lui montre que ce mot est un nom, et il apprend le genre en même temps que le mot.

**Apprendre dans des phrases qui comptent.** Enfin, tout ne passe pas par des cartes de vocabulaire. Le module « Scènes célèbres » propose de grandes phrases de la littérature, classées par niveau, qu'on peut démonter mot à mot : on touche un mot, on voit son sens, on l'entend, puis on réécrit la phrase entière. Une phrase qu'on a comprise morceau par morceau, dans son contexte, se retient autrement qu'une liste de mots isolés.

## Ce que les premiers utilisateurs m'ont appris

Ces choix ne sont pas restés théoriques : sept personnes ont essayé le prototype, dont des locuteurs natifs du chinois, de l'espagnol, de l'allemand et du français. Trois d'entre eux, qui parlent aussi très bien français (niveau B2–C1), ont testé en apprenant le français depuis leur langue maternelle : ils n'ont relevé aucun problème de traduction automatique dans le contenu.

Deux observations ont changé la conception. D'abord, certains utilisateurs voulaient terminer vite : ils regardaient à peine les cartes et passaient à la suite. Eux connaissaient déjà la langue, c'était un test, mais cela m'a fait réfléchir : un vrai apprenant impatient, qui saute les étapes, ne retire rien de la plateforme. C'est de là que vient le système d'examen qui bloque la progression, décrit plus haut. Ensuite, la notation automatique de la prononciation : tous les utilisateurs, moi comprise, l'ont trouvée mauvaise, parce qu'elle n'entendait pas correctement ce qu'on disait. Je l'ai donc retirée. Un score faux est pire que pas de score : il donne une confiance ou un découragement qui ne reposent sur rien. Je préfère un prototype plus petit mais honnête sur ce qu'il sait faire.

## Limites assumées et suite

Le périmètre est volontairement réduit : c'est un prototype qui sert à valider ces choix de conception, pas un cours complet. Si un utilisateur part de zéro et veut aller jusqu'au niveau C1, le contenu actuel ne va pas assez loin, et il devra être approfondi niveau par niveau. Je ne parle pas non plus toutes les langues que j'ai choisies, donc je ne peux pas toujours savoir ce qui est idiomatique et ce qui ressemble à une traduction mot à mot : la suite du projet, c'est une relecture par des locuteurs natifs de chaque langue.

Mon idée de départ allait plus loin : de courts extraits audio ou vidéo, de moins d'une minute, avec transcription, où l'on touche un mot inconnu pour voir sa classe grammaticale, son sens et des exemples, puis un exercice d'écoute et de répétition (*shadowing*) dont les phrases seraient réutilisées dans l'entraînement de conversation. Les fichiers seraient trop lourds et il faudrait des connexions externes : c'est la direction que je veux explorer ensuite, en commençant par comprendre comment la mémoire et l'attention fonctionnent vraiment. C'est exactement ce que je veux étudier.
