<img style="float: right" src="https://github.com/CNR-Engineering/TatooineMesher/raw/master/media/logo_tatooinemesher_256px.png" width="168px" />

The 4 command line scripts of TatooineMesher are documented in this wiki:
* [[densify_profiles.py]] : interpolate intermediate cross-sections
* [[mesher_and_interpolator.py]]: mesh and interpolate from a set of cross-sections
* [[mesh_crue10_run.py]] : visualize Crue10 model geometry and results
* [[mesh_mascaret_run.py]] : visualize Mascaret model geometry and results

These script files are located in the `cli` folder.


## Usage

### Principle
The scripts are available in *command line* only.
To display the help message of a tool, use the `-h` argument.

Here is an example:
```bash
cd cli
densify_profiles.py -h
```
