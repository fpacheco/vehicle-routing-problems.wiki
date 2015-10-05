[Documentacion de vrptools](http://imaptools.com:8080/docs/vrp2-doc/index.html)

# Comentarios generales

## osrmclient.h, osrmclient.cpp (clase OsrmClient)
Se define enlace estático con la biblioteca OSRM, su inicialización y métodos/funciones de consulta y retorno de información -originalmente viaroute- y luego locate y nearest. 

## node.h, node.cpp (clase Node)
Se definen elementos principales de los nodos nid (interno), id, x, y, hint, valid.
Se definen funciones básicas distancia a segmentos, distancias entre nodos, si un nodo esta a la derecha de un segmento.

## twnode.h, twnode.cpp (clase Twnode)
Hereda de Node.
Define los tipos de nodos: kStart, kPickup, kEnd y varios otros. Métodos para establecer y saber que tipo de nodo es. 
Demanda, apertura, cierre y calle en la que esta el nodo.

## tweval.h, tweval.cpp (clase Tweval)
Hereda de Twnode.
Se agregan elementos y datos relacionados con el path del vehiculo, nodos anteriores, tiempos, etc. 
Aparece evaluateOsrm que es el primero en referencias a OSRM.

## twc.h (clase TWC -Time Windows Compatibility-)
No hereda. Las ideas vienen de [paper](http://www.ajol.info/index.php/orion/article/viewFile/34244/6264). 

Aparecen tablas de tiempos y consultas 

## trashnode
```
#define Trashnode Tweval
```
Eso es todo.

## prob_trash.h, prob_trash.cpp  (clase Prob_Trash)
Carga los datos de entrada (excepto la matriz de tiempo) desde archivos de tiempo.

Luego pueden ser usados en la solución.

## trashprob.h, trashprob.cpp  (clase TrashProb)
Carga los datos de entrada desde estructura de datos, inclusive la matriz de tiempo.

## solution.h, solution.cpp  (clase Solution)
Hereda de Prob_Trash.

Encuentra la solución del problema.

 




 