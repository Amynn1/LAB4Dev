# LAB4Dev
LAB 4 - Manipulation Dynamique des Fragments avec FragmentManager et FragmentTransaction

## Objectif du travail

L'objectif de ce laboratoire est de comprendre et d'implémenter le système de **Fragments** sous Android. Un fragment représente une portion réutilisable d'interface utilisateur au sein d'une activité. Ce projet met en pratique leur création, leur remplacement et la persistance de leur état.

---

## Aperçu de l'application

L'application `FragmentsLab` propose deux vues navigables via deux boutons positionnés en bas de l'écran :

- **ACCUEIL** → affiche un message et un bouton interactif
- **RÉGLAGES** → affiche un curseur (SeekBar) avec valeur dynamique

---

## Fichiers importants

### `MainActivity.java`
Contrôleur principal. Gère le chargement initial du premier fragment et les transitions lors des clics sur les boutons de navigation.

```java
btnFragment1.setOnClickListener(v -> replaceFragment(new FragmentOne()));
btnFragment2.setOnClickListener(v -> replaceFragment(new FragmentTwo()));
```

### `FragmentOne.java`
Premier écran. Contient un `TextView` et un `Button`. Au clic, le texte passe à `"Bonjour depuis Fragment 1 !"`.

Le constructeur utilise directement `super(R.layout.fragment_one)` pour lier le layout sans surcharger `onCreateView()`.

### `FragmentTwo.java`
Deuxième écran. Contient une `SeekBar` qui met à jour un `TextView` en temps réel. La valeur courante est préservée lors d'une rotation grâce à :

```java
@Override
public void onSaveInstanceState(@NonNull Bundle outState) {
    super.onSaveInstanceState(outState);
    outState.putInt(KEY_PROGRESS, progress);
}
```

---

## Layouts XML

### `activity_main.xml`
Utilise un `RelativeLayout` avec :
- un `FrameLayout` occupant toute la zone centrale (conteneur des fragments)
- une barre de navigation en bas (`LinearLayout` fixé au bas de l'écran)

### `fragment_one.xml`
Fond violet clair, carte blanche (`CardView`) centrée avec un titre `BIENVENUE` et un bouton arrondi.

### `fragment_two.xml`
Fond teal, carte blanche avec le titre `RÉGLAGES`, la valeur courante et la `SeekBar`.

---

## Gestion du retour arrière

Grâce à `addToBackStack(null)`, chaque remplacement de fragment est empilé. L'utilisateur peut appuyer sur **Retour** pour revenir à l'écran précédent, exactement comme une pile de navigation.

---

## Observation du cycle de vie

Pour mieux comprendre le comportement d'un fragment, des messages de log ont été intégrés dans `FragmentOne` :

```
D/FragmentOne: onResume()   → fragment visible et actif
D/FragmentOne: onPause()    → fragment en arrière-plan ou remplacé
```

---







## Prérequis & configuration

- **Langage** : Java
- **Template** : Empty Views Activity
- **SDK minimum** : API 24 (Android 7.0)
- **Dépendances principales** :
  - `androidx.fragment:fragment:1.6.2`
  - `androidx.cardview:cardview` (via AppCompat)
  - `com.google.android.material:material:1.11.0`

---

## Résultat visuel

| Écran | État initial | Après interaction |
|-------|-------------|-------------------|
| Fragment 1 | "BIENVENUE" affiché | Texte remplacé par le message de salutation |
| Fragment 2 | SeekBar à 0 | Valeur mise à jour selon la position du curseur |

---

## Ce que j'ai appris

Ce laboratoire m'a permis de comprendre comment Android sépare la logique d'interface en unités indépendantes (les fragments), comment le `FragmentManager` orchestre leur affichage, et comment garantir la persistance des données lors des changements de configuration comme la rotation d'écran.
