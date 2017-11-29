# Prerequisites

```
git clone https://github.com/wieslawsoltes/wavtoac3encoder.git
cd wavtoac3encoder
git submodule update --init --recursive
```

# Install Visual Studio 2017

* [VS 2017](https://www.visualstudio.com/pl/downloads/)

# Windows 7 SDK

For Windows XP compatibility program is compiled using `Platform Toolset` for `Visual Studio 2017 - Windows XP (v141_xp)`.

For more details please read [Configuring Programs for Windows XP](https://msdn.microsoft.com/en-us/library/jj851139.aspx).

# Build Solution
```
Open EncWAVtoAC3.sln in Visual Studios 2017 or above.
```

# Dependencies

* [MfcToolkit](https://github.com/wieslawsoltes/MfcToolkit)
* [AftenWindowsBuilds](https://github.com/wieslawsoltes/AftenWindowsBuilds)
* [Aften Website](http://aften.sourceforge.net/)
* [Aften Sources](http://sourceforge.net/projects/aften/)
* [TinyXml-2 v5.0.1](https://github.com/leethomason/tinyxml2)