```dat_file_functions``` is a utility module that helps with the bulk import and export of data to and from ```.dat``` files. It contains two functions, one for import and one for export.

<hr>

# Util Functions

### fort_import
```fort_import(domain,dat_str)```

Bulk imports GFortran data from a ```.dat``` file.

#### **Parameters:**
| type | name | details |
|------|------|---------|
| Domain_Params | domain | The domain to pull nx, ny, and nz data from. | 
| string | dat_str | The file name of the ```.dat``` file to pull data from. |

#### **Returns:**
np.array

<hr>

### fort_export
```fort_export(data, dat_str)```

Saves np.array data to a ```.dat``` file.

#### **Parameters:**
| type | name | details |
|------|------|---------|
| np.array | data | The data to be saved. |
| string | dat_str | The file name of the ```.dat``` to save the data to. | 

#### **Returns:**
None