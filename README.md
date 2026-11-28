# Mairie de Korhogo – Collecte digitale des taxes communales (application mobile)

Application Flutter pour les contribuables et les agents de la **mairie de Korhogo** (une seule mairie pour cette première étape).
Couleurs : orange, blanc, vert. Toutes les données sont des données de test en mémoire ; aucun paiement réel n'est effectué.

## Lancer l'application

```bash
flutter pub get
flutter run
flutter test        # tests unitaires (périodes, paiements)
```

La carte utilise les tuiles OpenStreetMap : il faut une connexion internet sur le téléphone ou l'émulateur.
Seul le territoire de la commune de Korhogo est affiché : tout ce qui est hors du contour est masqué.

## Paramétrage de la mairie

Tous les libellés que le contribuable choisit viennent de [assets/config/mairie.json](assets/config/mairie.json) ;
**le contribuable ne saisit jamais le nom ni le type de son établissement**. Il choisit dans des listes :

| Clé | Contenu |
| --- | --- |
| `commune` | nom, région, préfixes des reçus et des plaques, contour de la commune |
| `quartiers` | quartiers (ou secteurs) et leur contour |
| `marches` | marchés municipaux, rattachés à un quartier |
| `taxes` | taxes, tarifs mensuels de référence, fréquences autorisées |
| `categories` | types d'établissement (boutique, étal, atelier…), icône et taxes appliquées par défaut |
| `activites` | activités proposées pour chaque type ; le nom affiché de l'établissement est celui de l'activité |

Pour ajouter une activité, il suffit d'ajouter une ligne dans `activites` avec un `id` unique et le `categorieId` voulu.
Icônes disponibles : voir [lib/utils/icones.dart](lib/utils/icones.dart).

Le contour de la commune vient d'OpenStreetMap (relation 19449281, décret n° 80-1078).

**Quartiers (découpage provisoire)** : 16 quartiers, chacun ancré sur une position réelle d'OpenStreetMap
(champ `source`) : Commerce, Koko, Haoussabougou, Sossoribougou, Résidentiel, Dyégbé, Nouveau Quartier,
Koumingékaha, Air France, Quartier 14, Soba, Prémafolo, Téguéré, Ali Kader, Nianélékaha, Kpaterekaha.
Chaque point de la commune est rattaché au quartier le plus proche (découpage de Voronoï limité au contour communal),
ce qui couvre les 56,6 km² sans trou ni chevauchement. Dès que la mairie fournit les limites officielles
(service technique / cadastre), il suffit de remplacer le champ `contour` du quartier concerné.
Les tests vérifient que quartiers, marchés, établissements et projets sont tous dans le bon quartier.

## Comptes de test

| Profil | Identifiant | Code |
| --- | --- | --- |
| Contribuable (Coulibaly Awa, 2 établissements) | 07 07 07 07 07 | SMS : 1234 |
| Agent collecteur – secteur Nord (8 quartiers) | AGT-0012 | PIN : 1234 |
| Agente collectrice – secteur Sud (8 quartiers, tournée en cours) | AGT-0027 | PIN : 1234 |
| Bureau de la mairie (suivi des agents) | ADM-001 | Code : 1234 |

Tout autre numéro à 10 chiffres crée un nouveau compte contribuable.
Code de plaque à rattacher depuis le compte contribuable : `ETB-KRG-01003`.

## Suivi des tournées des agents

- **Démarrer mon service** (écran Tournée de l'agent) lance l'enregistrement de la position ;
  **Arrêter** le termine. Aucun point n'est enregistré en dehors de cet intervalle, et une déconnexion arrête le service.
- Pendant le service : durée, distance et nombre de points en direct, bouton **Voir mon tracé**
  (carte avec départ, position actuelle, contrôles et encaissements sur le parcours, chronologie).
  Le tracé apparaît aussi sur l'onglet Carte. **Mes tournées** donne l'historique.
- **Bureau** (« Administration » sur l'écran d'accueil) : carte des agents (bleu = en service avec son tracé,
  gris = dernière position connue), tracé **en direct** et **historique des tournées** de chaque agent.
- Filtrage : points imprécis (> 50 m) et points immobiles (< 5 m) ignorés ; points hors commune signalés en rouge.
- GPS réel avec `geolocator` : sur Android, une notification « Service en cours » garde l'enregistrement actif écran éteint.
  Le profil de l'agent propose **Simulation GPS (démonstration)**, activée par défaut pour tester hors de Korhogo ;
  à désactiver sur les téléphones des agents.

## Fonctionnalités

**Contribuable** : connexion par SMS, inscription, tableau de bord du montant dû, établissements avec statut,
paiement Wave / Orange Money / MTN MoMo / Moov Money, choix journalier, hebdomadaire, mensuel, trimestriel ou annuel,
paiement d'avance et apurement des retards (pénalité de 10 % après 30 jours), reçu avec QR code,
historique filtrable avec totaux par mois, calendrier des jours payés, attestation de régularité,
réclamations, signalement d'abus, notifications, projets communaux sur la carte, déclaration et rattachement d'établissement.

**Agent** : tournée du jour avec objectifs, début et fin de service, liste du secteur triée par priorité,
carte du secteur limitée à la commune, scan de plaque (contrôle) et vérification de reçu, recensement en 4 étapes
avec GPS refusé hors de la commune, encaissement mobile money assisté ou en espèces (plafond), constat et mise en demeure,
caisse du jour et clôture, mode hors connexion avec synchronisation.

## Structure

```
lib/
  main.dart                 point d'entrée
  app_scope.dart            accès à l'état depuis les écrans
  theme/app_theme.dart      couleurs et thème
  models/models.dart        modèles (taxes, établissements, paiements…)
  data/config_mairie.dart   lecture du paramétrage (assets/config/mairie.json)
  data/mock_data.dart       données de test (Korhogo)
  services/app_state.dart   logique métier (échéances, paiements, caisse)
  services/periodes.dart    calcul des périodes et des montants par fréquence
  widgets/                  composants communs, carte de la commune, sélection des taxes
  screens/contribuable/     écrans du contribuable
  screens/agent/            écrans de l'agent
  screens/shared/           reçu, scanner simulé
```

## Pour passer en production

- Remplacer `MockDatabase` par des appels à l'API (back-end + PostgreSQL/PostGIS).
- Brancher les paiements sur l'agrégateur ou les API des opérateurs (webhooks côté serveur).
- Remplacer le scanner simulé par `mobile_scanner`.
- Envoyer les points GPS au serveur pendant le service (par lots, avec stockage local hors connexion) pour que le bureau voie le tracé en direct depuis un autre appareil.
- Ajouter le stockage local chiffré (mode hors connexion réel) et l'impression Bluetooth.
