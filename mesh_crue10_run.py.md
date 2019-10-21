```
usage: mesh_crue10_run.py [-h] [--verbose] [--dist_max DIST_MAX]
                          [--long_step LONG_STEP]
                          (--lat_step LAT_STEP | --nb_pts_lat NB_PTS_LAT)
                          [--constant_long_disc]
                          [--interp_constraint_lines {LINEAR,FINITE_DIFF,CARDINAL}]
                          [--interp_values {LINEAR,B-SPLINE,AKIMA,PCHIP,CUBIC_SPLINE,BILINEAR,BICUBIC,BIVARIATE_SPLINE}]
                          [--project_straight_line]
                          [--infile_rcal INFILE_RCAL]
                          [--calc_unsteady CALC_UNSTEADY]
                          [--infile_dem INFILE_DEM]
                          [--branch_types_filter BRANCH_TYPES_FILTER [BRANCH_TYPES_FILTER ...]]
                          [--branch_patterns BRANCH_PATTERNS [BRANCH_PATTERNS ...]]
                          [--floodplain_step FLOODPLAIN_STEP]
                          infile_etu model_name

________________________________________________________________________________

mesh_crue10_run.py

Génération d'un fichier résultat 2D (format Telemac) avec plusieurs variables et éventuellement plusieurs temps.
La taille des éléments du maillage est controlable.

Si un fichier rcal est spécifié alors on peut traiter :
- tous les calculs permanents
- un calcul transitoire en spécifiant son nom dans l'argument `--calc_unsteady`

Les variables écrites dans le fichier de sortie sont :
* FOND
* IS LIT ACTIVE (0 = lit inactif, 1 = lit actif)
* FROTTEMENT (moyenne sur la verticale si plusieurs valeurs)
* Les variables supplémentaires si un résultat est lu sont :
    * HAUTEUR D'EAU (la variable 'Z' est nécessaire)
    * VITESSE SCALAIRE (seulement si la variable 'Vact' est présente)
________________________________________________________________________________

~> Optional arguments:
  -h, --help            show this help message and exit
  --verbose, -v         increase output verbosity (default: False)
  --dist_max DIST_MAX   distance de recherche maxi des 'intersections fictifs'
                        pour les limites de lits (en m) (default: 0.01)

Crue10 input model and run (and the optional DEM):
  infile_etu            Crue10 study file (*.etu.xml)
  model_name            model name
  --infile_rcal INFILE_RCAL
                        Crue10 results file (*.rcal.xml) (default: None)
  --calc_unsteady CALC_UNSTEADY
                        name of the unsteady file (otherwise considers all
                        steady calculations) (default: None)
  --infile_dem INFILE_DEM
                        Raster file (geoTIFF format) containing bottom
                        elevation for the "casiers" in the floodplain (*.tif)
                        (default: None)

~> Mesher/interpolator parameters:
  --long_step LONG_STEP
                        longitudinal space step (in m) (default: None)
  --lat_step LAT_STEP   lateral space step (in m) (default: None)
  --nb_pts_lat NB_PTS_LAT
                        number of nodes crosswise (default: None)
  --constant_long_disc  method de calcul du nombre de profils interpolés entre
                        profils : par profil (constant, ie True) ou par lit
                        (variable, ie False) (default: False)
  --interp_constraint_lines {LINEAR,FINITE_DIFF,CARDINAL}
                        interpolation method for X and Y coordinates of
                        constraint lines (default: LINEAR)
  --interp_values {LINEAR,B-SPLINE,AKIMA,PCHIP,CUBIC_SPLINE,BILINEAR,BICUBIC,BIVARIATE_SPLINE}
                        interpolation method (crosswise for 1D or global 2D)
                        for values (default: LINEAR)
  --project_straight_line
                        project cross-sections along a straight line (linking
                        cross-section bounds) (default: False)
  --floodplain_step FLOODPLAIN_STEP
                        floodplain space step (in m) (default: None)

~> Parameters to select/filter branches:
  --branch_types_filter BRANCH_TYPES_FILTER [BRANCH_TYPES_FILTER ...]
                        types of branches to consider (default: [1, 2, 20])
  --branch_patterns BRANCH_PATTERNS [BRANCH_PATTERNS ...]
                        list of patterns to filter branches which name does
                        not contain any pattern (default: None)
```

