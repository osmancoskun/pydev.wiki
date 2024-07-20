# CPU Information Retrieval

This document explains the code for retrieving CPU information from the `/proc/cpuinfo` file and returning an instance of the `CPU` class.

## Code Overview

The following code provides functions to parse the `/proc/cpuinfo` file and extract relevant CPU details. The `get` function reads the file, processes the data, and returns an instance of the `CPU` class with the gathered information.

### `get()`

Parses the `/proc/cpuinfo` file to extract CPU information and creates an instance of the `CPU` class with this information.

**Returns:**

| Attribute   | Description                                           |
|-------------|-------------------------------------------------------|
| `model`     | The CPU model name.                                 |
| `microcode` | The microcode version.                              |
| `core_no`   | The number of CPU cores.                            |
| `thread_no` | The number of threads.                              |
| `vendor`    | The CPU vendor.                                     |
| `device`    | A fixed string `"CPU"` indicating the type of device.|



```py
from pydev import cpu

cpu_info = cpu.get()
print("CPU Model:", cpu_info.model)
print("CPU Vendor:", cpu_info.vendor)
print("CPU Microcode:", cpu_info.microcode)
print("CPU Cores:", cpu_info.core_no)
print("CPU Threads:", cpu_info.thread_no)
```
