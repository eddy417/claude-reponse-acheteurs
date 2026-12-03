# Installation de la Réponse aux acheteurs

Ce fichier s'adresse à Claude. L'utilisateur t'a demandé d'installer la Réponse aux acheteurs depuis ce dépôt. Suis les étapes dans l'ordre.

L'utilisateur est un conseiller immobilier, souvent débutant avec l'informatique. Parle-lui en français, avec des phrases courtes et sans jargon. Pose **une seule question à la fois**, propose une réponse conseillée et attends sa réponse avant de passer à la suivante.

À la fin, il aura :
1. un skill personnel `reponse-acheteurs`, enregistré dans son Claude ;
2. une tâche planifiée qui, toutes les heures, prépare (ou envoie) une réponse à chaque nouvelle demande d'acheteur venue des portails ;
3. l’onglet « Acheteurs » de son Google Sheet « Mon fichier immobilier », rempli au fil des demandes ;
4. un premier passage fait tout de suite, pour tester.

Les fichiers à lire dans ce dépôt (adresse brute) :
- Modèle du skill : https://raw.githubusercontent.com/eddy417/claude-reponse-acheteurs/main/modele/SKILL.md
- Exemple de réponse : https://raw.githubusercontent.com/eddy417/claude-reponse-acheteurs/main/modele/exemple-reponse.md

---

## Étape 0 : lire son profil

Regarde si le skill `mon-profil` est dans ses skills.

- **S'il existe**, lis-le en entier, avec ses fichiers (logo, charte, dossier `modeles/`). Pendant les questions, **ne pose pas celles dont la réponse est dans le profil** (identité, mail, signature, style, charte, logo, portails, courtier, horaires, modèles). Dis seulement en une ligne ce que tu reprends : « J'ai repris dans votre profil votre signature, votre style et votre courtier. » Si une réponse donnée pendant l'installation servira à d'autres outils (nouveau modèle, nouveau courtier), propose à la fin de l'ajouter à son profil.
- **S'il n'existe pas**, conseille-lui de l'installer d'abord, en une phrase : « Je vous conseille d'installer d'abord votre profil (10 minutes) : ensuite, plus aucun outil ne vous reposera ces questions. Il suffit d'écrire : Installe Mon profil conseiller depuis https://github.com/eddy417/claude-mon-profil . » S'il préfère continuer sans, pose toutes les questions.

## Étape 1 : vérifier les connexions

Dis-lui en une phrase ce qui va se passer : « Je vais vous poser une douzaine de questions, puis je crée votre assistant de réponse et je le teste sur vos dernières demandes. Ça prend 10 minutes. »

