```
usage: densify_cross_sections.py [-h] [--verbose]
                          [--infile_constraint_lines INFILE_CONSTRAINT_LINES]
                          [--attr_cross_sections ATTR_CROSS_SECTIONS]
                          [--long_step LONG_STEP]
                          (--lat_step LAT_STEP | --nb_pts_lat NB_PTS_LAT)
                          [--dist_max DIST_MAX] [--project_straight_line]
                          infile_axis infile_cross_sections outfile_sections

densify_cross_sections.py

Interpolate intermediate cross-sections

positional arguments:
  outfile_sections      output file containing interpolated cross-sections
                        (*.i3s, *.georefC, *.shp)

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

Compulsory input files:
  infile_axis           fichier d'entrée de l'axe hydraulique (*.shp, *.i2s)
  infile_cross_sections
                        fichier d'entrée de profils en travers (*.shp, *.i3s)
```

