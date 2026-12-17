# Antisèche – Présentation du Projet 7 bis (le robot de Julien)

Elle suit l'ordre du sujet Word : tu lis la question, puis tu dis la réponse en gras.
Ce projet n'utilise **ni Docker ni n8n** : seulement **Excel** et **Power Automate Desktop**. Docker et n8n servaient au premier Projet 7, celui du SAV.

## Avant de commencer (5 min)

- Ouvrir `analyse_journal.xlsx` et cliquer sur **Activer la modification**. Onglets à montrer : Analyse (chiffres et graphique), puis Réponses.
- Ouvrir `architecture.png` (ou le Mermaid).
- Ouvrir PAD avec les 4 flux : R1_Repartiteur, R2_Executant, R3_Rapporteur, Orchestrateur.
- Ouvrir le dossier `C:\RPA\P7_Orchestration\` : `file_attente.csv`, `rapport.xlsx`, `journal_orchestrateur.csv`.
- Pour une démo en direct : fermer Excel et Edge, puis suivre la section C6.

**La mission en une phrase.** Le DAF veut savoir s'il faut corriger ou remplacer le robot de Julien. **Notre réponse : le remplacer**, par 3 robots reliés par une file d'attente et pilotés par un orchestrateur. On le prouve avec l'audit (A), les chiffres du journal (B) et une architecture qui fonctionne (C).

---

## Partie A – Auditer la sécurité

### 1. Lisez la fiche de Julien et parcourez le journal

Ce que dit la fiche, en résumé :
- le robot tourne sous le compte personnel `j.martin`, avec des droits administrateur sur l'ERP ;
- le mot de passe `Sodexel2024!` est écrit en clair dans le flux et n'a pas changé depuis 2024 ;
- le robot tourne la nuit sur le poste de Julien ;
- il fait 5 pauses de 5 s par facture et aucun contrôle des factures ;
- le journal contient l'IBAN ;
- les échecs ne sont jamais relancés ;
- Julien a corrigé le robot directement en production ;
- Paul utilise le mot de passe de Julien ;
- le journal est sur le bureau et « nettoyé de temps en temps ».

### 2. Relevez au moins 8 failles, dont 2 prouvées par le journal

**On en a relevé 12. 5 sont prouvées par une colonne du journal :**
- `Utilisateur` : `j.martin` sur 100 % des lignes ;
- `IBAN_Fournisseur` : IBAN complet sur les 1 633 lignes ;
- `Version` : `0.9-patch-julien`, une version corrigée en production ;
- `Message_Erreur` : 48 refus faute de n° de commande, et 220 échecs jamais repris ;
- `N_Facture` + `Resultat` : 8 factures en « Succès » deux fois.

### 3. La grille d'audit (version courte à dire)

| # | Faille | Preuve | Grav. | Mesure corrective |
|---|---|---|---|---|
| 1 | Mot de passe ERP en clair dans le flux | Fiche : `mdp = "Sodexel2024!"` | 3 | Coffre-fort d'identifiants, jamais dans le flux |
| 2 | Mot de passe partagé (Paul utilise celui de Julien) | Fiche | 3 | Compte de service pour le robot, comptes nominatifs pour les humains |
| 3 | IBAN en clair dans le journal | Colonne `IBAN_Fournisseur`, 1 633 lignes | 3 | Ne plus journaliser l'IBAN, purger l'existant |
| 4 | Robot sous un compte personnel | Colonne `Utilisateur` = `j.martin` à 100 % | 2 | Compte de service dédié |
| 5 | Droits administrateur sur l'ERP | Fiche | 3 | Moindre privilège : rôle « saisie factures » |
| 6 | Mot de passe jamais changé depuis 2024 | Fiche | 2 | Rotation gérée par le coffre-fort |
| 7 | Correction en production, sans test ni versionnage | Fiche + colonne `Version` | 2 | Recette, numéro de version, validation |
| 8 | Journal sur le bureau, nettoyé à la main | Fiche | 2 | Journal centralisé, non modifiable, avec une durée de conservation |
| 9 | Aucun contrôle des factures avant saisie | Colonne `Message_Erreur` : 48 refus | 2 | Règles R1 à R4 avant saisie |
| 10 | Factures saisies deux fois | Colonnes `N_Facture` + `Resultat` : 8 factures, 43 432,78 € HT | 3 | File d'attente : une facture n'y entre qu'une fois |
| 11 | Échecs jamais repris | Colonne `Message_Erreur` : 217 factures jamais saisies | 2 | Statut « Exception système » et reprise, 3 tentatives max |
| 12 | Robot sur le poste personnel, allumé la nuit | Fiche | 1 | Machine ou VM dédiée |

### 4. Les 3 failles à corriger en premier

1. **Les identifiants (failles 1, 2 et 5)** : un mot de passe administrateur en clair et partagé donne **un accès total à l'ERP**. C'est la plus grave, et la correction est rapide : coffre-fort et compte de service à droits limités.
2. **Les IBAN dans le journal (faille 3)** : **la fuite est déjà en cours**, sur 1 633 lignes, dans un fichier posé sur un bureau. C'est un problème RGPD et un risque de fraude au changement d'IBAN.
3. **Les doublons (faille 10)** : **8 factures payables deux fois, soit 43 432,78 € HT** en 4 semaines. C'est une perte d'argent directe.

**Point de contrôle A :** « Nos 3 priorités sont les identifiants, les IBAN et les doublons. Les deux premières sont des risques de sécurité immédiats, la troisième est une perte financière chiffrée. »

---

## Partie B – Analyser la performance

Tout est dans `analyse_journal.xlsx`, onglet **Analyse**. La colonne « Méthode » de l'onglet **Réponses** dit d'où vient chaque chiffre.
Colonnes ajoutées au journal : `Semaine` (NO.SEMAINE.ISO), `Jour`, `Heure` et `NbSucces` (NB.SI.ENS du nombre de succès de la facture).

**Q1 – Volume.**
- **1 633 traitements**, qui portent sur **1 621 factures différentes** : 12 factures sont passées deux fois.
- **1 283 succès** (78,6 %) et **350 échecs**.
- *Méthode : NBVAL, NBVAL(UNIQUE()) et NB.SI sur Resultat (cellules B2 à B5).*

**Q2 – Taux de réussite par semaine.**

| Semaine | Dates | Succès / Traitées | Taux |
|---|---|---|---|
| S45 | 2–6/11 | 368 / 404 | 91,1 % |
| S46 | 9–13/11 | 373 / 411 | 90,8 % |
| S47 | 16–20/11 | **171 / 413** | **41,4 %** |
| S48 | 23–27/11 | 371 / 405 | 91,6 % |

- **La semaine 47 décroche : 41,4 %, contre environ 91 % les autres semaines.**
- *Méthode : NB.SI.ENS par semaine ISO, puis un histogramme.*

**Q3 – Causes d'échec.**
- **« Élément introuvable : champ montantHT » : 220 (63 %)**. C'est la cause n° 1.
- « Timeout ERP » : 82 (23 %).
- « Refus ERP : n° de commande obligatoire » : 48 (14 %).

**Q4 – L'incident de la semaine 3.**
- **Dates** : du **mercredi 18/11 à 07:30** au **vendredi 20/11 à 08:07:57**.
- **Factures concernées** : **220 échecs, qui portent sur 219 factures**. La facture F-2026-4015 a échoué deux fois.
- **Ce qu'elles sont devenues** : **217 n'ont jamais été ressaisies, elles sont perdues**. Les 2 autres (F-2026-3928 et 3988) avaient **déjà été saisies** les jours précédents. Le robot les retraitait, ce qui aurait créé des doublons si l'ERP avait fonctionné.
- **Côté robot** : la version reste **0.9 pendant tout l'incident**, sans aucune alerte. Le robot s'arrête le 20/11 après 08:07. Julien corrige **directement en production**, et la version **0.9-patch-julien n'apparaît que le lundi 23/11 à 07:30**.
- **La cause** : l'ERP a changé un écran, le champ `montantHT`, et le robot ne trouvait plus le champ.

**Q5 – Les pannes du lundi.**
- **82 timeouts, dont 75 le lundi entre 8 h et 9 h, soit 91,5 %.**
- **Explication** : le lundi, le robot a **118 factures** à traiter (rattrapage du week-end), contre **72,6** en moyenne les autres jours. Lancé à 7 h 30, il tourne encore après 8 h, au moment où **tous les comptables se connectent à l'ERP**. C'est le pic du lundi matin décrit par Nadia dans le projet 2. L'ERP saturé ne répond plus en 60 s.
- *Méthode : NB.SI.ENS sur Message_Erreur, Jour = « lundi » et Heure = 8.*
- *Remède : lancer le robot plus tôt, étaler le traitement, ou attendre la réponse de l'ERP et réessayer.*

**Q6 – Les refus de l'ERP.**
- **48 refus, motif « n° de commande obligatoire », et tous ont le N_Commande vide.**
- **La règle du projet 2 non appliquée : le n° de commande est obligatoire avant toute saisie.** Le robot ne contrôle rien en amont et laisse l'ERP refuser.

**Q7 – Les doublons.**
- **8 factures saisies deux fois avec succès** : F-2026-3007, 3120, 3358, 3636, 3900, 4280, 4427 et 4539.
- Cela représente **43 432,78 € HT**.
- **Le risque pour Sodexel** : **payer deux fois le fournisseur**, fausser la comptabilité, puis devoir réclamer des avoirs.

**Q8 – La durée.**
- **47,9 s en moyenne par facture réussie.**
- **Pauses fixes** : 5 champs × 5 s = **25 s par facture**, soit plus de la moitié du temps.
- **Total sur 4 semaines** : 1 633 × 25 s = **11,3 heures perdues** à attendre pour rien.

**Q9 – Le ROI sur 4 semaines.** Hypothèses : 6 min par facture à la main, 35 €/h, 1 800 € par mois pour le robot.

| | Robot de Julien | Sans la perte de la semaine 3 |
|---|---|---|
| Factures saisies | 1 283 | 1 283 + 217 = 1 500 |
| Temps économisé | **128,3 h** | 150 h |
| Gain | **4 490,50 €** | 5 250,00 € |
| Gain net (− 1 800 €) | **2 690,50 €** | 3 450,00 € |
| ROI | **149,5 %** | **191,7 %** |

- **L'incident coûte environ 42 points de ROI.**
- Les 8 doublons sont comptés comme des succès : en réalité, ce sont **un risque, pas un gain**. Le ROI réel est donc surestimé.

**Q10 – Corriger ou remplacer ?** C'est `recommandation.md`.
- **Remplacer.** Les problèmes ne sont pas des bugs isolés : ils viennent de l'architecture. Il n'y a ni file d'attente, ni reprise, ni contrôle, et le robot tourne sous un compte personnel.
- Les 3 chiffres :
  - **217 factures perdues** en 3 jours, avec une semaine à **41,4 %** ;
  - **8 doublons, soit 43 432,78 €** de risque de double paiement ;
  - **75 timeouts sur 82** le lundi entre 8 h et 9 h.
- On peut ajouter : 25 s de pause sur 47,9 s.
- Corriger le sélecteur ou retirer les pauses ne suffirait pas. **Sans file d'attente avec statuts, le robot ne sait ni reprendre une facture en échec, ni éviter de la saisir deux fois.**

**Point de contrôle B :** montrer le **graphique** (S47 à 41,4 %), puis la **réponse Q5** (91,5 % des timeouts le lundi de 8 h à 9 h, à cause du pic de connexions).

---

## Partie C – Orchestrer plusieurs robots

### L'architecture (à montrer sur le schéma)

**En haut, qui fait quoi :**

| Composant | Rôle | Lit | Écrit |
|---|---|---|---|
| **Orchestrateur** | Lance R1 → R2 → R3, vérifie que chacun a fini, journalise, alerte | `statut_Rx.txt` | `journal_orchestrateur.csv` |
| **R1 – Répartiteur** | Applique R1 à R4 et remplit la file | `factures.xlsx`, `file_attente.csv` | `file_attente.csv` |
| **R2 – Exécutant** | Saisit les factures dans l'ERP, réessaie, met à jour les statuts | `file_attente.csv` | `file_attente.csv`, l'ERP |
| **R3 – Rapporteur** | Calcule les indicateurs | `file_attente.csv` | `rapport.xlsx` |

**En bas, la vie d'une facture dans la file :**
- R1 met la facture en **Nouveau** si elle est valide, ou en **Exception métier** si une règle n'est pas respectée. Une Exception métier n'est jamais saisie.
- R2 la passe en **En cours**, puis :
  - **Succès**, avec la référence ERP ;
  - ou **Exception système** en cas d'erreur technique, avec Tentatives + 1.
- Une Exception système est **reprise au passage suivant** tant qu'elle a moins de 3 tentatives. Au 3e échec, elle passe en **Abandon**, et un humain s'en occupe.

**Les 3 règles de la file :**
1. R1 n'ajoute **jamais** une facture déjà présente : c'est l'anti-doublon.
2. R2 ne traite **que** les lignes « Nouveau » et « Exception système » ayant moins de 3 tentatives.
3. Chaque changement de statut met à jour `Derniere_MAJ`.

### C1 – Concevoir

**Livré** : `architecture.drawio` et `architecture.png`, plus une version Mermaid. On y voit les 4 composants, la file, les fichiers lus et écrits, et le cycle des statuts.

### C2 – Robot 1, le Répartiteur

**Ce qu'il fait** :
- il lit les feuilles **Factures** et **Fournisseurs** de `factures.xlsx`, ainsi que `file_attente.csv` s'il existe (sinon le modèle vide) ;
- pour chaque facture **absente de la file**, il applique les règles :
  - **R1** : fournisseur autorisé ;
  - **R2** : n° de commande présent ;
  - **R3** : montant HT supérieur à 0 ;
  - **R4** : facture pas déjà dans la file (anti-doublon) ;
- il ajoute la facture en « Nouveau », ou en « Exception métier » avec le motif ;
- il écrit la file.

**Résultat** :
- **39 lignes** à partir des 40 lignes Excel : F-2026-0118 est en double dans Excel et n'est ajoutée qu'une fois ;
- **35 Nouveau** ;
- **4 Exception métier** :
  - F-2026-0107 : R2, n° de commande absent ;
  - F-2026-0115 : R3, montant −1 250 € ;
  - F-2026-0122 : R1, Delta Fournitures non autorisé ;
  - F-2026-0136 : R3, montant 0 €.
- **Relancé, R1 n'ajoute rien** : la file reste à 39 lignes.

### C3 – Robot 2, l'Exécutant

**Ce qu'il fait** :
1. Il lit la file. Une ligne restée « En cours » après un arrêt brutal repasse d'abord en « Exception système ».
2. Il sélectionne les lignes « Nouveau » et les « Exception système » ayant moins de 3 tentatives.
3. Pour chaque ligne :
   - il passe la ligne en **En cours** et écrit la file ;
   - il remplit les 5 champs de l'ERP et clique sur Enregistrer ;
   - il **attend le message de confirmation** : il le contrôle toutes les 0,5 s, pendant 15 s au maximum ;
   - si l'ERP répond « réussi », la ligne passe en **Succès**, avec la référence `ERP-10xx` ;
   - si l'ERP répond « déjà enregistré », la ligne passe en **Succès sans ressaisie**. C'est une facture saisie juste avant un arrêt ;
   - si c'est une autre erreur ou un timeout, la ligne passe en **Exception système**, avec le motif et Tentatives + 1. **À 3 tentatives, elle passe en Abandon** ;
   - **il écrit la file après chaque facture.**

**Les sélecteurs de l'ERP sont dans des variables, en haut du flux** (`SelNumFacture`, `SelMontant`…). Si l'ERP change un écran, on corrige **une seule ligne**.

**Résultat du 1er passage** :
- **34 Succès** (ERP-1001 à ERP-1034) ;
- **1 Exception système** : **F-2026-0113**. L'ERP de démonstration renvoie volontairement « Erreur 503 » à la 12e saisie.

### C4 – Robot 3, le Rapporteur

**Ce qu'il fait** : il produit `rapport.xlsx`, avec :
- le nombre de lignes par statut ;
- le **taux de réussite = Succès / (Total − Exception métier)**. On exclut les exceptions métier, qui ne doivent jamais être saisies ;
- la **liste des factures à traiter par un humain** : les Exception métier et les Abandon.

**Résultats** :
- 1er passage : 34 / 35 = **97,1 %** ;
- 2e passage : **35 / 35 = 100 %**, avec 4 factures pour un humain.

### C5 – L'orchestrateur

**Ce qu'il fait** : pour R1, puis R2, puis R3 :
1. il supprime `statut_Rx.txt` ;
2. il lance le robot avec **« Exécuter un flux de bureau »**, réglé sur « En cas d'erreur : continuer » ;
3. il vérifie que `statut_Rx.txt` existe. Chaque robot l'écrit en **dernière** action, avec sa version :
   - si le fichier existe : **OK**, avec la version ;
   - sinon : **Échec** ;
4. il écrit une ligne dans `journal_orchestrateur.csv` : date, robot, version, résultat ;
5. **en cas d'échec**, il affiche une **alerte** et **ne lance pas les robots suivants**.

**Testé** : au premier lancement, sans les actions « Exécuter un flux », R1 a été marqué **Échec**, l'alerte s'est affichée et R2 et R3 n'ont pas été lancés.

**2e passage complet** :
- R1 n'ajoute rien ;
- R2 ne reprend **que F-2026-0113**, qui passe en Succès avec la référence ERP-1035 ;
- R3 donne 35 Succès, soit 100 %.

### C6 – Le test de reprise sans doublon (démo devant la prof)

1. **Remise à zéro** :
   - dans l'ERP, cliquer sur **Réinitialiser** ;
   - supprimer `file_attente.csv`, `rapport.xlsx`, `journal_orchestrateur.csv` et les `statut_R*.txt`.
2. **Lancer l'Orchestrateur.** Pendant R2, la prof donne la nouvelle version de l'ERP. Les factures suivantes passent en **Exception système**, avec le motif `Élément introuvable : champ …`.
   - À dire : « Le robot ne plante pas et ne perd rien. Chaque facture garde son statut. »
3. **Corriger le sélecteur dans R2** : changer la ligne `SET Sel… TO` concernée, en haut du flux, et passer la `Version` à **1.1**.
4. **Relancer l'Orchestrateur.**
5. **Vérifier**, avec cette phrase : « Seules les Exception système ont été retraitées : voyez `Derniere_MAJ`. »
   - Dans l'ERP, **Exporter CSV** : **aucun n° de facture en double** ;
   - **le nombre de Succès dans la file est égal au nombre de lignes de l'export** ;
   - `journal_orchestrateur.csv` montre R2 en version **1.0**, puis **1.1**.

### Les optimisations obligatoires (où les montrer)

| Exigence | Où dans le flux |
|---|---|
| **Aucune pause fixe** | R2, section 2c : boucle qui contrôle `#statut` toutes les 0,5 s et s'arrête **dès** que la confirmation arrive (15 s max) |
| **Aucune donnée bancaire** | Aucun flux ne lit d'IBAN. La file, le rapport et les journaux n'ont pas de colonne IBAN |
| **Aucun identifiant dans le flux** | Aucun mot de passe. En production : compte de service et coffre-fort (Gestionnaire d'identifiants Windows ou connexions Power Automate) |

### Ce que la nouvelle architecture corrige (rôle « conformité »)

| Faille de Julien | Correction |
|---|---|
| Factures perdues (217) | Statut « Exception système » et reprise automatique, puis « Abandon » avec un humain |
| Doublons (8, soit 43 432,78 €) | R1 n'ajoute jamais une facture déjà dans la file. R2 ne ressaisit pas un « déjà enregistré » |
| Refus de l'ERP (48) | R1 à R4 appliquées **avant** la saisie (Exception métier) |
| 25 s de pauses | Attente de la confirmation |
| IBAN dans le journal | Plus aucun IBAN dans les fichiers |
| Mot de passe en clair, compte personnel | Aucun identifiant dans les flux, compte de service |
| Correction en production sans trace | Version écrite par chaque robot et tracée dans `journal_orchestrateur.csv` |
| Panne silencieuse (3 jours sans alerte) | L'orchestrateur alerte et s'arrête dès qu'un robot échoue |

---

## Livrables (dossier `projet7/`)

- [ ] `audit_securite.md` (A)
- [ ] `analyse_journal.xlsx` (B)
- [ ] `recommandation.md` (B)
- [ ] `architecture.drawio` et `architecture.png` (C)
- [ ] Les 4 flux en `.txt` : dans PAD, Ctrl+A puis Ctrl+C dans le flux, et coller dans le Bloc-notes
- [ ] `file_attente.csv`, `journal_orchestrateur.csv` et `rapport.xlsx`, **après** le test de reprise
- [ ] L'export CSV de l'ERP (`erp_sodexel_factures.csv`)

---

## Questions probables et réponses

**Pourquoi 3 robots plutôt qu'un ?**
Chacun a un seul rôle : trier, saisir, rapporter. Si la saisie plante, le tri et le suivi ne sont pas perdus. On peut aussi faire évoluer ou relancer un robot sans toucher aux autres, ce que demandait le DAF.

**À quoi sert la file d'attente ?**
C'est la mémoire commune : chaque facture y a un statut. Elle permet de **reprendre** là où on s'est arrêté et d'**éviter les doublons**. C'est ce qui manquait à Julien.

**Si le PC s'éteint au milieu de R2 ?**
La file est réécrite après chaque facture, donc au pire une seule ligne reste « En cours ». Au passage suivant, elle repasse en « Exception système » et elle est retentée. Si elle avait déjà été enregistrée, l'ERP répond « déjà enregistré » : elle passe en Succès **sans être ressaisie**.

**Exception métier ou Exception système ?**
- **Métier** : la facture est fausse (règle R1 à R4). Réessayer ne sert à rien, un humain doit la corriger.
- **Système** : la facture est bonne, mais la technique a échoué (ERP lent, écran changé, erreur 503). On réessaie, jusqu'à 3 fois.

**Pourquoi 3 tentatives maximum ?**
Pour ne pas boucler à l'infini sur une erreur durable. Après 3 échecs, un humain est plus efficace.

**« WAIT 0.5 », ce n'est pas une pause fixe ?**
Non : c'est l'intervalle d'une **boucle d'attente**. Le robot continue **dès** que la confirmation apparaît, en général 1 à 2 s. Julien, lui, attendait 25 s à chaque facture, même quand l'ERP avait déjà répondu.

**Comment l'orchestrateur sait qu'un robot a échoué ?**
Chaque robot écrit `statut_Rx.txt` en **toute dernière** action. Si le fichier n'existe pas après l'exécution, le robot ne s'est pas terminé : l'orchestrateur journalise « Échec », alerte et arrête.

**Pourquoi le taux de réussite exclut les exceptions métier ?**
Ces factures ne doivent pas être saisies : ce n'est pas un échec du robot. Le taux mesure la fiabilité de la saisie.

**Pourquoi du JavaScript pour la saisie ?**
On remplit les champs par leur identifiant HTML, et ces identifiants sont rangés dans des variables en haut du flux. Quand l'ERP change, on corrige une seule ligne. C'est exactement le scénario du test C6.

**Que faudrait-il en vraie production ?**
- Un vrai orchestrateur avec des files gérées : UiPath Orchestrator et ses Queues, ou Power Automate cloud ;
- une machine dédiée sans surveillance, un compte de service et un coffre-fort d'identifiants ;
- une alerte par mail à l'équipe plutôt qu'une boîte de dialogue ;
- une base de données à la place du CSV si plusieurs robots travaillent en même temps.
