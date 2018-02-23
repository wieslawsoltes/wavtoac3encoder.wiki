EncWAVtoAC3.CLI command-line version help.

# Usage

```
EncWAVtoAC3.CLI [options]
options:
--presets <input.presets>           Input presets file.
--preset,-p <index>                 Set current preset, default: 0.
--engines <input.engines>           Input engines file.
--engine,-e <index>                 Set current engine, default: 0.
--files <input.files|input.mux>     Input files or mux file.
--mono,-m                           Set multi-mono input files flag.
--input,-i <filename,...|*.wav>     Input file names or path with wildcard.
--output,-o <path|file.ac3>         Output path or output file name.
--help,-h                           Show command-line help.
```

# Examples

### Show help

```
EncWAVtoAC3.CLI --help
```

### Encode single file

```
EncWAVtoAC3.CLI -i file.wav
```

### Encode multiple files

```
EncWAVtoAC3.CLI -i file1.wav file2.wav
```

### Encode using files list

```
EncWAVtoAC3.CLI --files EncWAVtoAC3.files
```

### Encode multi-mono files

```
EncWAVtoAC3.CLI --mono --input 1.wav 2.wav 3.wav 4.wav 5.wav 6.wav --output file.ac3
```

### Set output path

```
EncWAVtoAC3.CLI -i file.wav -o "C:\Temp"
```

### Load custom presets

```
EncWAVtoAC3.CLI --presets custom.presets --preset 0 --files EncWAVtoAC3.files --output "C:\Temp"
```

### Load custom engines

```
EncWAVtoAC3.CLI --engines custom.engines --engine 0 --files EncWAVtoAC3.files --output "C:\Temp"
```

### Load custom presets and engines

```
EncWAVtoAC3.CLI --presets custom.presets --preset 0 --engines custom.engines --engine 0 --files EncWAVtoAC3.files --output "C:\Temp"
```

### Use file path wildcards

```
EncWAVtoAC3.CLI -i *.wav
```

```
EncWAVtoAC3.CLI -i "C:\Temp\*.wav"
```

```
EncWAVtoAC3.CLI -i file.wav -o "C:\Temp"
```

```
EncWAVtoAC3.CLI -i *.wav -o "C:\Temp"
```

```
EncWAVtoAC3.CLI -i "C:\Temp\*.wav" -o "C:\Temp\Encoded"
```

### Using file path wildcards in files list

`input.files`
```
C:\Temp1\*.wav
C:\Temp1\*.wav
```

```
EncWAVtoAC3.CLI --files input.files
```
