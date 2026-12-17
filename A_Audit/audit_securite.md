# Partie A – Audit de sécurité du robot de Julien

Sources : fiche d'exploitation (annexe 1) et `journal_robot_julien.csv` (1 633 lignes, 2 au 27/11/2026).
Gravité : 1 = faible, 2 = moyenne, 3 = grave.

| # | Faille | Preuve (fiche ou colonne du journal) | Risque | Gravité | Mesure corrective |
|---|---|---|---|---|---|
| 1 | Mot de passe ERP écrit en clair dans le flux | Fiche : `mdp = "Sodexel2024!"` | Toute personne qui ouvre ou copie le flux obtient un accès administrateur à l'ERP | 3 | Stocker l'identifiant dans un coffre-fort (Gestionnaire d'identifiants Windows, actifs Orchestrator) ; jamais dans le flux |
| 2 | Mot de passe partagé : Paul se connecte avec le compte de Julien | Fiche : « Paul se connecte avec mon mot de passe » | Usurpation d'identité ; impossible de savoir qui a fait quoi (non-répudiation) | 3 | Compte de service propre au robot ; comptes nominatifs pour les humains ; procédure de relance documentée |
| 3 | Données bancaires (IBAN) en clair dans le journal | **Colonne `IBAN_Fournisseur`** : IBAN complet sur les 1 633 lignes | Fuite de données bancaires, fraude au changement d'IBAN, non-conformité RGPD | 3 | Ne journaliser que l'identifiant de la facture et le statut ; masquer si besoin (FR76 **** 729) ; purger l'historique existant |
| 4 | Le robot tourne sous un compte personnel | **Colonne `Utilisateur`** = `j.martin` sur 100 % des lignes ; fiche | Actions du robot indiscernables de celles de Julien ; robot arrêté si le compte est désactivé (départ, congés) | 2 | Compte de service dédié (ex. `svc_rpa_factures`), sans session interactive |
| 5 | Droits administrateur sur l'ERP | Fiche : « droits administrateur de l'ERP » | Principe du moindre privilège violé : un bug ou un vol d'identifiant permet de tout modifier | 3 | Rôle limité à « saisie des factures fournisseurs » |
| 6 | Mot de passe jamais changé depuis 2024 | Fiche | Un mot de passe ancien et partagé a plus de chances d'être connu | 2 | Rotation régulière, gérée par le coffre-fort |
| 7 | Modification directement en production, sans test ni gestion de versions | Fiche (20/11) ; **colonne `Version`** : `0.9-patch-julien` à partir du 23/11 | Régression non détectée, pas de retour arrière possible, version non validée | 2 | Environnement de recette, numéro de version, validation avant mise en production |
| 8 | Journal sur le bureau, « nettoyé de temps en temps » | Fiche | Preuves effacées ou modifiées ; pas de durée de conservation ; fichier lisible par tous | 2 | Journal centralisé, en écriture seule pour le robot, durée de conservation définie |
| 9 | Aucun contrôle des factures avant saisie | Fiche ; **colonne `Message_Erreur`** : 48 « Refus ERP : n° de commande obligatoire » | Factures invalides ou de fournisseurs non autorisés envoyées à l'ERP ; risque de fraude | 2 | Appliquer les règles R1 à R4 avant toute saisie |
| 10 | Factures saisies deux fois | **Colonnes `N_Facture` + `Resultat`** : 8 factures en « Succès » deux fois (43 432,78 € HT) | Double paiement fournisseur | 3 | File d'attente avec statut ; une facture n'est jamais ajoutée deux fois |
| 11 | Échecs jamais repris | Fiche ; **colonne `Message_Erreur`** : 220 « Élément introuvable » du 18 au 20/11 (219 factures), dont 217 jamais ressaisies | Factures perdues, retards de paiement, pénalités | 2 | Statut « Exception système » et reprise automatique (3 tentatives max) |
| 12 | Robot sur le poste personnel, allumé la nuit | Fiche | Accès physique non contrôlé ; point unique de défaillance | 1 | Machine ou VM dédiée, session verrouillée, exécution sans surveillance |

## Les 3 failles à corriger en premier

1. **Identifiants (failles 1, 2 et 5)** : un mot de passe administrateur en clair et partagé donne un accès total à l'ERP. C'est la faille la plus grave, et la correction est rapide (coffre-fort et compte de service à droits limités).
2. **IBAN dans les journaux (faille 3)** : la fuite est déjà en cours, sur 1 633 lignes, dans un fichier posé sur un bureau. Il faut arrêter d'écrire les IBAN et purger l'existant.
3. **Doublons (faille 10)** : 8 factures saisies deux fois, soit 43 432,78 € HT de risque de double paiement en 4 semaines. C'est une perte financière directe ; la file d'attente de la partie C la supprime.
