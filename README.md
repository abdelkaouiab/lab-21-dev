# 📱 NumberBook — Rapport Lab 21

## 📌 Contexte général

Le projet **NumberBook** est une application Android développée en Java permettant de lire les contacts du téléphone, les afficher, puis les envoyer vers un serveur distant afin de les stocker dans une base de données MySQL.

L’application permet également d’effectuer une recherche distante par nom ou numéro.

---

## 🎯 Objectifs pédagogiques

* Accéder aux contacts via ContentResolver
* Gérer les permissions Android
* Afficher les données avec RecyclerView
* Utiliser Retrofit pour communiquer avec une API REST
* Manipuler JSON (Gson)
* Connecter une application Android à un backend

---

## ✅ Résultat attendu

* Lecture des contacts
* Affichage dans RecyclerView
* Synchronisation avec serveur
* Stockage dans MySQL
* Recherche distante

---

## 🔄 Scénario de fonctionnement

1. L’utilisateur ouvre l’application
2. Permission READ_CONTACTS demandée
3. Lecture des contacts
4. Affichage dans RecyclerView
5. Synchronisation avec serveur
6. Stockage dans MySQL
7. Recherche distante
8. Affichage des résultats

---

# 🗄️ Base de données

## Création de la base

```sql
CREATE DATABASE IF NOT EXISTS numberbook
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;

USE numberbook;
```

## Création de la table

```sql
CREATE TABLE contact (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    phone VARCHAR(50) NOT NULL,
    source VARCHAR(50) DEFAULT 'mobile',
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

---

# 🌐 Backend (PHP)

## Structure

```
numberbook-api/
├── config/
├── model/
├── service/
├── api/
```

## Connexion base

```php
class Database {
    private $host = "localhost";
    private $dbName = "numberbook";
    private $username = "root";
    private $password = "";
    public $conn;

    public function getConnection() {
        try {
            $this->conn = new PDO(
                "mysql:host=" . $this->host . ";dbname=" . $this->dbName . ";charset=utf8mb4",
                $this->username,
                $this->password
            );
        } catch (PDOException $e) {
            echo $e->getMessage();
        }
        return $this->conn;
    }
}
```

## Service Contact

```php
class ContactService {
    public function insert($name, $phone) {}
    public function getAll() {}
    public function search($keyword) {}
}
```

## API insertion

```php
$data = json_decode(file_get_contents("php://input"), true);
```

## API recherche

```php
$keyword = $_GET['keyword'];
```

---

# 📱 Android

## Permissions

```xml
<uses-permission android:name="android.permission.READ_CONTACTS" />
<uses-permission android:name="android.permission.INTERNET" />
```

## Dépendances

```gradle
implementation 'com.squareup.retrofit2:retrofit:2.11.0'
implementation 'com.squareup.retrofit2:converter-gson:2.11.0'
implementation 'androidx.recyclerview:recyclerview:1.3.2'
```

---

# 🎨 Interface

```xml
<LinearLayout>
    <Button android:id="@+id/btnLoadContacts" />
    <Button android:id="@+id/btnSyncContacts" />
    <EditText android:id="@+id/etKeyword" />
    <Button android:id="@+id/btnSearch" />
    <RecyclerView android:id="@+id/recyclerViewContacts" />
</LinearLayout>
```

---

# 🧩 Modèles

## Contact.java

```java
public class Contact {
    private int id;
    private String name;
    private String phone;
}
```

## ApiResponse.java

```java
public class ApiResponse {
    private boolean success;
    private String message;
}
```

---

# 🚀 Conclusion

Ce lab permet de comprendre la communication entre Android et un serveur distant, la manipulation des données et la structuration d’une application moderne connectée.

---

## 🎯 Utilisation dans Canva

* Copier ce contenu
* Coller dans Canva (Document)
* Ajouter styles visuels
* Export PDF si nécessaire
