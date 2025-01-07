# Fonctionnalités SMART du programme

## 1. Importation de Produits
- **Spécifique** : Permet d’ajouter des produits à l’inventaire en important un ou plusieurs fichiers CSV contenant des informations sur les stocks.  
- **Mesurable** : Les produits des fichiers CSV sont ajoutés à la base de données SQLite, avec vérification du nombre de lignes insérées.  
- **Atteignable** : L’utilisateur utilise la commande `import fichier.csv` pour charger les données dans le système.  
- **Réaliste** : Basé sur l’utilisation de `csv` et `sqlite3`, des technologies adaptées à la gestion de données structurées.  
- **Temporel** : L’importation d’un fichier CSV prend moins de 2 secondes pour un fichier standard de 1000 lignes.  

---

## 2. Recherche et Filtrage des Produits
- **Spécifique** : Permet de rechercher un produit en filtrant par nom, catégorie, prix minimum et maximum.  
- **Mesurable** : Affiche uniquement les produits correspondant aux critères spécifiés.  
- **Atteignable** : Accessible via la commande `search -n "Nom" -c "Catégorie" -min 100 -max 500`.  
- **Réaliste** : Exécute une requête SQL sur la base de données `inventory.db` pour retrouver les résultats.  
- **Temporel** : La recherche renvoie les résultats en moins de 2 secondes, même pour une base contenant plus de 10 000 produits.  

---

## 3. Génération de Rapports d’Inventaire
- **Spécifique** : Crée un rapport récapitulatif listant les stocks, leur valeur et leur répartition par catégorie.  
- **Mesurable** : Génère un fichier `.txt` ou `.csv` contenant les **totaux des stocks**, la valeur totale des produits, et une ventilation par catégorie.  
- **Atteignable** : Accessible via la commande `report fichier.txt`.  
- **Réaliste** : Utilise des requêtes SQL pour récupérer et formater les données avant de les écrire dans un fichier.  
- **Temporel** : Génère un rapport en moins de 5 secondes pour une base de 5000 produits.    

---

## 4. Interface Utilisateur CLI
- **Spécifique** : Interface en ligne de commande permettant d’exécuter les fonctionnalités du programme.  
- **Mesurable** : Propose un menu interactif affichant les commandes disponibles (`import`, `search`, `report`, `quit`).  
- **Atteignable** : L’utilisateur accède au shell interactif en lançant `python inventory_cli.py`.  
- **Réaliste** : Basé sur le module `cmd` de Python, une solution standard pour les interfaces en ligne de commande.  
- **Temporel** : Lancement du shell en moins de 1 seconde après l’exécution du script.  

---

## 5. Tests Unitaires pour Garantir la Fiabilité
- **Spécifique** : Vérifie le bon fonctionnement des fonctionnalités comme **l’importation, la recherche et la génération de rapports**.  
- **Mesurable** : Utilise `unittest` pour tester chaque fonction et afficher les résultats (`OK` ou `FAILED`).  
- **Atteignable** : L’utilisateur exécute `python -m unittest test_product_tracker.py` pour lancer tous les tests.  
- **Réaliste** : Basé sur des bases de données temporaires (`tempfile`), permettant d’exécuter les tests sans modifier les données réelles.  
- **Temporel** : L’ensemble des tests s’exécute en moins de 10 secondes.  


# Rapport sur l’utilisation des outils d’IA
Pour ce projet, j’ai principalement utilisé Claude.ai et ChatGPT pour m’aider sur la partie code. Claude.ai a été particulièrement efficace pour structurer et générer du code clair et fonctionnel. Il m’a aidé à organiser mes scripts en plusieurs fichiers, à améliorer la logique de mes fonctions et à optimiser certaines parties du code. Il comprenait bien mes demandes et proposait des solutions adaptées sans trop d’erreurs.

En revanche, ChatGPT a été moins efficace car il avait parfois du mal à saisir précisément ce que je voulais. Il générait du code parfois incorrect ou peu optimisé, ce qui m’a obligé à tester et modifier plusieurs fois ses suggestions. Pour les recherches SQL et la gestion de fichiers CSV, ses réponses étaient souvent approximatives.

Au final, Claude.ai a été l’outil le plus utile, notamment pour structurer mon code et éviter certaines erreurs. Il m’a permis de gagner du temps en proposant des solutions plus précises et en m’aidant à organiser mon projet de manière plus propre. 
