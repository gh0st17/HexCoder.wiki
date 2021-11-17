# Programm help

```
Usage: /cygdrive/c/Users/aleks/Desktop/HexCoder-GCC [-m {p|a|b}] [-d {e|d}] [--hash {None|MD5|SHA256|SHA512}] [-b blockSize] {-f filePath} [-a actionsFilePath] [-t threadsCount] | -c | --view | -h
-m, --method            p - Password, a - Actions, b - Both. Default Password
-d, --decrypt           Decrypt mode. Default Encrypt (unset)
    --hash              Hash algorithm for password. Default is SHA256
-b,                     Block size as power of two. Default 28 (256Mb)
-f, --file              File path
-a, --actions           Actions file path
-t,                     Threads count from 1 to SYSTEM_AVAILABLE. Default SYSTEM_AVAILABLE
-c, --create            Open menu for creating and save actions
                        Parameters above will be ignore
    --view              View actions
                        Parameters above will be ignore
-h, --help              Print this message
```
  
# Examples

Encrypt file via password and actions with block size 128Mb with SHA512
  
`.\HexCoder-MSVC.exe -m b -b 27 -a C:\..\..\actions.hca --hash SHA512 -f C:\..\..\file.ext`

Or using relative paths
  
`.\HexCoder-MSVC.exe -m b -b 27 -a actions.hca --hash SHA512 -f file.ext`

Decrypt file
  
`.\HexCoder-MSVC.exe -d -m b -a actions.hca --hash SHA512 -f file.ext`

Create actions

`.\HexCoder-MSVC.exe -c`
  
1. Enter **1** to open editor
2. Follow the instruction
3. Enter **2** to save
4. Enter filename

View actions file

`.\HexCoder-MSVC.exe -a actions.hca --view`
    
Also available reading **any** file as actions file