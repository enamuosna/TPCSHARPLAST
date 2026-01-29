# AnsoMaster_2 - TP C# Classes et Objets

## Description du projet

Ce projet est une application console C# qui démontre l'utilisation de la programmation orientée objet avec deux classes principales :
- **BankCustomer** : Représente un client bancaire
- **BankAccount** : Représente un compte bancaire

## Structure du projet

```
AnsoMaster_2/
├── Program.cs           # Point d'entrée du programme
├── BankCustomer.cs      # Classe BankCustomer
├── BankAccount.cs       # Classe BankAccount
├── AnsoMaster_2.csproj  # Fichier de projet
└── README.md            # Ce fichier
```

## Caractéristiques principales

### Classe BankCustomer
- **Champs publics** : FirstName, LastName
- **Champ readonly** : CustomerId (généré automatiquement et unique)
- **Champ statique privé** : s_nextCustomerId
- **Constructeur statique** : Initialise s_nextCustomerId avec une valeur aléatoire
- **Constructeur** : Accepte firstName et lastName, génère un CustomerId unique

### Classe BankAccount
- **Champs publics** : AccountNumber (readonly), Balance, AccountType
- **Champ statique public** : InterestRate
- **Champ readonly** : CustomerId
- **Champ statique privé** : s_nextAccountNumber
- **Constructeur statique** : Initialise s_nextAccountNumber et InterestRate
- **Deux constructeurs** :
  1. Accepte uniquement customerIdNumber
  2. Accepte customerIdNumber, balance, et accountType

## Comment exécuter le projet

### Avec Rider JetBrains (ou Visual Studio)

1. Ouvrez Rider
2. Sélectionnez "Open Solution or Project"
3. Naviguez vers le dossier `AnsoMaster_2` et ouvrez `AnsoMaster_2.csproj`
4. Appuyez sur F5 ou cliquez sur le bouton "Run" pour exécuter

### Avec la ligne de commande

```bash
cd AnsoMaster_2
dotnet run
```

## Sortie attendue

Le programme affichera des informations sur 3 clients bancaires et leurs 3 comptes associés :

```
BankCustomer 1: Tim Shao 0014653176
BankCustomer 2: Lisa Shao 0014653177
BankCustomer 3: Sandy Zoeng 0014653178
Account 1: Account # 12885967, type Checking, balance 0, rate 0, customer ID 0014653176
Account 2: Account # 12885968, type Checking, balance 1500, rate 0, customer ID 0014653177
Account 3: Account # 12885969, type Checking, balance 2500, rate 0, customer ID 0014653178
```

**Note** : Les numéros de compte et les IDs clients seront différents à chaque exécution car ils sont générés aléatoirement.

## Concepts C# démontrés

- Création de classes et d'objets
- Constructeurs (parameterless et avec paramètres)
- Champs publics, privés, statiques et readonly
- Constructeurs statiques
- Namespace et organisation du code
- Génération d'IDs uniques avec incrémentation
- Le mot-clé `this`
