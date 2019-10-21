```
usage: mesher_and_interpolator.py [-h] [--verbose]
                          [--infile_constraint_lines INFILE_CONSTRAINT_LINES]
                          [--attr_cross_sections ATTR_CROSS_SECTIONS]
                          [--long_step LONG_STEP]
                          (--lat_step LAT_STEP | --nb_pts_lat NB_PTS_LAT)
                          [--dist_max DIST_MAX] [--project_straight_line]
                          [--infile_epis INFILE_EPIS] [--attr_epis ATTR_EPIS]
                          [--dist_corr_epi DIST_CORR_EPI]
                          [--constant_long_disc]
                          [--interp_constraint_lines {LINEAR,FINITE_DIFF,CARDINAL}]
                          [--interp_values {LINEAR,B-SPLINE,AKIMA,PCHIP,CUBIC_SPLINE,BILINEAR,BICUBIC,BIVARIATE_SPLINE}]
                          [--outfile_mesh OUTFILE_MESH]
                          [--outfile_nodes OUTFILE_NODES]
                          infile_axis infile_cross_sections

mesher_and_interpolator.py

Channel mesher and/or interpolator from cross-sections

optional arguments:
  -h, --help            show this help message and exit
  --verbose, -v         increase output verbosity (default: False)
  --infile_constraint_lines INFILE_CONSTRAINT_LINES
                        fichier d'entrée de lignes de contrainte (*.shp,
                        *.i2s) (default: None)
  --attr_cross_sections ATTR_CROSS_SECTIONS
                        attribut pour identifier les profils en travers
                        (default: None)
  --long_step LONG_STEP
                        longitudinal space step (in m) (default: None)
  --lat_step LAT_STEP   lateral space step (in m) (default: None)
  --nb_pts_lat NB_PTS_LAT
                        number of nodes crosswise (default: None)
  --dist_max DIST_MAX   distance de recherche maxi des 'intersections fictifs'
                        pour les limites de lits (en m) (default: 0.01)
  --project_straight_line
                        modifie les profils avec une projection plane sur la
                        ligne berge-à-berge (default: False)
  --constant_long_disc  méthode de calcul du nombre de profils interpolés
                        entre profils : par profil (constant, ie True) ou par
                        lit (variable, ie False) (default: False)
  --interp_constraint_lines {LINEAR,FINITE_DIFF,CARDINAL}
                        méthode d'interpolation des coordonnées des lignes de
                        contraintes (default: LINEAR)
  --interp_values {LINEAR,B-SPLINE,AKIMA,PCHIP,CUBIC_SPLINE,BILINEAR,BICUBIC,BIVARIATE_SPLINE}
                        méthode d'interpolation (transversale ou 2D) pour les
                        valeurs (default: LINEAR)

Compulsory input files:
  infile_axis           fichier d'entrée de l'axe hydraulique (*.shp, *.i2s)
  infile_cross_sections
                        fichier d'entrée de profils en travers (*.shp, *.i3s)

Parameters to define lateral groynes (optional):
  --infile_epis INFILE_EPIS
                        input file for groynes (*.shp, *.i3s) (default: None)
  --attr_epis ATTR_EPIS
                        attribute to identify groynes (default: None)
  --dist_corr_epi DIST_CORR_EPI
                        distance around groynes to modify nodes close to them
                        (should be less than lateral and longitudinal space
                        step) (default: None)

Output files:
  --outfile_mesh OUTFILE_MESH
                        output mesh file. Supported formats: slf (Telemac),
                        t3s (BlueKenue), and xml (LandXML for GIS) (default:
                        None)
  --outfile_nodes OUTFILE_NODES
                        output points set file with mesh nodes (*.shp, *.xyz)
                        (default: None)
```

