# Esquema general
Es necesario que vrptools pueda levantar contenedores solo si están a la derecha del recorrido.

## A nivel de OSRM
Modificar _**nearest plugin de OSRM**_ para que de datos adicionales del eje donde esta el PhantomNode (nodo virtual en la proyección del punto ingresado sobre el eje cercano):

1. agregar parámetro de respuesta _**one_way**_ que es 1 si la calle es de una sola vía y 0 si es de dos vías; 
2. agregar parámetros _**forward_node_id**_, _**reverse_node_id**_: que son _**id**_ internos (unsigned int) de OSRM de los nodos del eje, en particular si el eje es de una sola vía entonces reverse_node_id es el valor limite de unsigned int (ver _std::numeric_limits<unsigned int>::max()_);
3. agregar parámetro de respuesta _**name_id**_ que es numero interno de la calle.

_**Estado:**_ _realizado_.

## A nivel de vrptools

### vrptools como biblioteca de enlace dinámico de GNU/Linux
A solicitud del cliente, es necesario salirse del motor de base de datos. Con ello, el motor de base de datos y la interfaces del usuario podrán estar en servidores distintos a los de donde esta OSRM y vrptools (que deben estar en el mismo servidor).  

Lo mas sencillo es crear una biblioteca de enlace dinámico que resuelva el problema. 

Con es biblioteca se pueden crear programas de distintos tipo que resuelven el problema.

_**Estado:**_ _realizado_.

### Modificar vrptools para que tome datos del plugin modificado
A nivel de interface con OSRM es necesario:
* agregar getOsrmNearest: obtiene -a partir de un punto pasado por el usuario- las coordenadas del punto sobre el eje, si la calle es de dos vias, y los id de los nodos de la calle (todo a nivel de OSRM, nada que ver con OSM); 
* agregar getOsrmLocate: obtiene -a partir de un punto pasado por el usuario- las coordenadas del nodo físico (intersección de calles) mas cercano al punto de ingreso indicado por el usuario.

_**Estado:**_ _realizado_.

### Considerar levante por la derecha
El esquema seria:

1. el usuario pasa los datos de contenedores;
2. se usa nearest para saber si alguno esta sobre calle de dos vias;
3. para los contenedores en calles de dos vias: 
  * se usa plugin locate de OSRM (el punto de entrada es el PhantomNode y no el contenedor) para determinar las coordenadas del nodo físico mas cercano;
  * con ese nodo físico y el PhantomNode se determina la geometria parcial del eje;
  * se determina el sentido para que el contenedor sea levantado por la derecha;
  * para ese sentido se agrega un punto anterior y otro posterior al PhantomNode.

Excepciones: si los contenedores estan ubicados en el mismo eje se debe ser cuidadoso con la selección de los puntos anterior y posterior para evitar recorridos inadecuados.

```
|                                           |
|                                           |
NI=======PNA===PNC===PNP===================NJ
|               !                           |
|               !                           | 
                PC                          |
                                            NK


=== calle de dos vías
|   otras calles  
NI, NJ, NK = Nodos fisicos de la red de calles
PC = Contenedor
PNC = PhantomNode del PC
PNA = Punto adicional (anterior) para forzar levante por la derecha 
PNP = Punto adicional (posterior) para forzar levante por la derecha??
```
_**Estado:**_ _20%_.


* en twnode.h (la clase Twnode en baseClasses, que extiende la clase Node) se definen los tipos de nodos. Agregar un tipo de nodo kPhantom?. Agregar si el nodo antes o despues? agregar el id del nodo físico real?;
* en trashprob (que extiende la clase Prob_trash) se cargan realmente los nodos al problema. En ese momento encontrar la geometría del eje y los nodos phantom para resolver el problema de levante por la derecha;   
 
 