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

bde_volume.set_recovery_password("599907-126192-034078-378543-435050-262383-683309-100661")

bde_volume.open("image.raw")

bde_volume.close()
```

**Note that the explicit call to close is not required.**

## Open volume using a file-like object
```
import pybde

file_object = open("image.raw", "rb")

bde_volume = pybde.volume()

bde_volume.set_recovery_password("599907-126192-034078-378543-435050-262383-683309-100661")

bde_volume.open_file_object(file_object)

bde_volume.close()
```

**Note that the explicit call to close is not required.**

## Combining pybde with pytsk3
```
import pybde
import pytsk3

class Bde_Volume_Img_Info(pytsk3.Img_Info):
  def __init__(self, volume):
    self.volume = volume
    super(Bde_Volume_Img_Info, self).__init__()

  def read(self, offset, size):
    self.volume.seek(offset)
    return self.volume.read(size)

  def get_size(self):
    return self.volume.get_size()


bde_volume = pybde.volume()

bde_volume.set_recovery_password(
    "599907-126192-034078-378543-435050-262383-683309-100661")

bde_volume.open("bde_volume.raw")

img = Bde_Volume_Img_Info(bde_volume)

fsi = pytsk3.FS_Info(img)
```

## Also see
```
import pybde

help(pybde)
help(pybde.volume)
```

