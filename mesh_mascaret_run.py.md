```
usage: mesh_mascaret_run.py [-h] [--verbose] [--infile_res INFILE_RES]
                          [--dist_max DIST_MAX] [--long_step LONG_STEP]
                          (--lat_step LAT_STEP | --nb_pts_lat NB_PTS_LAT)
                          [--constant_long_disc] [--lang {en,fr}]
                          infile_geo outfile_mesh

mesh_mascaret_run.py

Mesh Mascaret geometry and results if specified

optional arguments:
  -h, --help            show this help message and exit
  --verbose, -v         increase output verbosity (default: False)
  --long_step LONG_STEP
                        longitudinal space step (in m) (default: None)
  --lat_step LAT_STEP   lateral space step (in m) (default: None)
  --nb_pts_lat NB_PTS_LAT
                        number of nodes crosswise (default: None)

Mascaret input files:
  infile_geo            Mascaret geometry file (*.georef, *.georefC)
  --infile_res INFILE_RES
                        Mascaret results file (*.opt, *.rub) (default: None)

Parameters to generate the 2D mesh:
  --dist_max DIST_MAX   maximum search distance to rescue intersections for
                        limits (in m) (default: 0.01)
  --constant_long_disc  method to compute the number of intermediate profiles:
                        per profile (constant, ie True) or per bed (variable,
                        ie False) (default: False)

Output file:
  outfile_mesh          Telemac results file
  --lang {en,fr}        language for standard variables in output file
                        (default: fr)
```

