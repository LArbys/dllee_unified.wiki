This page contains instructions for building the repository on the GPVMs.

First, clone the repository and setup the submodules. Best to work on `/uboone/app`. (You only do this the first time you build this repo.)

```
[ tmw@uboonebuild01 larbys ]$ git clone https://github.com/larbys/dllee_unified
...
```

Setup, the submodules (only do this the first time you build the repo.)

```
[ tmw@uboonebuild01 dllee_unified ]$ git submodule init
Submodule 'Geo2D' (https://github.com/LArbys/Geo2D) registered for path 'Geo2D'
Submodule 'LArCV' (https://github.com/LArbys/LArCV) registered for path 'LArCV'
Submodule 'LArOpenCV' (https://github.com/NevisUB/LArOpenCV) registered for path 'LArOpenCV'
Submodule 'cilantro' (https://github.com/nutufts/cilantro) registered for path 'cilantro'
Submodule 'larlite' (https://github.com/LArLight/larlite) registered for path 'larlite'
Submodule 'larlitecv' (https://github.com/LArbys/larlitecv) registered for path 'larlitecv'
[ tmw@uboonebuild01 dllee_unified ]$ git submodule update
```

