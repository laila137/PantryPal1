# AI_LOG — Journal de bord du développement assisté par IA

**Projet :** PantryPal  
**Auteure :** Ikram Razem  
**Outils utilisés :** MathGPT / ChatGPT (modèles GPT-4o / Claude 3.5 Sonnet)  
**Période :** Décembre 2026 — Janvier 2027 (journal reconstitué sur la base de l'historique complet des échanges)

---

## 1. Séances de travail datées et interactions

### Séance 1 — 7 décembre 2026 : Cadrage de l'architecture et dépendances Compose
- **Objectif :** Poser les bases du projet PantryPal à partir du pitch initial (anti-gaspillage, 3 écrans, MVVM).
- **Prompt clé :**
  > *"Je dois créer une application Android PantryPal avec Jetpack Compose, Room et MVVM. Donne-moi la structure des fichiers et les dépendances Gradle à ajouter."*
- **Ce qui a été accepté :**
  - La définition du modèle de données `ProductItem` avec son `enum class ExpirationUrgency` (Rouge, Orange, Vert).
  - La structure des trois écrans Compose (`HomeScreen`, `AddProductScreen`, `ProductDetailScreen`).
- **Ce qui a été modifié / rejeté :**
  - L'IA proposait d'emblée une couche complète Retrofit + OkHttp pour Open Food Facts et CameraX. J'ai choisi de repousser ces briques pour me concentrer d'abord sur un MVP fonctionnel avec saisie manuelle.
- **Fausses pistes de l'outil :**
  - L'IA a fourni une configuration Gradle mélangeant plusieurs versions de Compose BOM et un plugin KSP incompatible avec la version du compilateur Kotlin configurée dans le projet.

---

### Séance 2 — 8 décembre 2026 : Développement des écrans Jetpack Compose
- **Objectif :** Implémenter l'interface utilisateur selon les maquettes du pitch.
- **Prompt clé :**
  > *"Écris le code de HomeScreen avec une TopAppBar, une barre de recherche, la liste LazyColumn triée par date d'expiration avec pastilles de couleur, et le FAB d'ajout."*
- **Ce qui a été accepté :**
  - La fonction composable `ProductRow` avec le badge coloré calculé dynamiquement.
  - La logique de recherche par filtre textuel (`filter { it.name.contains(...) }`).
- **Ce qui a été modifié :**
  - Les icônes Vectorielles `Icons.Default.Add` provoquaient une erreur d'import (`Unresolved reference`). J'ai demandé une alternative sans dépendance supplémentaire, remplacée par un texte `"+"` stylisé dans le FAB.

---

### Séance 3 — 9 décembre 2026 (Après-midi) : Blocage critique Room et compilation
- **Objectif :** Lier le DAO Room au `PantryViewModel` et lancer l'application sur l'émulateur.
- **Problème rencontré :**
  L'application crashait immédiatement au lancement avec l'exception :
  `java.lang.RuntimeException: Cannot find implementation for com.example.pantrypal.AppDatabase. AppDatabase_Impl does not exist`.
- **Prompts clés :**
  > *"Mon application crash au démarrage avec cette erreur : AppDatabase_Impl does not exist. Voici mon logcat."*
  > *"L'ajout de kotlin-kapt échoue avec : The 'org.jetbrains.kotlin.kapt' plugin is not compatible with built-in Kotlin support."*
- **Fausses pistes successives de l'outil :**
  1. L'IA a d'abord conseillé d'utiliser `annotationProcessor` au lieu de `ksp`, ce qui ne fonctionne pas en Kotlin et empêchait Room de générer le code.
  2. L'IA a ensuite conseillé d'activer `kotlin-kapt`, ce qui a provoqué un échec direct de build car le projet utilisait le nouveau système de build Kotlin natif d'Android Studio.
- **Décision prise :**
  Face à l'approche de l'échéance de 18h, j'ai validé la solution de contournement proposée : faire implémenter `ProductDao` par une classe `AppDatabase` enregistrant directement les objets en JSON sur le stockage interne (`pantry_products.json`). Cela a permis de préserver le contrat d'interface, le `Flow` réactif et le `ViewModel`, tout en débloquant immédiatement l'exécution.

---

### Séance 4 — 9 décembre 2026 (Soirée) : Dépôt GitHub et finalisation
- **Objectif :** Mettre le projet sur GitHub avant 23h59 suite au report de l'échéance.
- **Prompt clé :**
  > *"GitLab me demande un Personal Access Token avec api et read_user, comment faire ?"*
- **Décision :**
  Face à la complexité des tokens GitLab, nous avons basculé sur la publication GitHub intégrée à Android Studio, puis corrigé la visibilité du dépôt passé de *Privé* à *Public*.

---

## 2. Bilan réflexif en trois questions

### Question 1 : En quoi l'IA a-t-elle accéléré le développement ?
L'IA a été un accélérateur majeur pour la rédaction de la syntaxe Jetpack Compose déclarative (mise en page des `Card`, calcul du code couleur dans l'énumération, mise en place des flux `StateFlow` et `Flow`). Elle a également permis de générer rapidement un jeu de données initial cohérent pour tester l'interface sans devoir saisir manuellement dix produits à chaque démarrage.

### Question 2 : Où l'IA a-t-elle induit des erreurs ou fait perdre du temps ?
L'IA a montré de fortes limites sur la gestion des dépendances Gradle et de l'outillage de compilation récent (AGP 8.x, KSP, built-in Kotlin). En proposant des directives obsolètes (`annotationProcessor` en Kotlin, puis `kapt` incompatible), elle a provoqué le crash `AppDatabase_Impl does not exist` qui a monopolisé plusieurs heures de débogage le jour du rendu. De plus, les diapositives de présentation générées contenaient des affirmations surévaluées (survie aux rotations, scanner effectif) qui ne correspondaient pas fidèlement au code livré.

### Question 3 : Qu'ai-je appris sur ma posture de développeuse face aux outils d'IA ?
J'ai compris qu'une proposition de code générée par IA ne doit jamais être considérée comme acquise sans vérification rigoureuse. L'IA a tendance à masquer les limitations en affirmant que tout est opérationnel. La posture d'ingénieur exige de tester chaque brique unitairement, de vérifier la cohérence entre ce qui est documenté et ce qui tourne réellement sur la machine, et de formaliser clairement les limites connues plutôt que de laisser subsister des inexactitudes techniques.


