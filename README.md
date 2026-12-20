# 🏓 Tennis de table EPS

Gestionnaire de tournoi équitable pour les cours d'EPS, à installer comme une application sur tablette, smartphone ou ordinateur, et 100 % hors ligne.

## 📲 Installer l'application

👉 **https://supereps-ai.github.io/tennis-de-table-eps/**

- **Tablette ou téléphone Android (Chrome)** : ouvrez le lien, puis touchez **« 📲 Installer l'application »** en haut de l'écran, ou passez par le menu ⋮ → *Installer l'application*.
- **iPad ou iPhone (Safari)** : ouvrez le lien, touchez **Partager**, puis **« Sur l'écran d'accueil »**.
- **Ordinateur (Chrome ou Edge)** : cliquez sur l'icône d'installation dans la barre d'adresse.

Une fois installée, l'icône **Ping EPS** apparaît sur l'écran d'accueil et l'application fonctionne **sans connexion** (pratique au gymnase). Les mises à jour arrivent toutes seules dès que l'appareil est connecté.

## Fonctionnalités

- **Trois modes** : Confrontation (victoire, nul ou défaite), Partenariat (score commun cumulé) et **Compétence** :
  - de 1 à 6 poules de 3 à 6 élèves, avec une table par poule ;
  - avant chaque match, chaque joueur choisit son **contrat de jeu** dans une liste préparée par le professeur ;
  - un match se joue en **1, 2 ou 3 manches** ; chaque manche est gagnée par le premier à **7 points** (contrat + classiques) ;
  - chaque point marqué est noté **« contrat »** ou **« classique »**, et le contrat peut changer d'une manche à l'autre ;
  - niveau de maîtrise obtenu à chaque manche, selon le nombre de **points contrat** marqués (seuils **réglables** dans « 🎯 Contrats de jeu proposés ») :

    | Niveau | Par défaut |
    |---|---|
    | 🟩 Très bonne maîtrise (vert foncé) | 6 ou 7 points contrat |
    | 🟢 Maîtrise satisfaisante (vert clair) | 4 ou 5 points contrat |
    | 🟨 Maîtrise fragile (jaune) | 2 ou 3 points contrat |
    | 🟥 Maîtrise insuffisante (rouge) | 0 ou 1 point contrat |

  - points de classement à chaque manche : **barème par défaut** ci-dessous, ou **barème personnalisé** (chaque case modifiable, de 0 à 20) :

    | Résultat de la manche | Très bonne | Satisfaisante | Fragile | Insuffisante |
    |---|---|---|---|---|
    | Manche gagnée | 5 | 4 | 3 | 2 |
    | Manche perdue | 4 | 3 | 2 | 1 |

    Les niveaux et le barème sont figés au lancement de la séance : les modifier ensuite ne change pas un tournoi en cours.

  - bilan de l'élève : sa compétence **selon chaque contrat joué**, puis le détail de chaque match, manche par manche.
  - onglet **🎯 Bilan par contrat** :
    - une vue d'ensemble sur une seule page (élèves × contrats, une case par manche, regroupées par match) ;
    - une page par contrat : les élèves qui l'ont choisi, leur niveau à chaque match et à chaque manche, leur meilleur niveau et la répartition I / F / S / TB.
- **Organisation** : tous contre tous, ou **matchs par poules** (de 2 à 8 poules) :
  - **composition au clic** : touchez une poule, puis les prénoms de ses élèves (la poule suivante s'active toute seule quand la poule est pleine) ;
  - ou répartition aléatoire ;
  - classement, grille et historique séparés pour chaque poule.
- **Tournois en cours** : chaque tournoi lancé est enregistré automatiquement sur l'appareil. Le bouton « ⌂ Menu » permet d'en sortir sans rien perdre, puis de le reprendre plus tard depuis l'écran d'accueil (il peut aussi être renommé ou supprimé).
- **Équité stricte tour par tour** : aucun élève ne rejoue tant que les autres n'ont pas joué, et personne n'est appelé sur deux tables à la fois.
- **Listes de classes** importées (CSV, TXT, Pronote) et anonymisées selon le RGPD (« Prénom N. »).
- **Export** du classement et de l'historique en CSV, et impression.
