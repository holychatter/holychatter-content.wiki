Pour ajouter une information textuelle qui sera réutilisée par l'agent Holy Chatter.<br/>
Vous devez d'abord aller dans la page de gestion du contenu, disponible en cliquant sur le bouton **Voir le contenu** de la page d'accueil.<br/>
![](https://holychatter.com/doc/voir_le_contenu_bouton.png)

Puis vous devez **vous identifier**.<br/>
Si vous n'avez pas encore de compte suivez le tutoriel pour [créer un compte](https://github.com/holychatter/holychatter-content/wiki/Cr%C3%A9er-un-compte).<br/>
Si vous en avez déjà un compte vous devez vous y [connecter](https://github.com/holychatter/holychatter-content/wiki/Se-connecter-%C3%A0-son-compte).

Ensuite vous devez **aller sur un fichier de contenu**, 2 niveaux sous le dossier Ressources/.<br/>
![](https://holychatter.com/doc/fichier_de_conenu.png)

Cliquez ensuite sur la croix pour **ajouter une ressource**.<br/>
![](https://holychatter.com/doc/add.png)

Une fenêtre va alors s'afficher. Sélectionnez **Information** pour le champ "Type de ressource", puis cliquez sur **Suivant**.<br/>
![](https://holychatter.com/doc/ajouter_une_information.png)
<br/><br/>

A ce stade vous pouvez **ajouter votre texte**.
* Remplissez le champs **Nom** avec le titre que vous voudrez donner à la ressource. Ce champs ne sera pas pris en compte par l'agent conversationnel.
* Remplissez le champs **Déclencheurs** en revenant à la ligne pour chaque phrase. Si l'utilisateur écrit une de ces phrases, l'agent conversationnel réagira avec le texte écrit dans le champs "Information" qui suit.
* Remplissez le champs **Information** avec le texte que vous voulez que l'agent conversationnel prenne en considération. Il pourra s'en servir pour répondre à des questions par exemple ou parce que une des phrases du champs "Déclencheurs" à été écrite par l'utilisateur. Si vous voulez que le texte soit restitué tel quel sans reformulation, vous devez l'écrire entre guillemets. L'agent conversationnel ne va pas essayer de comprendre le texte ou la partie du texte qui est entre guillemets.

Ci-dessous un exemple avec une phrase à comprendre par l'agent conversationnel :<br/>
![](https://holychatter.com/doc/ex_phrase_a_comprendre.png)

Ci-dessous un exemple avec un texte qui n'est pas analysée par l'agent conversationnel mais qui peut être déclenché par si l'utilisateur dit une phrase particulière :<br/>
![](https://holychatter.com/doc/ex_texte_avec_declencheurs.png)

* Cliquez sur **Références** pour ajouter des références bibliques ou du catéchisme de l'église catholique en lien avec le texte.
* Cliquez sur **Ajouter** pour valider et ajouter le texte.
<br/>

Merci vous venez d'ajouter un texte !<br/>
Mais ce n'est pas fini !<br/>
Vous devez maintenant [vérifier que cet ajout n'a pas causé une regression](https://github.com/holychatter/holychatter-content/wiki/V%C3%A9rifier-qu'il-n'y-a-pas-de-r%C3%A9gressions).<br/>
Puis nous vous invitons à [ajouter des tests en rapport avec le texte que vous venez d'ajouter](https://github.com/holychatter/holychatter-content/wiki/Ajouter-des-tests).


