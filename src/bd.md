# pour creer la base de donne "Club_Video"


Create Database Club_Video;

# ou encore 
CREATE DATABASE IF NOT EXISTS Club_Video;


# pour se connecter a la base de Donnes 
Use Club_Video;

# code pour creer la base donne 

## ici le nom de la bdd "location"
Create table location (
n_location INT AUTO_INCREMENT PRIMARY KEY,
dateLocation DATE  NOT NULL
);

# code pour creer la bdd de "titre"

Create table titre (
n_titre INT AUTO_INCREMENT PRIMARY KEY,
nom_titre VARCHAR(100) NOT NULL,
auteur VARCHAR(100) NOT NULL
);


# code pour creer la bdd de "abonne"

CREATE Table abonne (
n_abonne INT AUTO_INCREMENT PRIMARY KEY,
nom_abonne VARCHAR(100) NOT NULL,
addresse_abonne VARCHAR(100) NOT  NULL
);

# code pour creer la bdd de "categorie"

CREATE TABLE categorie (
n_categorie INT AUTO_INCREMENT PRIMARY KEY,
libelle_categorie VARCHAR(100) NOT  NULL
);






 