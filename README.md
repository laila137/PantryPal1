# PantryPal — Suivi Anti-Gaspillage Alimentaire

PantryPal est une application Android développée en Kotlin avec Jetpack Compose, conçue pour aider les foyers à réduire le gaspillage alimentaire en centralisant les dates de péremption de leurs denrées et en classant l'urgence de consommation.

Projet réalisé dans le cadre du cours de *Développement d'applications Android* (UFR MITSIC, Université Paris 8).

---

## 1. Objectif du projet

Faciliter l'inventaire ménager (réfrigérateur et placard) en proposant :
- Une vue claire et hiérarchisée des denrées selon leur proximité de péremption.
- Un indicateur visuel immédiat (code couleur vert / orange / rouge).
- La possibilité d'enregistrer la consommation ou le rebut d'un aliment d'un seul geste.

---

## 2. Fonctionnalités actuelles (MVP)

- **Inventaire trié par urgence :**
    - **Rouge (Périmé) :** date dépassée (0 jour ou moins).
    - **Orange (Urgent) :** péremption dans les 48 heures (2 jours ou moins).
    - **Vert (Valide) :** plus de 48 heures restantes.
- **Recherche réactive :** filtrage en temps réel dans l'inventaire par nom d'aliment ou par marque.
- **Ajout manuel d'un aliment :** formulaire permettant de saisir le nom, la marque, le délai avant péremption (en jours) et l'emplacement (*Frigo* ou *Placard*).
- **Fiche détail produit :** consultation des caractéristiques et actions rapides :
    - *Consommé* : retire le produit de l'inventaire.
    - *Jeter* : retire le produit du stock.
- **Persistance locale des données :** conservation des aliments ajoutés entre deux fermetures de l'application via un fichier JSON interne (`pantry_products.json`).
- **Jeu de données initial :** pré-chargement de trois produits d'exemple au premier lancement (Yaourt nature, Tomates concassées, Lait demi-écrémé).

---

## 3. Architecture et choix techniques réels

L'application applique le modèle **MVVM (Model-View-ViewModel)** :

```text
[ Interface utilisateur composable ]
  (accueil, ajout et détail du produit)
                |
                v
       [ PantryViewModel ]
                |
                v
       [ Interface ProductDao ]
                |
                v
   [ Implémentation AppDatabase ]
                |
                v
 [ pantry_products.json (filesDir) ]
```

- **Langage :** Kotlin (SDK 24+ / Android 7.0+).
- **Interface graphique :** Jetpack Compose avec Material 3 (`Scaffold`, `LazyColumn`, `Card`, `TopAppBar`).
- **Gestion d'état :** `StateFlow` réactif via `collectAsState()` dans `MainActivity`, découplé via `PantryViewModel`.
- **Persistance :** initialement prévue sous Room, la persistance est assurée dans cette version par la classe `AppDatabase` qui implémente directement l'interface `ProductDao` et sérialise la liste en JSON dans le stockage applicatif privé (`context.filesDir/pantry_products.json`).

---

## 4. Instructions de build et d'installation

### Prérequis

- Android Studio Ladybug / Koala ou version récente.
- JDK 17 ou 21.
- Android SDK avec API 34+ (Minimum SDK : 24).
- Un émulateur Android (ex. Pixel / Medium Phone sous API 34 ou 35) ou un smartphone physique en mode Débogage USB.

### Étapes

1. Cloner le dépôt :

   ```bash
   git clone https://github.com/laila137/PantryPal.git
   ```

2. Ouvrir le dossier `PantryPal` dans Android Studio.
3. Laisser Gradle synchroniser les dépendances (`Sync Project with Gradle Files`).
4. Sélectionner la configuration **app** et l'émulateur dans la barre supérieure.
5. Cliquer sur le bouton **Run (▶)** ou exécuter en ligne de commande :

   ```bash
   ./gradlew installDebug
   ```

   ---

## 5. Limites connues et transparence technique

1. **Scanner de code-barres :** le cadre de scan est présent dans l'interface, mais la lecture réelle des codes-barres n'est pas encore implémentée. La saisie reste manuelle.

2. **API Open Food Facts :** la récupération automatique des informations alimentaires n'est pas encore connectée.

3. **Persistance JSON :** la persistance des données est assurée par un fichier JSON local (`pantry_products.json`) et non par Room.

4. **Rotation de l'écran :** le ViewModel est instancié manuellement dans MainActivity. L'état de l'interface peut être réinitialisé lors d'une rotation.

5. **Rappels d'expiration :** les notifications automatiques avec WorkManager ne sont pas encore implémentées.
