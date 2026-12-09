# Flotte Open Skiff

Application web en français pour suivre le matériel des Open Skiff du club.

## Utilisation

Ouvrez `index.html` dans un navigateur récent. Ajoutez les bateaux de la flotte,
puis renseignez l’état, la disponibilité et les observations de leur safran,
leur dérive, leur bôme, leur coque, leur voile, leur haut de mât et leur bas
de mât. Le menu « Stock » en haut à gauche filtre l’inventaire par type de
matériel ; l’entrée « Mâts » regroupe le haut et le bas de mât. Le bouton de
thème permet de passer du mode clair au mode sombre, et mémorise ce choix.

Le menu « Actions » en haut à droite permet d’importer des classeurs Excel
(`.xlsx` ou `.xls`) ou CSV, et d’exporter l’inventaire en `.xlsx`. L’import
fusionne les bateaux par numéro de voile ou par nom ; il ne remplace pas toute
la flotte. L’export produit les feuilles `Bateaux` et `Materiel`, prêtes à être
réimportées.

Les modifications sont enregistrées automatiquement dans le stockage local du
navigateur. La bibliothèque de lecture Excel est chargée depuis le CDN SheetJS ;
une connexion Internet est nécessaire pour importer ou exporter des classeurs.

Les données restent sur l’appareil et dans le navigateur utilisés : cette
version ne synchronise pas les inventaires entre plusieurs membres du club.
L’ancien inventaire local (`openskiff_db_v4`) est repris automatiquement lors
de la première ouverture si des coques y sont enregistrées.
