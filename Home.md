Command line scripts of TatooineMesher are documented in this wiki.

Switch to the corresponding script with the sidebar (right panel).

These script files are located in the `cli` folder.


## Usage

### Principle
The scripts are available in *command line* only.
To display the help message of a tool, use the `-h` argument.

Here is an example:
```bash
(cd cli && densify_profiles.py -h)
```

### Densify profiles
Exemple d'utilisation basique :
```bash
densify_profiles.py axe.i2s profils.i3s out.shp --pas_long 6 --pas_trans 4
```

![Illustration densificateur](media/densifier.png)

### Interpolateur/mailleur 2D
Exemple d'utilisation basique :
```bash
mesher_and_interpolator.py axe.i2s profils.i3s --pas_long 6 --pas_trans 4 --outfile_semis semis.shp --outfile_mesh maillage.slf
```

Sans lignes de contrainte  | Avec lignes de contrainte
-------------------------- | -------------------------
![Illustration A](media/lim_without_hardlines.png) | ![Illustration B](media/lim_with_hardlines.png)

### Génération d'un maillage 2D à partir d'un sous-modèle Crue10
Cet outil consiste à appliquer l'interpolateur/mailleur 2D aux données bathymétriques contenues dans un sous-modèle Crue10.
Un sous-maillage est réalisé pour chaque branche à traiter, à partir des données des EMH et des coordonnées géographiques des objets.

Exemple d'utilisation basique :
```bash
mesh_crue10_submodel_bathy.py in/Etu_VS2015_conc/Etu_VS2003_Conc.etu.xml Sm_VS2013_c10_octobre_2014 --types_branches 2 6 15 20 --outfile_mesh out/mesh.slf --outfile_semis out/points.shp --pas_long 8.0 --pas_trans 5.0
```

![Illustration A](media/mesh_crue10_submodel_bathy_VS2015_on_BK.png)

### Description des quelques arguments particuliers
Les arguments `attr_profils_travers` et `attr_epis` permettent de définir l'attribut à utiliser pour identifier
respectivement les profils et les épis.
Dans le cas d'un fichier shp, l'attribut doit exister dans le fichier et pour un fichier i3s, il faut saisir `Value`
pour lire la valeura affectée à chaque objet.
Si ces arguments ne sont pas renseignés, les objets sont simplement numéros à partir de 0.

L'outil `mesher_and_interpolator.py` dispose de l'argument `--constant_ech_long` pour spécifier comment les
points intermédiaires (entre 2 profils) sont ajoutés.
Si cet argument est renseigné, l'outil ajoutera un nombre de points constant longitudinalement.
Ainsi les points en sortie correspondront aux profils que le densificateur de profils aurait calculés.




## Supported file formats

### File for cross-sections

The following table summarizes the different file formats: 

Format        | Reading | Writing | Extension | Multiple Z*
--------------|---------|---------|-----------|-------------
BlueKenue     | X       | X       | *.i3s     | No
shp POINTZ    | X       | X       | *_pts.shp | Yes
shp POLYLINEZ | X       | X       | *.shp     | No
georefC       |         | X       | *.georefC | Yes

* Multiple elevations are necessary to define elevation at sediment layer interfaces.

* polignes (**i3s**, **shp**, **georefC**)
    * cross-sections are not necessarily ordered, the hydraulic axis being used to reorder them
    * cross-sections are described in the same direction (left bank to right or vice versa) 
* points (**_pts.shp**)
    * points are sorted to describe cross-sections in the same direction (left bank to right or vice versa)

### File for hydraulic axis
* supported file formats: **shp** or **i2s** 
* a single 2D polyline oriented from upstream to downstream 
* intersects all the cross-sections
* (the hydraulic axis is not considered as a constraint line and can therefore intersect them)

### File for constraint lines
* supported file formats: **shp** or **i2s** 
* constraint lines do not cross them
* constraint lines are oriented in the direction that the hydraulic axis

### File for meshes/surfaces
* supported file formats: **t3s** (BlueKenue), **LandXML** ou **slf** (Telemac)
* only the slf format can contain multiple variables
