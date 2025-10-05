# 💱 Devise Converter API

Bienvenue sur le projet **Devise Converter** ! Cette API Spring Boot vous permet de convertir des montants d'une devise à une autre en temps réel grâce à l'intégration d'une API externe de taux de change.

---

## 📌 Fonctionnalités

- **Conversion de devises** : Envoyez la devise source, la devise cible et le montant à convertir.
- **Taux de change en temps réel** : Récupération automatique des taux via une API externe (ex : Exchangerate-API).
- **Gestion des erreurs** : Prise en charge des devises invalides et des problèmes de connexion à l’API externe.
- **Documentation interactive** : Testez facilement l’API via Swagger UI.

---

## ⚙️ Prérequis

- **IDE recommandé** : IntelliJ IDEA (ou tout IDE compatible Java)
- **Outils de test** : Swagger UI, Postman
- **Environnement** : JDK 21, Maven

### 🚀 Importation du projet

1. Clonez ce dépôt ou téléchargez-le.
2. Ouvrez le dossier du projet dans votre IDE.
3. Laissez l'IDE configurer les dépendances automatiquement (Maven).

---

## 🧪 Tester l'application avec Swagger

- [Swagger UI](http://localhost:8080/swagger-ui.html)
- [Swagger UI (alternative)](http://localhost:8080/swagger-ui/index.html)

---

## ▶️ Lancer l'application

Dans le terminal, à la racine du projet :

```bash
mvn spring-boot:run
```
Ou utilisez le bouton "run" de votre IDE (ex : IntelliJ).

---

## 📬 Exemple de requête JSON

```json
{
  "from": "usd",
  "to": "eur",
  "amount": 50
}
```
```json
{
  "from": "eur",
  "to": "usd",
  "amount": 150
}
```
```json
{
  "from": "USD",
  "to": "EUR",
  "amount": 100
}
```

---

## ✨ Auteur

- Cyriel

N'hésitez pas à contribuer ou à ouvrir une issue pour toute suggestion ou problème ! +237691966716