**Mettre à jour les infos et la page de votre Défi**

Les données modifiables sur le défi sont le nom du projet, sa description, les noms de vos mentors, la durée et la structure porteuse du défi. 
À la fin du défi, vous pourrez ajouter les chiffres clés et les réalisations du défi mené.

**Les données modifiables et où les trouver :**
- Texte de présentation : [/défis](https://github.com/entrepreneur-interet-general/site-eig/tree/master/_defis)
C'est ici que vous rappeler le contexte du défi, la méthode utilisée, votre apport sur le projet, et les impacts, suites et / ou ouvertures du projet.

- Chiffres clés et description des réalisations : [_data](https://github.com/entrepreneur-interet-general/site-eig/blob/master/_data/defis.yml)
<br>Pour mettre à jour les informations sur vos réalisations, éditer la page _data, rechercher le nom de votre défi puis ajouter 3 ou 4 _ chiffres clés_ représentatifs du projet, et _les livrables du défi_, qui pointent vers les réalisations (idéalement entre 2 et 6 livrables).
Le code ci-dessous est à saisir à la suite des données _mentors_. Pour les réalisations, le code doit indiquer l'emplacement de vos réalisations, déjà en ligne ou le lien de vos documents chargés dans le dossier docs/DIG_Livrables pour les pdf.
<br>`key_figures:`
<br>`  - amount: 00`
<br>`  - description: "quelque chose"`
<br>`projects:`
<br>`  - image: img/realisations/2019/NomduDefi_NomDuLivrable_AAAA`
<br>`  - title: "Titre du livrable"`
<br>`  - description: "Description synthétique du livrable et ce qu'il présente"`
<br>`  - url: https://entrepreneur-interet-general.etalab.gouv.fr/docs/DIG_livrables/NomduDefi_NomDuLivrable_MMAAAA`
<br>`  - call_to_action: "Nom du bouton"`

- Vignettes des réalisations : [img/realisations/2019](https://github.com/entrepreneur-interet-general/site-eig/tree/master/img/realisations/2019)
<br>format jpg ou png de 700x400px nommé : NomduDefi_NomDuLivrable_AAAA _sans accents, ni espaces_

- Réalisations et livrables : [docs/DIG_livrables](https://github.com/entrepreneur-interet-general/site-eig/tree/master/docs/DIG_livrables)
<br>Vous pouvez charger des pdf des livrables, en version compressée, et nommé : NomduDefi_NomDuLivrable_MMAAAA





