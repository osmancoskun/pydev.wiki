# Disk Information Retrieval

This document explains the code for retrieving disk information from the `/sys/block` directory and returning instances of the `Disk` class.

## Code Overview

The following code provides functions to extract disk details from the `/sys/block` directory. The `get` function processes the directory and yields instances of the `Disk` class with the gathered information.


### `get()`

Generator function to retrieve disk information from the `/sys/block` directory.

**Yields:**

| Attribute        | Description                                                |
|------------------|------------------------------------------------------------|
| `size`           | The size of the disk in 512-byte sectors.                 |
| `device`         | The model name of the disk.                               |
| `serial`         | The serial number of the disk.                             |
| `firmware_rev`   | The firmware revision of the disk.                         |

**Example Usage:**

```py
from pydev import disk
disks = disk.get()
for disk_info in disks:
    print("Disk Size:", disk_info.size)
    print("Disk Device:", disk_info.device)
    print("Disk Serial:", disk_info.serial)
    print("Disk Firmware Revision:", disk_info.firmware_rev)