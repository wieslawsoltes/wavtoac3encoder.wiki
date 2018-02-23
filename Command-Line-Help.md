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

Examples:
```
EncWAVtoAC3.CLI --help
```
```
EncWAVtoAC3.CLI --files EncWAVtoAC3.files
```
```
EncWAVtoAC3.CLI --presets EncWAVtoAC3.presets --preset 0 --engines EncWAVtoAC3.engines --engine 0 --files EncWAVtoAC3.files --output "C:\Temp"
```
```
EncWAVtoAC3.CLI --mono --input 1.wav 2.wav 3.wav 4.wav 5.wav 6.wav --output file.ac3
```
```
EncWAVtoAC3.CLI -i file.wav
```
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

Using wildcard in *.files:
`input.files`:
```
C:\Temp1\*.wav
C:\Temp1\*.wav
```
```
EncWAVtoAC3.CLI --files input.files
```