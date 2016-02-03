
### Installation
* composer install
* php app/console doctrine:database:create
* php app/console doctrine:schema:update --force
* php app/console doctrine:fixture:load
* php app/console fos:user:create 
* php app/console fos:user:promote (avec pour role SUPER_ADMIN)



### Ajouter une route
* dans le dossier src/tncy/schoolbundle/resources/config/routing.yml
* duppliquer une route existante, , renommer
* dans le dossier src/tncy/schoolbundle/controller/
* ajouter une méthode dans le controller correspondant à celui saisi dans la route

### Ajouter une nouvelle entité
* dans le dossier src/tncy/schoolbundle/entity
* duppliquer une entité existante, renommer, ajouter des champs
* generer les getter/setters php app/console doctrine:generate:entities TNCYSchoolBundle
* generer la table via l'orm  php app/console doctrine:schema:update --force

### Ajouter des données (fixtures)
* dans le dossier src/tncy/schoolbundle/datafixture
* duppliquer une classe existante, renommer, changer l'ordre de chargement des fixtures
* ajouter des objets dans la méthode load, puis faire un flush
* pour charger les nouvelles données : php app/console doctrine:fixture:load

### Ajouter une admin
* dans le dossier src/tncy/schoolbundle/admin
* duppliquer une classe existante, renommer, ajouter des champs
* dans le dossier src/tncy/schoolbundle/resources/config/admin.yml
* duppliquer un service en changeant le nom
* dans le dossier app/config/conf/sonata.yml
* ajouter un item au bon endroit dans la dashboard

### Modifier le menu
* dans le dossier src/tncy/schoolbundle/menu
* duppliquer un lien existante, renommer, modifier la route

