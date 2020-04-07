**Mettre à jour les infos et la page de votre Défi**

Les données modifiables sur le défi sont le nom du projet, sa description, les noms de vos mentors, la durée et la structure porteuse du défi. 
À la fin du défi, vous pourrez ajouter les chiffres clés et les réalisations du défi mené.

**Les données modifiables et où les trouver :**
- Texte de présentation : [/défis](https://github.com/entrepreneur-interet-general/site-eig/tree/master/_defis)

- Chiffres clés et description des réalisations : [https://github.com/entrepreneur-interet-general/site-eig/blob/master/_data/defis.yml]
Pour mettre à jour le fichier _data, rechercher le nom de votre défi puis ajouter _les chiffres clés_ 3 ou 4, et _les réalisations_, qui pointent vers 3 ou 4 productions. Le code ci-dessous est à saisir à la suite des données _mentors_. Pour les réalisations, le code doit indiquer l'emplacement de vos réalisations, en ligne ou le lien de vos documents chargés dans le dossier docs/DIG_Livrables pour les pdf.
<br>`key_figures:`
<br>`  - amount: 00`
<br>`  - description: "quelque chose"`
`projects:`
`  - image: img/realisations/2019/NomduDefi_NomDuLivrable_AAAA`
`  - title: "Titre du livrable"`
`- description: "Description synthétique du livrable et ce qu'il présente"`
`- url: https://entrepreneur-interet-general.etalab.gouv.fr/docs/DIG_livrables/NomduDefi_NomDuLivrable_MMAAAA`
`- call_to_action: "Nom du bouton"`

`  key_figures:`
    `- amount: 33`
      `description: "millions d'assurés AMELI"`
    `- amount: 28`
      `description: "agents impliqués sur le projet"`
    `- amount: 14`
      `description: "heurs d'immersion terrain"`
    `- amount: 88`
      `description: "entretiens qualitatifs"`
  `projects:`
    `- image:`



- Vignettes des réalisations : [https://github.com/entrepreneur-interet-general/site-eig/tree/master/img/realisations/2019]
format jpg ou png de 700x400px nommé NomduDefi_NomDuLivrable sans accents, ni espaces

- Réalisations et Livrables : [https://github.com/entrepreneur-interet-general/site-eig/tree/master/docs/DIG_livrables]
Vous pouvez charger des pdf des livrables, en version compressé nommé NomduDefi_NomDuLivrable_MMAAAA





