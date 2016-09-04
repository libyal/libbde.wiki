# Python development

## Get version
```
import pybde

pybde.get_version()
```

## Open volume
```
import pybde


bde_volume = pybde.volume()

bde_volume.open("image.raw")

bde_volume.close()
```

The explicit call to bde_volume.close() is not required.

## Open volume using a file-like object
```
import pybde


file_object = open("image.raw", "rb")

bde_volume = pybde.volume()

bde_volume.open_file_object(file_object)

bde_volume.close()
```

The explicit call to bde_volume.close() is not required.

## Also see
```
import pybde

help(pybde)
help(pybde.volume)
```

