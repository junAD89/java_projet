# pour creer la base de donne "Club_Video"


Create Database Club_Video;

# ou encore 
CREATE DATABASE IF NOT EXISTS Club_Video;


# pour se connecter a la base de Donnes 
Use Club_Video;

# code pour creer la base donne 

## ici le nom de la bdd "location"
Create table location (
n_location INT PRIMARY KEY,
dateLocation DATE  NOT NULL
);

# code pour creer la bdd de "titre"

Create table titre (
n_titre INT PRIMARY KEY,
nom_titre VARCHAR NOT NULL,
auteur VARCHAR NOT NULL,
);


# code pour creer la bdd de "abonne"

CREATE Table (
n_abonne INT PRIMARY KEY,
nom_abonne VARCHAR NOT NULL,
addresse_abonne VARCHAR NOT  NULL,
);

# code pour creer la bdd de "categorie"

CREATE categorie (
n_categorie INT PRIMARY KEY,
libelle_categorie VARCHAR NOT  NULL,
);






 