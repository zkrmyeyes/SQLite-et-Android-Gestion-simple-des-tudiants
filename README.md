# 🗄️ Lab 15 — SQLite Android : Gestion des Étudiants

> **Cours** : Programmation Mobile — Android avec Java  
> **Étudiant** : Zakaria Aouinati  
> **École** : ENSA Marrakech  
> **Date** : Juin 2025  

---

## 📋 Table des matières

1. [Aperçu & objectifs](#-aperçu--objectifs)
2. [Architecture cible](#-architecture-cible)
3. [Tâche 1 — Modèle métier `Etudiant`](#-tâche-1--couche-métier--modèle-etudiant)
4. [Tâche 2 — SQLiteOpenHelper + Service CRUD](#-tâche-2--accès-aux-données--sqliteopenhelper--service-crud)
5. [Tâche 3 — Test Logcat](#-tâche-3--présentation--test-logcat)
6. [Tâche 4 — UI CRUD (Layout + Events)](#-tâche-4--ui-crud--layout--événements)
7. [Compatibilité AndroidX](#-compatibilité-androidx)
8. [Dépannage](#-dépannage)
9. [Récapitulatif](#-récapitulatif)

---

## 📖 Aperçu & objectifs

Réaliser une application Android minimale de **gestion des étudiants** basée sur une base **SQLite embarquée**, organisée en trois couches : métier, accès aux données, présentation.

### Objectifs d'apprentissage

- Créer un modèle métier `Etudiant`
- Initialiser une base SQLite locale avec **`SQLiteOpenHelper`**
- Implémenter des opérations **CRUD** via un service dédié
- Tester les services via **Logcat**
- Développer une interface simple : **Ajouter, Chercher, Supprimer**

---

## 🏗️ Architecture cible

```
projet.fst.ma.app/
│
├── classes/
│   └── Etudiant.java              ← Modèle métier (id, nom, prenom)
│
├── util/
│   └── MySQLiteHelper.java        ← SQLiteOpenHelper (création/upgrade de la BDD)
│
├── service/
│   └── EtudiantService.java       ← Couche CRUD (create, findById, findAll, update, delete)
│
└── MainActivity.java              ← Couche présentation (UI ou test Logcat)
```

### Flux de données

```
MainActivity
    │
    ▼
EtudiantService          ← CRUD centralisé
    │
    ▼
MySQLiteHelper           ← Gestion du fichier SQLite
    │
    ▼
Base SQLite "ecole"      ← /data/data/<package>/databases/ecole
    │
    └── Table : etudiant (id INTEGER PK, nom TEXT, prenom TEXT)
```

---

## 👤 Tâche 1 — Couche métier : modèle `Etudiant`

### Étape 1.1 — Créer le projet

```
Android Studio → New Project → Empty Views Activity
├── Nom            : app
├── Company Domain : ma.fst.projet
├── Langage        : Java
└── Min SDK        : API 24+
```

### Étape 1.2 — `classes/Etudiant.java`

```java
package projet.fst.ma.app.classes;

public class Etudiant {
    private int    id;
    private String nom;
    private String prenom;

    /**
     * Constructeur utilisé pour créer un nouvel étudiant (sans id, géré par SQLite).
     */
    public Etudiant(String nom, String prenom) {
        this.nom    = nom;
        this.prenom = prenom;
    }

    /**
     * Constructeur vide requis pour reconstruire un étudiant lors d'une lecture BDD.
     */
    public Etudiant() { }

    // ── Getters / Setters ─────────────────────────────────────────────────────

    public int getId()            { return id; }
    public void setId(int id)     { this.id = id; }

    public String getNom()              { return nom; }
    public void setNom(String nom)      { this.nom = nom; }

    public String getPrenom()           { return prenom; }
    public void setPrenom(String prenom){ this.prenom = prenom; }
}
```

**Points clés :**
- `id` = clé primaire auto-incrémentée côté SQLite (ne pas renseigner à la création)
- `nom` / `prenom` = attributs métier
- Le constructeur vide est **obligatoire** pour la reconstruction depuis un `Cursor`

### ✅ Vérification tâche 1

- [x] Aucun import Android requis — classe Java pure
- [x] Compilation sans erreur

---

## 🗃️ Tâche 2 — Accès aux données : SQLiteOpenHelper + Service CRUD

### Étape 2.1 — `util/MySQLiteHelper.java`

```java
package projet.fst.ma.app.util;

import android.content.Context;
import android.database.sqlite.SQLiteDatabase;
import android.database.sqlite.SQLiteOpenHelper;

public class MySQLiteHelper extends SQLiteOpenHelper {

    private static final int    DATABASE_VERSION = 1;
    private static final String DATABASE_NAME    = "ecole";  // Nom du fichier SQLite

    // Script SQL de création de la table
    private static final String CREATE_TABLE_ETUDIANT =
            "create table etudiant(" +
            "id INTEGER primary key autoincrement," +
            "nom TEXT," +
            "prenom TEXT)";

    public MySQLiteHelper(Context context) {
        super(context, DATABASE_NAME, null, DATABASE_VERSION);
    }

    /**
     * Appelé automatiquement lors du premier accès à la base.
     * Crée la table etudiant.
     */
    @Override
    public void onCreate(SQLiteDatabase db) {
        db.execSQL(CREATE_TABLE_ETUDIANT);
    }

    /**
     * Appelé quand DATABASE_VERSION augmente.
     * Stratégie simple pour TP : suppression + recréation.
     */
    @Override
    public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
        db.execSQL("DROP table if exists etudiant");
        this.onCreate(db);
    }
}
```

**Points clés :**

| Élément | Détail |
|---|---|
| `DATABASE_NAME = "ecole"` | Fichier créé dans `/data/data/<pkg>/databases/ecole` |
| `DATABASE_VERSION` | Incrémentez pour déclencher `onUpgrade` |
| `onCreate` | Exécuté une seule fois, au premier accès |
| `onUpgrade` | Drop + recreate (stratégie simple adaptée au TP) |

---

### Étape 2.2 — `service/EtudiantService.java`

```java
package projet.fst.ma.app.service;

import android.content.ContentValues;
import android.content.Context;
import android.database.Cursor;
import android.database.sqlite.SQLiteDatabase;
import android.util.Log;

import java.util.ArrayList;
import java.util.List;

import projet.fst.ma.app.classes.Etudiant;
import projet.fst.ma.app.util.MySQLiteHelper;

public class EtudiantService {

    private static final String TABLE_NAME = "etudiant";
    private static final String KEY_ID     = "id";
    private static final String KEY_NOM    = "nom";
    private static final String KEY_PRENOM = "prenom";
    private static final String[] COLUMNS  = {KEY_ID, KEY_NOM, KEY_PRENOM};

    private final MySQLiteHelper helper;

    public EtudiantService(Context context) {
        this.helper = new MySQLiteHelper(context);
    }

    // ── CREATE ────────────────────────────────────────────────────────────────

    /**
     * Insère un nouvel étudiant en base.
     * L'id est attribué automatiquement par SQLite (autoincrement).
     */
    public void create(Etudiant e) {
        SQLiteDatabase db = this.helper.getWritableDatabase();

        ContentValues values = new ContentValues();
        values.put(KEY_NOM,    e.getNom());
        values.put(KEY_PRENOM, e.getPrenom());

        db.insert(TABLE_NAME, null, values);
        Log.d("insert", e.getNom());

        db.close();
    }

    // ── UPDATE ────────────────────────────────────────────────────────────────

    /**
     * Met à jour un étudiant existant (identifié par son id).
     */
    public void update(Etudiant e) {
        SQLiteDatabase db = this.helper.getWritableDatabase();

        ContentValues values = new ContentValues();
        values.put(KEY_ID,     e.getId());
        values.put(KEY_NOM,    e.getNom());
        values.put(KEY_PRENOM, e.getPrenom());

        db.update(TABLE_NAME, values, "id = ?", new String[]{e.getId() + ""});
        db.close();
    }

    // ── READ ──────────────────────────────────────────────────────────────────

    /**
     * Recherche un étudiant par son id.
     * Retourne null si aucun étudiant trouvé.
     */
    public Etudiant findById(int id) {
        Etudiant e = null;
        SQLiteDatabase db = this.helper.getReadableDatabase();

        Cursor c = db.query(
                TABLE_NAME,           // Table
                COLUMNS,              // Colonnes à retourner
                "id = ?",             // Clause WHERE
                new String[]{String.valueOf(id)}, // Paramètre WHERE
                null, null, null, null
        );

        if (c.moveToFirst()) {
            e = new Etudiant();
            e.setId(c.getInt(0));       // Colonne 0 : id
            e.setNom(c.getString(1));   // Colonne 1 : nom
            e.setPrenom(c.getString(2)); // Colonne 2 : prenom
        }

        c.close();
        db.close();
        return e; // null si non trouvé
    }

    /**
     * Récupère tous les étudiants de la base.
     */
    public List<Etudiant> findAll() {
        List<Etudiant> eds = new ArrayList<>();
        String req = "select * from " + TABLE_NAME;

        SQLiteDatabase db = this.helper.getReadableDatabase();
        Cursor c = db.rawQuery(req, null);

        if (c.moveToFirst()) {
            do {
                Etudiant e = new Etudiant();
                e.setId(c.getInt(0));
                e.setNom(c.getString(1));
                e.setPrenom(c.getString(2));
                eds.add(e);
                Log.d("id = ", e.getId() + "");
            } while (c.moveToNext());
        }

        c.close();
        db.close();
        return eds;
    }

    // ── DELETE ────────────────────────────────────────────────────────────────

    /**
     * Supprime l'étudiant passé en paramètre (basé sur son id).
     */
    public void delete(Etudiant e) {
        SQLiteDatabase db = this.helper.getWritableDatabase();
        db.delete(TABLE_NAME, "id = ?", new String[]{String.valueOf(e.getId())});
        db.close();
    }
}
```

**Résumé des méthodes CRUD :**

| Méthode | Opération SQL | API Android |
|---|---|---|
| `create(Etudiant)` | `INSERT INTO etudiant` | `db.insert()` + `ContentValues` |
| `update(Etudiant)` | `UPDATE etudiant SET ... WHERE id=?` | `db.update()` |
| `findById(int)` | `SELECT * FROM etudiant WHERE id=?` | `db.query()` + `Cursor` |
| `findAll()` | `SELECT * FROM etudiant` | `db.rawQuery()` + `Cursor` |
| `delete(Etudiant)` | `DELETE FROM etudiant WHERE id=?` | `db.delete()` |

### ✅ Vérification tâche 2

- [x] Imports Android corrects (`SQLiteDatabase`, `Cursor`, `ContentValues`)
- [x] Compilation du projet sans erreur

---

## 🧪 Tâche 3 — Présentation : test Logcat

Avant de construire l'interface, valider les services via un test complet en Logcat.

### `MainActivity.java` (version test)

```java
package projet.fst.ma.app;

import android.os.Bundle;
import android.util.Log;

import androidx.appcompat.app.AppCompatActivity; // AndroidX (voir note compatibilité)

import projet.fst.ma.app.classes.Etudiant;
import projet.fst.ma.app.service.EtudiantService;

public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        EtudiantService es = new EtudiantService(this);

        // ── INSERT : 5 étudiants ──────────────────────────────────────────────
        es.create(new Etudiant("ALAMI",   "ALI"));
        es.create(new Etudiant("RAMI",    "AMAL"));
        es.create(new Etudiant("SAFI",    "MHMED"));
        es.create(new Etudiant("SELAOUI", "REDA"));
        es.create(new Etudiant("ALAMI",   "WAFA"));

        // ── READ ALL : afficher tous les étudiants ───────────────────────────
        Log.d("test", "=== Avant suppression ===");
        for (Etudiant e : es.findAll()) {
            Log.d(e.getId() + "", e.getNom() + " " + e.getPrenom());
        }

        // ── DELETE : supprimer l'étudiant avec id = 3 ────────────────────────
        es.delete(es.findById(3));

        // ── READ ALL après suppression ───────────────────────────────────────
        Log.d("delete", "=== Après suppression (id=3 absent) ===");
        for (Etudiant e : es.findAll()) {
            Log.d(e.getId() + "", e.getNom() + " " + e.getPrenom());
        }
    }
}
```

### Logs attendus dans Logcat

```
D/insert: ALAMI
D/insert: RAMI
D/insert: SAFI
D/insert: SELAOUI
D/insert: ALAMI
D/test: === Avant suppression ===
D/1: ALAMI ALI
D/2: RAMI AMAL
D/3: SAFI MHMED
D/4: SELAOUI REDA
D/5: ALAMI WAFA
D/delete: === Après suppression (id=3 absent) ===
D/1: ALAMI ALI
D/2: RAMI AMAL
D/4: SELAOUI REDA
D/5: ALAMI WAFA
```

### ✅ Vérification tâche 3

- [x] Lancer l'application sur émulateur ou appareil
- [x] Logcat filtré par `insert` ou par le nom du package
- [x] Avant suppression : 5 étudiants affichés
- [x] Après suppression : l'étudiant `id=3` n'apparaît plus

---

## 🎨 Tâche 4 — UI CRUD : layout + événements

### Étape 4.1 — `res/layout/activity_main.xml`

```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:paddingLeft="@dimen/activity_horizontal_margin"
    android:paddingRight="@dimen/activity_horizontal_margin"
    android:paddingTop="@dimen/activity_vertical_margin"
    android:paddingBottom="@dimen/activity_vertical_margin"
    android:orientation="vertical"
    tools:context=".MainActivity">

    <!-- Section Ajout -->
    <TextView
        android:id="@+id/textView"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Nom :"
        android:textAppearance="?android:attr/textAppearanceLarge" />

    <EditText
        android:id="@+id/nom"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Saisir le nom" />

    <TextView
        android:id="@+id/textView2"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Prenom :"
        android:textAppearance="?android:attr/textAppearanceLarge" />

    <EditText
        android:id="@+id/prenom"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Saisir le prénom" />

    <!-- Bouton Ajouter -->
    <Button
        android:id="@+id/bn"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center_horizontal"
        android:text="Valider" />

    <!-- Section Recherche / Suppression -->
    <TextView
        android:id="@+id/textView3"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="ID Etudiant :" />

    <EditText
        android:id="@+id/id"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:ems="10"
        android:inputType="numberSigned"
        android:hint="Saisir l'identifiant" />

    <!-- Bouton Chercher -->
    <Button
        android:id="@+id/load"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center_horizontal"
        android:text="Chercher" />

    <!-- Zone d'affichage du résultat -->
    <TextView
        android:id="@+id/res"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:textAppearance="?android:attr/textAppearanceLarge" />

    <!-- Bouton Supprimer -->
    <Button
        android:id="@+id/delete"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center_horizontal"
        android:text="Supprimer" />

</LinearLayout>
```

**Structure de l'interface :**

| Section | Composants | Action |
|---|---|---|
| Ajout | `EditText nom` + `EditText prenom` + `Button Valider` | Insérer un étudiant |
| Recherche | `EditText id` + `Button Chercher` | Afficher nom/prénom dans `TextView res` |
| Suppression | `Button Supprimer` | Supprimer l'étudiant dont l'id est saisi |

---

### Étape 4.2 — `MainActivity.java` (version UI)

```java
package projet.fst.ma.app;

import android.os.Bundle;
import android.util.Log;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;
import android.widget.Toast;

import androidx.appcompat.app.AppCompatActivity; // AndroidX (recommandé)

import projet.fst.ma.app.classes.Etudiant;
import projet.fst.ma.app.service.EtudiantService;

public class MainActivity extends AppCompatActivity {

    private static final String TAG = "EtudiantApp";

    // ── Vues — Section Ajout ──────────────────────────────────────────────────
    private EditText etNom;
    private EditText etPrenom;
    private Button   btnAdd;

    // ── Vues — Section Recherche / Suppression ────────────────────────────────
    private EditText etId;
    private Button   btnRechercher;
    private Button   btnSupprimer;
    private TextView tvRes;

    // ── Service CRUD ──────────────────────────────────────────────────────────
    private EtudiantService es;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        es = new EtudiantService(this);

        // Liaison des vues
        etNom        = findViewById(R.id.nom);
        etPrenom     = findViewById(R.id.prenom);
        btnAdd       = findViewById(R.id.bn);
        etId         = findViewById(R.id.id);
        btnRechercher = findViewById(R.id.load);
        btnSupprimer  = findViewById(R.id.delete);
        tvRes         = findViewById(R.id.res);

        // ── Bouton Valider (Ajouter) ──────────────────────────────────────────
        btnAdd.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                String nom    = etNom.getText().toString().trim();
                String prenom = etPrenom.getText().toString().trim();

                if (nom.isEmpty() || prenom.isEmpty()) {
                    Toast.makeText(MainActivity.this,
                            "Renseigner nom et prénom", Toast.LENGTH_SHORT).show();
                    return;
                }

                es.create(new Etudiant(nom, prenom));
                clearAddFields();

                // Afficher la liste en Logcat après l'ajout
                for (Etudiant e : es.findAll()) {
                    Log.d(TAG, e.getId() + " : " + e.getNom() + " " + e.getPrenom());
                }

                Toast.makeText(MainActivity.this, "Étudiant ajouté", Toast.LENGTH_SHORT).show();
            }
        });

        // ── Bouton Chercher ───────────────────────────────────────────────────
        btnRechercher.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                String txt = etId.getText().toString().trim();

                if (txt.isEmpty()) {
                    tvRes.setText("");
                    Toast.makeText(MainActivity.this, "Saisir un id", Toast.LENGTH_SHORT).show();
                    return;
                }

                Etudiant e = es.findById(Integer.parseInt(txt));

                if (e == null) {
                    tvRes.setText("");
                    Toast.makeText(MainActivity.this,
                            "Étudiant introuvable", Toast.LENGTH_SHORT).show();
                    return;
                }

                // Afficher le résultat dans le TextView
                tvRes.setText(e.getNom() + " " + e.getPrenom());
            }
        });

        // ── Bouton Supprimer ──────────────────────────────────────────────────
        btnSupprimer.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                String txt = etId.getText().toString().trim();

                if (txt.isEmpty()) {
                    Toast.makeText(MainActivity.this, "Saisir un id", Toast.LENGTH_SHORT).show();
                    return;
                }

                Etudiant e = es.findById(Integer.parseInt(txt));

                if (e == null) {
                    Toast.makeText(MainActivity.this,
                            "Aucun étudiant à supprimer", Toast.LENGTH_SHORT).show();
                    return;
                }

                es.delete(e);
                tvRes.setText(""); // Vider l'affichage après suppression
                Toast.makeText(MainActivity.this, "Étudiant supprimé", Toast.LENGTH_SHORT).show();
            }
        });
    }

    /** Vide les champs Nom/Prénom après un ajout. */
    private void clearAddFields() {
        etNom.setText("");
        etPrenom.setText("");
    }
}
```

**Logique de chaque bouton :**

| Bouton | Flux | Protection |
|---|---|---|
| `Valider` | Créer étudiant → vider champs → afficher Toast + Logcat | Champs vides vérifiés |
| `Chercher` | `findById(id)` → afficher dans `tvRes` | id vide + étudiant null gérés |
| `Supprimer` | `findById(id)` → `delete()` → vider `tvRes` | id vide + étudiant null gérés |

### ✅ Vérification tâche 4

- [x] **Ajouter** : renseigner Nom/Prénom → `Valider` → Toast confirmé + Logcat
- [x] **Chercher** : saisir un id existant → `Chercher` → `res` affiche "Nom Prénom"
- [x] **Supprimer** : saisir un id existant → `Supprimer` → étudiant disparu (vérifiable via Logcat ou nouvelle recherche)
- [x] **Cas d'erreur** : id vide ou étudiant inexistant → Toast informatif, pas de crash

---

## 🔄 Compatibilité AndroidX

`ActionBarActivity` est **obsolète**. Dans un projet Android Studio récent, remplacer :

```java
// AVANT (obsolète)
import android.support.v7.app.ActionBarActivity;
public class MainActivity extends ActionBarActivity { ... }

// APRÈS (AndroidX — recommandé)
import androidx.appcompat.app.AppCompatActivity;
public class MainActivity extends AppCompatActivity { ... }
```

> Le reste du code reste identique. Cette migration est déjà appliquée dans les exemples de ce rapport.

---

## 🔧 Dépannage

### `style/myStyle not found`
Définir `myStyle` dans `res/values/styles.xml` ou simplement **supprimer** `style="@style/myStyle"` dans le layout — les TextViews fonctionneront avec leur style par défaut.

### Crash `NullPointerException` lors d'une recherche d'id inexistant
`findById()` retourne `null` si l'id n'existe pas. Toujours tester avant d'utiliser le résultat :
```java
Etudiant e = es.findById(id);
if (e == null) {
    // Afficher un message, ne pas continuer
    return;
}
```
Cette protection est déjà incluse dans la version UI proposée.

### Ids inattendus (autoincrement SQLite)
SQLite attribue les ids automatiquement et ne les réutilise pas après suppression. Après plusieurs exécutions de la version test, les ids peuvent continuer à augmenter. Pour repartir d'une base neuve :
```
Android Studio → Device File Explorer
→ /data/data/<package>/databases/ → supprimer le fichier "ecole"
```
Ou désinstaller l'application depuis l'émulateur.

### Base de données non visible dans Device File Explorer
- Lancer l'application au moins une fois pour que la base soit créée
- Chemin : `/data/data/<package>/databases/ecole`

---

## 📊 Récapitulatif

| Composant | Rôle | Fichier |
|---|---|---|
| `Etudiant` | Modèle métier (id, nom, prenom) | `classes/Etudiant.java` |
| `MySQLiteHelper` | Création/upgrade de la BDD SQLite | `util/MySQLiteHelper.java` |
| `EtudiantService` | CRUD centralisé (create, findById, findAll, update, delete) | `service/EtudiantService.java` |
| `MainActivity` (test) | Validation des services via Logcat | `MainActivity.java` |
| `MainActivity` (UI) | Interface graphique CRUD complète | `MainActivity.java` |
| `activity_main.xml` | Layout avec champs, boutons, résultat | `res/layout/activity_main.xml` |

### Concepts clés maîtrisés

- ✅ **`SQLiteOpenHelper`** : cycle de vie de la base (`onCreate`, `onUpgrade`)
- ✅ **`ContentValues`** : insertion/mise à jour typée et sécurisée
- ✅ **`Cursor`** : parcours des résultats de requêtes SELECT
- ✅ **`db.query()`** : requête paramétrée (protection contre injections SQL)
- ✅ **`db.rawQuery()`** : requête SQL brute pour `findAll`
- ✅ **`db.close()`** : fermeture systématique pour éviter les fuites de ressources
- ✅ **Gestion null** : protection contre les crashes sur id inexistant

---

## 📁 Structure complète du projet

```
app/
├── app/src/main/
│   ├── java/projet/fst/ma/app/
│   │   ├── classes/
│   │   │   └── Etudiant.java
│   │   ├── util/
│   │   │   └── MySQLiteHelper.java
│   │   ├── service/
│   │   │   └── EtudiantService.java
│   │   └── MainActivity.java
│   └── res/
│       └── layout/
│           └── activity_main.xml
└── app/build.gradle
```

---

## 📚 Références

- [Android — SQLite](https://developer.android.com/training/data-storage/sqlite)
- [Android — SQLiteOpenHelper](https://developer.android.com/reference/android/database/sqlite/SQLiteOpenHelper)
- [Android — Cursor](https://developer.android.com/reference/android/database/Cursor)
- [Android — ContentValues](https://developer.android.com/reference/android/content/ContentValues)

---

*Rapport réalisé dans le cadre du cours Programmation Mobile : Android avec Java — ENSA Marrakech*  
*Zakaria Aouinati — Juin 2025*