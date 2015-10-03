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
A solicitud del cliente, es necesario salirse del motor de base de datos. Lo mas sencillo es crear una biblioteca de enlace dinámico que resuelva el problema. Con es biblioteca se pueden crear programas de distintos tipo que resuelven el problema.

_**Estado:**_ _realizado_.

### Modificar vrptools para que acepte nuevos cambio
A solicitud del cliente, es necesario salirse del motor de base de datos. Lo mas sencillo es crear una biblioteca de enlace dinámico que resuelva el problema.

 