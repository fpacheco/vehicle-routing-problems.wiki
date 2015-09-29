# Compilar vrptools y test001 en modo debug
Ir a la carpeta shared
```bash
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Debug ..
make
```
Se crea la biblioteca de enlace dinámico.

Instalar el paquete demiver de Ubuntu
```bash
cd tests
demiver ./test001
```

Listo.