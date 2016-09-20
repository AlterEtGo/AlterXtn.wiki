##En tant qu'administrateur technique, je dois pouvoir :

- initialiser le système avec le président d'Alter&Go Groupe et la liste de BU (business units opérationnelles d'Alter&Go Groupe).

##En tant que Président d'Alter&Go Groupe, je dois pouvoir :

- ouvrir une nouvelle BU
- fermer une BU
- nommer un nouveau Président de BU à la tête d'une BU
- nommer un nouvau HR Manager
- nommer un nouveau Finances Manager

####En tant que Président d'Alter&Go Groupe et Président de BU ,  je suis automatiquement un Contract Manager.

##En tant que Contract Manager, je doit pouvoir :

- nommer d'autres Contract Manager
- ouvrir une proposition de contrat client dans n'importe quelle BU
- prévoir de facturer mensuellement par le biais de cette proposition de contrat client :
	- une prestation honoraire
	- un livrable outsourcé
	- un produit
- ajuster la probabilité de signature de cette proposition
- informer le système que la proposition de contrat a été acceptée par le client
- avoir l'autorité exclusive des informations de mon contrat
- avoir la responsabilité exclusive des frais refacturables qui seront affectés à mon contrat
- prévoir mensuellement la facturation client d'un contrat et de ces composants ( prestations honoraires, prestation outsourcée, produits )
- envoyer mensuellement mes décisions de facturation client d'un contrat et de ses composants au Finances Director
- affecter des ressources à la production d'un projet honoraire
- définir le prix de vente journalier d'une ressource sur un projet honoraire
- prévoir la facturation prévisionnelle d'une ressource sur un projet honoraire au mois le mois, aec un de gré de granularité de 0.25 jours
- prévoir la charge de travail prévisionnelle d'une ressource sur un projet honoraire au mois le mois, avec un degré de granularité de 0.25 jours
- amender le contrat pour en modifier le budget global, le prix de vente d'une ressource sur projet honoraire, le prix de vente d'un livrable outsourcé, le prix de vente et/ou la quantité de produits du contrats


###En tant que Contract Manager, je ne dois pas pouvoir :

- ouvrir un contrat qui ne vendrait pas de projet honoraire
- facturer autre chose qu'un contrat
- facturer un contrat si la proposition n'a pas été acceptée
- envoyer mensuellement mes décisions de facturation client d'un contrat et de ses composants au Finances Director sans y avoir joint les consignes comptable
- modifier le prix de vente d'une ressource sur projet honoraire dès lors que la proposition de contrat a été acceptée ou que le contrat n'ait été amendé



##En tant que HR Manager je dois pouvoir :

- ajouter un salarié aux effectifs d'une BU
- sortir un salarié des effectifs d'une BU
- tenir à jour les informations juridiques et sociales d'un salarié
- avoir autorité sur les absences
- imposer des absences à un salarié ou un groupe de salarié
- pouvoir consituter des groupes de salariés
- structurer la globalité de l'effectif en arborescence hiérarchique et y déléguer la responsabilité de la prise de décisions sur demande d'absences
- avoir autorité sur les évaluations 
- structurer la globalité de l'effectif en arborescence hiérarchique et y déléguer la responsabilité de la prise de décisions sur évaluations
- affecter un salarié aux effectifs des ressources de sa BU

##En tant que Salarié, je dois pouvoir :

- avoir l'exclusive autorité de mon compte rendu d'activité
- prétendre au remboursement de frais par l'établissement d'une note de frais
- poser une demande d'absences
- consulter l'historique de mes évaluations

###

###En tant que Finances Director je dois pouvoir

- clôturer comptablement un mois
- Etablir une facture honoraire client
- Etablir une facture de charge à un client (frais+produits+presta_outsourcée)


