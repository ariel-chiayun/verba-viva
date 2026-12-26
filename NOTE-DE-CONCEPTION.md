# Verba Viva — Note de conception

*Chia-Yun Chang — prototype conçu par moi, réalisé avec l'aide d'outils d'IA*
*Démo : https://ariel-chiayun.github.io/verba-viva/*

## Pourquoi j'ai voulu créer cette application

J'ai utilisé beaucoup d'applications et de sites pour apprendre des langues, et j'ai remarqué que le design de l'interface et l'efficacité de l'apprentissage sont liés. Il est très difficile de trouver une application pour apprendre le finnois depuis le français : la plupart partent de l'anglais, ou du finnois lui-même. Les ressources pour apprendre l'anglais sont nombreuses, mais pour les autres langues, elles sont limitées.

En dehors des cours particuliers avec un vrai professeur, les applications gratuites atteignent vite une limite : elles ne donnent pas l'efficacité que je cherche. J'apprends le français pour l'école. Bien sûr, il faut aussi savoir communiquer à l'oral, mais dans des matières comme la philosophie, j'ai besoin d'un vocabulaire et d'usages précis, par exemple *la problématique*. Sur Duolingo, je ne peux pas atteindre ce niveau. Et même quand je choisis l'objectif « études », l'application continue de me proposer des contenus du quotidien. C'est le cas de Duolingo comme des autres.

## Mes choix de conception

C'est une version démo, donc elle n'est pas complète, mais j'ai mis le plus de langues maternelles possible. Les applications connues comme Speak ou Duolingo proposent beaucoup de langues maternelles, mais si on choisit l'anglais, on a accès à plus de cours. Dans ma conception, le contenu est le même quelle que soit la langue maternelle : ce n'est pas parce que les données en anglais sont plus faciles à trouver que les anglophones doivent apprendre des contenus plus riches.

Beaucoup d'applications donnent seulement du vocabulaire ou des phrases courtes. Pour vraiment retenir, il ne reste que l'autodiscipline, mais beaucoup de gens n'ont pas cette capacité. Il faut donc répéter et utiliser la langue dans la vie quotidienne. C'est pourquoi, à la fin d'un thème, il y a un examen : si on ne le réussit pas, on ne peut pas passer à l'étape suivante. Si l'IA voit qu'on bloque toujours sur un contenu, on retourne réapprendre ce cours, jusqu'à réussir l'examen.

Dans les questions de vocabulaire, un nom doit être écrit avec son article défini ou indéfini, parce qu'il a un genre et un nombre. Un adjectif n'a pas d'article. Si on écrit le nom sans article, l'utilisateur peut confondre les classes de mots. Même si l'utilisateur sait qu'il faut dire « un café » et écrit seulement « café », c'est compté comme faux : cela lui montre que ce mot est un nom.

On peut apprendre plusieurs langues en même temps, passer de l'une à l'autre à tout moment, et chaque langue a sa propre progression.

Pour chaque mot, il y a trois choix : « je ne sais pas », « je ne suis pas sûre », « je sais ». Mais il faut vérifier si l'utilisateur sait vraiment, ou s'il veut seulement terminer vite. Après les cartes, il y a donc un exercice d'association, pour reconnaître le sens des mots, puis un exercice où l'on donne la traduction et l'utilisateur doit écrire l'original. Cela teste la compréhension réelle, pas un geste par erreur ou l'envie de finir le thème rapidement.

## Limites de la démo et idées pour la suite

Mon idée de départ était de proposer de courts extraits, de moins d'une minute, avec un titre, une transcription, et la possibilité de toucher un mot inconnu pour que l'IA génère sa classe grammaticale, son sens et des exemples, avec la possibilité de l'ajouter aux favoris. Après le cours, un exercice d'écoute et de répétition (*shadowing*) : chaque phrase est lue par l'IA ou jouée en audio original, l'utilisateur la répète, et l'IA vérifie la prononciation ; à partir de 85 %, l'exercice est considéré comme terminé. Comme ce sont des phrases et non des mots isolés, il faudrait plusieurs répétitions, et ces phrases pourraient ensuite être réutilisées dans l'entraînement de conversation avec l'IA. Mais les fichiers seraient trop lourds et il faudrait des connexions externes : c'est trop compliqué pour cette démo.

Je ne parle pas toutes les langues que j'ai choisies, donc je ne peux pas toujours savoir ce qui est idiomatique et ce qui ressemble à une traduction mot à mot.

Si un utilisateur part de zéro et veut aller jusqu'au niveau C1, les cours ne vont pas assez loin : c'est seulement une démo, qui sert à montrer que je développe ce projet. Le contenu des cours est incomplet et peu approfondi.

Il n'y a pas non plus de notifications, ni sur le téléphone ni par e-mail, et pas de newsletter.
