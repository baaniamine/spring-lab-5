
## Description
Intégration de **Spring IoC** avec **Hibernate ORM** pour gérer la persistance d'une entité `Product` dans MySQL. La configuration est entièrement en Java (pas de XML), et les transactions sont gérées automatiquement par Spring via `@Transactional`.

## Architecture
```
entities/   → Product                (entité JPA : id, name, price)
dao/        → IDao<T>                (interface CRUD générique)
metier/     → ProductDaoImpl         (implémentation Hibernate + @Repository)
util/       → HibernateConfig        (config Spring : DataSource, SessionFactory, TransactionManager)
            → TestHibernate          (vérifie la connexion Spring/Hibernate)
Presentation2.java                   (main : crée et sauvegarde un produit)
application.properties               (config BDD MySQL)
```

## Deux points d'entrée

**`TestHibernate`** — vérifie que le contexte Spring démarre correctement :
- Confirme que la `SessionFactory` est bien initialisée
- Confirme que le `HibernateTransactionManager` est bien configuré

**`Presentation2`** — exécution principale :
- Crée un `Product` (nom = "Produit 1", prix = 100.0)
- Le sauvegarde en base via `productDao.create()`
- Affiche une confirmation dans la console

## Configuration BDD (`application.properties`)
- Base de données : `test` sur `localhost:3306`
- Utilisateur : `root`
- `ddl-auto=update` → la table `Product` est créée automatiquement

## Concepts clés
- `@Repository` — déclare `ProductDaoImpl` comme bean Spring
- `@Transactional` — Spring ouvre/ferme la transaction automatiquement
- `LocalSessionFactoryBean` — pont entre Spring et Hibernate
- `HibernateTransactionManager` — gestion des transactions Hibernate par Spring

## Captures d'exécution

### Presentation2 — sauvegarde du produit
<img width="1336" height="721" alt="image" src="https://github.com/user-attachments/assets/bbbd0a69-ec2e-4005-acb7-16eeb610756f" />


### TestHibernate — vérification de la connexion
<img width="1392" height="476" alt="image" src="https://github.com/user-attachments/assets/e956874c-4f79-4ea2-a89b-04ed2cdd9a52" />
