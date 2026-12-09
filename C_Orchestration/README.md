# Partie C – Orchestrer plusieurs robots

| Fichier | Étape | Contenu |
|---|---|---|
| `architecture.drawio` / `architecture.png` | C1 | Les 4 composants, la file d'attente, les fichiers lus/écrits, le cycle des statuts |
| `R1_Repartiteur.txt` | C2 | Lit factures.xlsx + la file, applique R1 à R4, ajoute les factures absentes |
| `R2_Executant.txt` | C3 | Saisit les lignes « Nouveau » et « Exception système » (< 3 tentatives) dans l'ERP |
| `R3_Rapporteur.txt` | C4 | Produit rapport.xlsx (lignes par statut, taux, factures pour un humain) |
| `Orchestrateur.txt` | C5 | Lance R1 → R2 → R3, journalise, alerte et s'arrête en cas d'échec |

## Préparation

1. Créer `C:\RPA\P7_Orchestration\` et y copier `factures.xlsx`, `formulaire_erp.html` et `file_attente_modele.csv` (dossier `01_Kit`).
2. Edge → extensions → Microsoft Power Automate → Détails → activer **« Autoriser l'accès aux URL de fichier »**.
3. Ouvrir une fois `formulaire_erp.html` dans Edge, puis cliquer sur **Réinitialiser**.

## Coller un flux dans PAD

Nouveau flux → nommer exactement `R1_Repartiteur` (puis `R2_Executant`, `R3_Rapporteur`, `Orchestrateur`) → cliquer dans la zone du flux `Main` → **Ctrl+V** avec le contenu du `.txt`.
Les lignes `#` deviennent des commentaires.

## Orchestrateur : les 3 actions à ajouter à la main

L'action « Exécuter un flux de bureau » contient un identifiant propre à chaque poste : elle ne se colle pas.
Pour chaque ligne `# >>> ICI` :

1. Glisser **Flux → Exécuter un flux de bureau** juste sous le commentaire.
2. Choisir le flux (R1_Repartiteur, R2_Executant, puis R3_Rapporteur) et laisser « Attendre la fin ».
3. **En cas d'erreur** → **Continuer l'exécution du flux** → **Accéder à l'action suivante**.

Si le robot plante, l'orchestrateur continue. Il voit alors que `statut_Rx.txt` est absent, puis il journalise « Échec », affiche l'alerte et ne lance pas les robots suivants.

## Résultats attendus au premier passage (ERP réinitialisé, sans file_attente.csv)

| Robot | Résultat |
|---|---|
| R1 | 39 lignes dans la file : 35 « Nouveau » et 4 « Exception métier ». Le doublon F-2026-0118 n'est ajouté qu'une fois. |
| R2 | 34 « Succès » (ERP-1001 à ERP-1034) et 1 « Exception système » : F-2026-0113, la 12e saisie, reçoit « Erreur 503 ». |
| R3 | Le rapport indique Succès 34, Exception système 1, Exception métier 4 et un taux de 34/35 = 97,1 %. |
| Orchestrateur | 3 lignes « OK » dans `journal_orchestrateur.csv`. |

Les 4 exceptions métier sont :
- F-2026-0107 : R2, n° de commande absent ;
- F-2026-0115 : R3, montant négatif ;
- F-2026-0122 : R1, fournisseur non autorisé (Delta Fournitures) ;
- F-2026-0136 : R3, montant nul.

Au deuxième passage :
- R1 n'ajoute rien ;
- R2 ne retraite que F-2026-0113, qui passe en « Succès » ;
- on obtient 35 Succès, autant que de lignes dans l'export CSV de l'ERP.

## C6 – Test de reprise sans doublon

1. Cliquer sur **Réinitialiser** dans l'ERP, supprimer `file_attente.csv`, `rapport.xlsx` et `journal_orchestrateur.csv`.
2. Lancer l'**Orchestrateur**.
3. Pendant R2, l'enseignant remplace l'ERP par une nouvelle version : les factures suivantes passent en « Exception système ». Le motif indique le champ introuvable, par exemple `Élément introuvable : champ numFacture`.
4. Corriger le sélecteur dans **R2_Executant**. Il n'y a qu'une ligne `SET Sel… TO` à changer, en haut du flux. Repasser `SET Version TO` à `1.1`.
5. Relancer l'**Orchestrateur**.
6. Vérifier :
   - seules les lignes « Exception système » ont été retraitées (comparer `Derniere_MAJ`) ;
   - dans l'ERP, **Exporter CSV** ne montre aucun n° de facture en double ;
   - le nombre de « Succès » dans la file est égal au nombre de lignes de l'export ;
   - `journal_orchestrateur.csv` montre R2 en version 1.0 puis 1.1.

## Optimisations obligatoires (vérifiables dans les flux)

- **Aucune pause fixe** : R2 attend l'élément `#statut` de l'ERP. Il le contrôle toutes les 0,5 s, pendant 15 s au maximum.
- **Aucune donnée bancaire** : aucun IBAN n'est lu, ni écrit dans la file, le rapport ou les journaux.
- **Aucun identifiant** dans les flux : les robots tournent sous un compte de service dédié et l'ERP de démonstration ne demande pas de connexion.
- **Reprise** :
  - la file est réécrite après chaque facture ;
  - une ligne restée « En cours » après un arrêt brutal repasse en « Exception système » ;
  - si l'ERP répond « déjà enregistré », la ligne passe en « Succès » sans ressaisie.