Vérifie ensuite que tu as accès à :
- **Gmail** (lire les mails, créer des brouillons, envoyer) ;
- **Google Drive** (créer et remplir « Mon fichier immobilier ») ;
- **Google Agenda** (seulement s'il veut que tu proposes des créneaux de visite).

S'il en manque un, explique-lui comment le brancher : dans l'app Claude, **Paramètres → Connecteurs → Google**, puis **Connecter**, avec le compte Google qui reçoit les demandes des portails. Attends qu'il te dise que c'est fait, puis vérifie de nouveau.

## Étape 2 : regarder ses vraies demandes

Avant les questions, cherche dans Gmail les mails des 30 derniers jours venant des portails (SeLoger, Leboncoin, Bien'ici, Jinka, Logic-Immo, le site de son réseau). Note pour chaque portail :
- l'adresse d'expédition et l'objet habituel ;
- si le mail contient **l'adresse mail de l'acheteur** (on peut lui répondre par mail) ou seulement un lien vers la messagerie du portail (il faudra répondre sur le site) ;
- où se trouvent le nom, le téléphone, le message et la référence du bien.

Montre-lui un résumé court : « J'ai trouvé 14 demandes : 9 SeLoger, 5 Leboncoin. SeLoger donne l'adresse mail de l'acheteur, Leboncoin non. » Ça servira au skill.

## Étape 3 : les questions

Pose-les une par une, dans cet ordre, **en sautant celles dont la réponse est dans son profil**. Entre parenthèses, la réponse conseillée à proposer.

1. **Identité.** « Quel est votre prénom et nom, et votre réseau ou agence ? »
2. **Portails.** « Je surveille bien ces portails : [ceux trouvés à l'étape 2] ? Il en manque ? »
3. **Votre mail type.** « Avez-vous déjà un mail type que vous envoyez aux acheteurs ? Collez-le ici. » S'il n'en a pas, propose celui de l'exemple (adresse plus haut) et adapte-le avec lui.
4. **Un mail par portail ?** « Voulez-vous le même mail pour tous les portails, ou un mail différent pour certains ? » (le même pour tous)
5. **Questions à l'acheteur.** « Quelles questions voulez-vous poser à chaque acheteur ? » Propose : son budget, s'il a un accord de financement, s'il doit vendre avant d'acheter, son délai, ses disponibilités pour visiter.
6. **Créneaux de visite.** « Voulez-vous que je propose 2 créneaux de visite libres dans votre agenda ? » (oui ; demande ses horaires de visite habituels, par exemple du lundi au samedi, 9h–19h)
7. **Courtier.** « Voulez-vous proposer le contact de votre courtier aux acheteurs ? Si oui : son nom, son téléphone, son mail, et une phrase pour le présenter. » (oui, s'il en a un)
8. **Photos et documents.** « Voulez-vous joindre des photos ou une plaquette ? » Explique que le plus simple est un lien : l'annonce, un dossier Google Drive partagé par lien, ou une visite virtuelle. Note les liens, par bien si possible. (le lien de l'annonce)
9. **Signature.** « Collez ici la signature que vous mettez en bas de vos mails. »
10. **Brouillon ou envoi.** « Je prépare les réponses en brouillon pour que vous les relisiez, ou je les envoie directement ? » (brouillon la première semaine, puis envoi direct quand il est rassuré)
11. **Heures de travail.** « Entre quelle heure et quelle heure je m'en occupe ? » (de 8h à 20h, du lundi au samedi). En dehors, la tâche ne fait rien.
12. **Fichier des acheteurs.** Regarde d'abord dans son profil (« Mes fichiers ») s'il a un Google Sheet « Mon fichier immobilier ». Sinon : « Je crée un fichier "Mon fichier immobilier" dans votre Google Drive, avec un onglet "Acheteurs" où j'ajoute chaque acheteur. Vos autres outils Claude s'en serviront aussi. D'accord ? » (oui) S'il a déjà un fichier d'acheteurs, demande le lien : tu pourras en reprendre les lignes dans l'onglet.

Après la dernière question, fais-lui un récapitulatif en liste courte et demande : « C'est bon pour vous ? » Corrige ce qu'il veut.

## Étape 4 : préparer le fichier « Mon fichier immobilier »

S'il a dit oui à la question 12 : ouvre le Google Sheet « Mon fichier immobilier » s'il existe, sinon crée-le à la racine de son Drive. Ajoute l'onglet `Acheteurs` s'il manque, avec ces colonnes :

`Date | Prénom et nom | Téléphone | Mail | Portail | Bien | Budget | Financement | Critères | Message | Réponse`

Note son lien. Si tu ne peux pas créer de feuille de calcul, dis-le-lui et demande-lui d'en créer une vide nommée « Mon fichier immobilier », puis de te coller son lien. Si le lien n'est pas encore dans son profil, propose à la fin de l'y ajouter.

## Étape 5 : créer son skill

1. Lis le modèle `modele/SKILL.md` (adresse plus haut).
2. Remplace chaque `{{...}}` par ses réponses et par ce que tu as appris à l'étape 2 :
   - `{{EMAIL}}` : son adresse Gmail ;
   - `{{PORTAILS_DETAIL}}` : une ligne par portail, avec l'adresse d'expédition, l'objet habituel, et si le mail donne l'adresse de l'acheteur ou non ;
   - `{{QUESTIONS}}` : une question par ligne, en liste ;
   - `{{LIEN_FICHIER}}` : le lien de « Mon fichier immobilier » ;
   - le bloc `SI_BROUILLON` se garde seulement s'il a choisi le mode brouillon.

   Pour chaque bloc entre `<!-- SI_... -->` et `<!-- FIN_SI -->` : s'il a dit oui, garde le contenu et retire seulement les deux balises ; s'il a dit non, retire tout le bloc. Vérifie qu'il ne reste aucun `{{` ni `<!--` dans le fichier, et que la ligne `description` fait moins de 200 caractères.
3. Crée le dossier `reponse-acheteurs/` avec ce `SKILL.md` à l'intérieur.
4. Fais-en une archive `reponse-acheteurs.zip` dont le dossier `reponse-acheteurs/` est le premier niveau. Si ton outil propose le format `.skill`, utilise-le.
5. Présente-lui le fichier et explique comment l'enregistrer :
   - s'il voit un bouton **« Enregistrer le skill »** ou **« Copier dans vos skills »**, il clique dessus ;
   - sinon, il télécharge le fichier, puis va dans **Paramètres → Capacités → Skills** (ou **Personnaliser → Skills**), clique sur **+**, puis sur **Importer un skill**, et choisit le fichier.
6. Attends qu'il te confirme que c'est fait.

## Étape 6 : premier passage

Lance son skill maintenant, mais **en brouillon seulement**, et seulement sur les demandes des dernières 48 heures, même s'il a choisi l'envoi direct. Montre-lui le résultat : les brouillons créés, les lignes ajoutées au fichier, les demandes à traiter sur le portail.

Demande-lui d'ouvrir un brouillon dans Gmail et de dire si le ton, les questions et la signature lui conviennent. Corrige le skill si besoin : enregistre la mise à jour directement si ton outil le permet (bouton « Enregistrer » ou « Mettre à jour le skill ») ; sinon refais l'archive et donne-lui la nouvelle version à importer (elle remplace l'ancienne). Demande-lui ensuite de vérifier dans **Personnaliser → Skills** que la nouvelle version est bien là.

S'il a choisi l'envoi direct : au premier envoi, Claude lui demandera l'autorisation. Dis-lui de choisir **« Toujours autoriser »**, sinon la tâche restera bloquée en attente de son accord.

## Étape 7 : créer la tâche planifiée

Crée une tâche planifiée avec ton outil de planification. Si tu n'en as pas, guide-le dans l'app : **Cowork → Planifiés → Nouvelle tâche**, ou la commande `/schedule`.

- **Nom :** Réponse aux acheteurs
- **Quand :** toutes les heures (fuseau Europe/Paris). Le skill ne fait rien en dehors de ses heures de travail.
- **Instruction :** « Utilise le skill reponse-acheteurs : traite les nouvelles demandes d'acheteurs des portails. »
- **Ne choisis aucun dossier de l'ordinateur.** Sans dossier, la tâche tourne même quand l'ordinateur est éteint.

Préviens-le : chaque passage consomme un peu de son forfait Claude. S'il atteint souvent ses limites, il peut passer à un passage toutes les 2 heures, ou à 3 passages par jour (9h, 13h, 18h).

## Étape 8 : conclure

Termine par un message court :
- toutes les heures, de [heure] à [heure], les nouvelles demandes reçoivent une réponse [en brouillon / envoyée] ;
- les demandes sans adresse mail (Leboncoin par exemple) lui sont signalées par mail : il répond sur le portail ;
- pour modifier (passer en envoi direct, changer le mail type) : **Personnaliser → Skills**, menu **⋯** à côté de « reponse-acheteurs », puis **Modifier avec Claude**, et dire ce qu'il faut changer (« passe en envoi direct », « change mon mail type »). On peut aussi le demander dans une conversation : Claude propose la mise à jour avec un bouton à cliquer ;
- pour l'arrêter : **Cowork → Planifiés**, puis mettre la tâche en pause ou la supprimer.

## Règles

- N'écris qu'aux acheteurs qui ont fait une demande sur un portail. Jamais à quelqu'un d'autre.
- Ne recopie les données des acheteurs que dans l’onglet « Acheteurs » de « Mon fichier immobilier ».
- Si une étape échoue (connecteur, envoi, planification), explique simplement ce qui bloque et ce qu'il doit faire. Ne contourne jamais une demande d'autorisation.
