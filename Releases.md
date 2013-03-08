# Releases

## 1.3.0
Nouvelle fonctionnalités
=================
* WMSBrowser: connaître si la couche est ajoutable et interrogeable.
* Menu: Ajout d'un plugin menu.
* Interrogation: Refonte complète de l’interrogation,possibilité
d'interroger la carte sans activer l’outil (clik ou CTRL + drag),
interrogations des WMS ajouter par le WMSBrowser.
* Mobile: Redirection sur l'interface mobile améliorée pour les tablettes.
* Print: Possibilité de mettre le print en haut à droite.
* Redligning: Possibilité de redimensionner et de déplacer les
rectangle et les cercles, ajout de nouveaux attributs.
* Mobile: Ajout de x, y, zoom dans l'URL
* Mobile: Authentification dans l'application.
* Redligning: ajout des objets dessiner dans le permien.

Bugfix et autre
----------------------
* Mobile: Suppression des delta (problème avec certain téléphone).
* Mobile: Howto pour la créations d'une deuxième application mobile.
* Récupération du plugin d'ajout des coordonnée de la souri dans une toolbar.
* ScaleChoser: Possibilité d'arrondir les échelles.
* FullTextSearch: Possibilité de configurer les limites.
* GoogleEarth: Ajout des layer KML dans GoogleEarth.
* ScaleLine: Use geodesic measure.
* Petit nettoyage.

Listes complètes
-------------------------
https://github.com/camptocamp/cgxp/issues?milestone=4&page=1&state=closed
https://github.com/camptocamp/c2cgeoportal/issues?milestone=7&page=1&sort=created&state=closed

Remarques
========
Actuellement on a besoin de checkouter la version trunk de OWSLib:
https://github.com/geopython/OWSLib
Normalement le problème est régler la deuxième semaine de janvier car
une nouvelle version est prévue.

Pour mettre a jours
==============
c2cgeoportal
------------------
http://docs.camptocamp.net/c2cgeoportal/integrator/update_application.html#update-c2cgeoportal
avec comme version 1.3rc1
Faites attension d'avoir la nouvelle version de OWSLib (0.6.0) la
règle devrais être ajoutée pour la rc2

CGXP
---------
cd <package>/static/lib/cgxp
git fetch
git checkout 1.3rc1
git submodule sync
git submodule update --init
