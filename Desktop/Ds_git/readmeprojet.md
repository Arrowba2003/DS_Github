BIBLIOTHEQUE DE FONCTIONS (MODULES DU CODE & RESPONSABLES)

A. Catalogue (ajouter_livre, afficher_livres) - Responsable : Baha

Permet d'ajouter de nouveaux ouvrages au catalogue en verifiant l'unicite des identifiants et la validite des quantites. Permet egalement d'afficher tous les livres disponibles dans le catalogue.

B. Recherche (rechercher) - Responsable : Farouk

Permet de rechercher un livre par son titre, son auteur, sa categorie ou son identifiant.

C. Modification (modifier_livre) - Responsable : Farouk

Permet de rechercher un livre par son identifiant et de modifier ses informations : titre, auteur, categorie, annee et nombre d'exemplaires.

D. Suppression (supprimer_livre) - Responsable : Farouk

Permet de supprimer un livre du catalogue en utilisant son identifiant.

E. Menu Principal - Responsables : Farouk & Baha

Boucle interactive permettant d'acceder a toutes les fonctionnalites du programme.

DEMARCHE FACILE (GUIDE D'UTILISATION)

1. Prerequis :

Installez Python 3 (aucune bibliotheque externe requise).

2. Lancement du script :

Executez le fichier Python principal dans votre terminal :

python nom_du_script.py

3. Utilisation :

Lancez le programme et naviguez dans le menu interactif :

1 : Ajouter un livre

2 : Afficher les livres

3 : Rechercher un livre

4 : Modifier un livre

5 : Supprimer un livre

0 : Quitter

4. Gestion des donnees :

Les livres sont stockes dans une liste de dictionnaires directement dans le programme. Les modifications sont conservees pendant l'execution du programme, mais ne sont pas sauvegardees dans un fichier apres sa fermeture.

=====================================================================