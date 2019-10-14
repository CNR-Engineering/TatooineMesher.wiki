```
usage: mesher_and_interpolator.py [-h] [--verbose]
                          [--infile_lignes_contraintes INFILE_LIGNES_CONTRAINTES]
                          [--attr_profils_travers ATTR_PROFILS_TRAVERS]
                          [--pas_long PAS_LONG]
                          (--pas_trans PAS_TRANS | --nb_pts_trans NB_PTS_TRANS)
                          [--dist_max DIST_MAX] [--project_straight_line]
                          [--infile_epis INFILE_EPIS] [--attr_epis ATTR_EPIS]
                          [--dist_corr_epi DIST_CORR_EPI]
                          [--constant_ech_long]
                          [--interp_lignes_contraintes {LINEAR,FINITE_DIFF,CARDINAL}]
                          [--interp_values {LINEAR,B-SPLINE,AKIMA,PCHIP,CUBIC_SPLINE,BILINEAR,BICUBIC,BIVARIATE_SPLINE}]
                          [--outfile_mesh OUTFILE_MESH]
                          [--outfile_semis OUTFILE_SEMIS]
                          infile_axe infile_profils_travers

mesher_and_interpolator.py

Channel mesher and/or interpolator from cross-sections

optional arguments:
  -h, --help            show this help message and exit
  --verbose, -v         increase output verbosity (default: False)
  --infile_lignes_contraintes INFILE_LIGNES_CONTRAINTES
                        fichier d'entrée de lignes de contrainte (i2s ou shp)
                        (default: None)
  --attr_profils_travers ATTR_PROFILS_TRAVERS
                        attribut pour identifier les profils en travers
                        (default: None)
  --pas_long PAS_LONG   pas d'interpolation longitudinal (en m) (default:
                        None)
  --pas_trans PAS_TRANS
                        pas d'interpolation transversal (en m) (default: None)
  --nb_pts_trans NB_PTS_TRANS
                        nombre de noeuds transveralemen (default: None)
  --dist_max DIST_MAX   distance de recherche maxi des 'intersections fictifs'
                        pour les limites de lits (en m) (default: 0.01)
  --project_straight_line
                        modifie les profils avec une projection plane sur la
                        ligne berge-à-berge (default: False)
  --constant_ech_long   méthode de calcul du nombre de profils interpolés
                        entre profils : par profil (constant, ie True) ou par
                        lit (variable, ie False) (default: False)
  --interp_lignes_contraintes {LINEAR,FINITE_DIFF,CARDINAL}
                        méthode d'interpolation des coordonnées des lignes de
                        contraintes (default: LINEAR)
  --interp_values {LINEAR,B-SPLINE,AKIMA,PCHIP,CUBIC_SPLINE,BILINEAR,BICUBIC,BIVARIATE_SPLINE}
                        méthode d'interpolation (transversale ou 2D) pour les
                        valeurs (default: LINEAR)

Fichiers d'entrée obligatoires:
  infile_axe            fichier d'entrée de l'axe hydraulique (i2s ou shp)
  infile_profils_travers
                        fichier d'entrée de profils en travers (i3s ou shp)

Parameters to define lateral groynes (optional):
  --infile_epis INFILE_EPIS
                        input file for groynes i3s/shp (default: None)
  --attr_epis ATTR_EPIS
                        attribute to identify groynes (default: None)
  --dist_corr_epi DIST_CORR_EPI
                        distance around groynes to modify nodes close to them
                        (should be less than lateral and longitudinal space
                        step) (default: None)

Output files:
  --outfile_mesh OUTFILE_MESH
                        mesh file. Supported formats: slf (Telemac), t3s
                        (BlueKenue), and xml (LandXML for GIS) (default: None)
  --outfile_semis OUTFILE_SEMIS
                        semis de points au format xyz (correspond to mesh
                        nodes) (default: None)
```

