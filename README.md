# Gestion d'une bibliothèque

Programme en console pour gérer les livres, les utilisateurs et les emprunts d'une bibliothèque. Écrit en C, avec des structures et des tableaux.

## Fonctionnalités

- Ajouter un livre (titre, auteur)
- Ajouter un utilisateur
- Emprunter et retourner un livre
- Lister les livres avec leur état (disponible ou emprunté)
- Sauvegarder les données dans `bibliotheque.dat` et les recharger au démarrage

## Compilation et lancement

Le code est du C standard. Avec GCC :

```bash
gcc -x c project_struct.cpp -o bibliotheque
./bibliotheque
```

## Structures de données

| Structure | Contenu |
| --- | --- |
| `Livre` | Identifiant, titre, auteur, état d'emprunt |
| `Utilisateur` | Identifiant, nom, liste des livres empruntés |

Limites : 1 000 livres et 100 utilisateurs, dans des tableaux de taille fixe.
