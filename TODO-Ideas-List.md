This is my personal list of things to do or ideas of features one could implement. If you have an idea about a new feature, please add an issue/pull request.

* ``mapcrafter_markers`` is *so slow*, make it multi threaded!
* Solve issues with Leaflet
* ~~Automatically generate markers from signs (extended_config_markergen2)~~
  * ~~Add option to hide empty signs~~
* Refactoring
  * Top-down rendermode?
    * -> a better, more flexible way to generate block images is required
  * ~~Refactor threading~~
    * ~~Better thread-management with dynamic work distribution~~
    * Maybe even multiprocessing and distributed rendering (later on...)
* ~~Add options to specify default view of every map~~
* JPEG and/or Indexed PNG support to decrease the disk usage of rendered maps?
* Implement all blocks...