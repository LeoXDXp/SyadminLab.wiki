# write_mdf_tracks

Función que recibe un pandas dataframe con la información necesaria para formatear la salida en formato MTrack [mdf](https://imagescience.org/meijering/software/mtrackj/format/). Permite cambiar la columna mediante la que se realiza la agrupación de puntos de un track.

Es llamada al final del flujo, después de _extend_merged_track_

## Dependencias

* Librerias (Python): pandas, math, random
```python
       import random
       import math
       import pandas as pd
```

## Ejemplo

`write_to_mdf(df_merged_rev, "merged_tracks_angles_view45-manualfix.mdf", grpby_col='merged_id')`

## Código Fuente

Código fuente disponible como gist en [write_to_mdf](https://gist.github.com/LeoXDXp/9a49c21d686dd480e0e189348d925255)

## Funciones relacionadas
* [read_mdf_tracks](#)
* [read_mdfs_basic](#)
* [create_track_slices_csv](#)