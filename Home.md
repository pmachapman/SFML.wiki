## Building in Visual Studio
Debug DLL:
```
cd \source\repos\SFML
cmake -G"NMake Makefiles" ./ -DCMAKE_BUILD_TYPE=Debug
nmake
```
Release DLL:
```
cd \source\repos\SFML
cmake -G"NMake Makefiles" ./
nmake
```
