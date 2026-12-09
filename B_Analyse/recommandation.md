# Recommandation au DAF : remplacer le robot de Julien

**Notre recommandation : remplacer le robot, et non le corriger.** Ses défauts ne sont pas des bugs isolés. Ils viennent de son architecture : un robot unique, sans file d'attente, sans reprise et sans contrôle, qui tourne sous un compte personnel.

## Ce que montre le journal (2 au 27 novembre 2026)

- **218 factures perdues en 3 jours.** Le 18/11, l'ERP change un écran. Le robot échoue sur 100 % des factures jusqu'au 20/11, sans alerte, et aucune n'est reprise. Le taux de réussite de la semaine tombe à **41 %**, contre 91 % d'habitude.
- **8 factures saisies deux fois**, soit **43 432,78 € HT** de risque de double paiement en 4 semaines.
- **91 % des timeouts** (75 sur 82) ont lieu le lundi entre 8 h et 9 h. Le robot, surchargé par les 118 factures du lundi, tombe en plein pic de connexions à l'ERP.
- **48 factures refusées** par l'ERP faute de n° de commande : le robot ne contrôle rien avant la saisie.
- **25 s de pause fixe sur 47,9 s** par facture : 11,3 heures perdues sur la période.
- **Sécurité** : mot de passe administrateur en clair et partagé, robot sous le compte personnel de Julien, IBAN complets dans un journal posé sur un bureau.

## Pourquoi corriger ne suffit pas

Corriger le sélecteur, retirer les pauses et masquer les IBAN améliorerait le robot. Mais sans **file d'attente avec statuts**, il ne saura toujours pas reprendre une facture en échec ni éviter de la saisir deux fois. C'est précisément ce qui a coûté le plus cher ce mois-ci.

## La solution proposée

Trois robots spécialisés (Répartiteur, Exécutant, Rapporteur), pilotés par un orchestrateur et reliés par une file d'attente :

- les règles R1 à R4 sont appliquées **avant** la saisie ;
- chaque facture a un statut : une facture en échec technique est reprise automatiquement (3 tentatives au plus), puis confiée à un humain ;
- une facture déjà présente dans la file n'est **jamais** ajoutée une deuxième fois, ce qui supprime les doublons ;
- l'attente porte sur la confirmation de l'ERP, et non sur des pauses fixes ;
- le robot tourne sous un compte de service à droits limités, avec ses identifiants dans un coffre-fort et un journal sans données bancaires.

## Ce que l'on peut en attendre

Sur 4 semaines, le robot actuel affiche un **ROI de 149,5 %** (gain net de 2 690,50 €). Sans la perte de la semaine 3, il aurait atteint **191,9 %** (3 453,50 €). La nouvelle architecture vise ce niveau, sans doublons, et elle peut évoluer robot par robot.
