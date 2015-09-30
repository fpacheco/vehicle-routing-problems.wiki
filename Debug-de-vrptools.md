# Compilar vrptools y test001 en modo debug
Ir a la carpeta shared
```bash
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Debug ..
make
```
Se crea la biblioteca de enlace dinámico.

Instalar el paquete nemiver de Ubuntu
```bash
cd tests
nemiver ./test001
```

Listo.