# MEA

<div align="center">
    <img src="https://raw.githubusercontent.com/MalekGuez/RentCar/main/assets/MEA.png" alt="MEA"/>
</div>

# Script 

```sql
CREATE TABLE  Vehicule  (
   id  INTEGER NOT NULL PRIMARY KEY IDENTITY,
   modele  VARCHAR(50) NOT NULL,
   marque VARCHAR(50) NOT NULL,
   prix FLOAT NOT NULL,
)

CREATE TABLE  Utilisateur (
    id INTEGER NOT NULL IDENTITY PRIMARY KEY, 
    username VARCHAR(50) NOT NULL,
    mdp VARBINARY(MAX) NOT NULL,
    nom VARCHAR(50) NOT NULL,
    prenom VARCHAR(50),
    administrateur INTEGER NOT NULL
)

CREATE TABLE  Reservation (
   id INTEGER NOT NULL IDENTITY PRIMARY KEY,
   dateR  DATETIME NOT NULL,
   total  DOUBLE PRECISION NOT NULL,
   idUtilisateur INTEGER references Utilisateur
)

CREATE TABLE  LigneReservation (
   idReservation INTEGER NOT NULL references Reservation,
   idVehicule INTEGER NOT NULL references Vehicule,
   duree INTEGER NOT NULL,
  PRIMARY KEY ( idReservation,  idVehicule )
)
```

# Jeu de données 

## Ajout de véhicule 
```sql
INSERT INTO Vehicule (modele, marque, prix) VALUES 
	('Swift', 'Suzuki', 16290),
        ('Golf SW', 'Volkswagen', 31680),
	('A3', 'Audi', 29935),
	('A1', 'Audi', 22280),
	('SERIE 2', 'BMW', 34650),
	('X1', 'BMW', 32800),
	('Astra', 'Opel', 25050),
	('Corsa', 'Opel', 16900),
	('Insignia', 'Opel', 39950),
	('Golf', 'Volkswagen', 30685),
	('Coccinelle', 'Volkswagen', 16990),	
	('Clio', 'Renault', 17100),
	('Megane', 'Renault', 28800)
```

## Ajout d'un administrateur

```sql
INSERT INTO Utilisateur (username, mdp, nom, prenom, administrateur) VALUES
('admin', HASHBYTES('SHA2_256', 'admin'), 'admin', 'admin', 1)
```
