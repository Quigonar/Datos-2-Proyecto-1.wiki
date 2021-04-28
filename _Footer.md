Se hace uso de la estructura predefenida en c++ llamada vector para almacenar valores bajo una misma variable y realizar operaciones con esta, en un vector todos los valores almacenados deben ser del mismo tipo. Ejemplo:
```c++
#include <vector>
vector<string> addRef;
vector<string> lineSplit;
...
```
En donde se añadieron y accesaban todas las referencias que debian ser añadidas a la variables en el vector addRef y la linea separada por los espacios del string en lineSplit. 
Las variables almacenadas en el vector addRef las enviaba al servidor para aumentar la referencia de la variable y en el caso del vector lineSplit se evaluaba todas las posibilidades para saber si el sintaxis del codigo escrito por el usuario estaba correcto o no.

Tambien se hizo uso de listas doblemente enlazadas tanto en el servidor como en el cliente para almacenar y accesar informacion como las lineas del codigo, las variables que se envian para hacer offsets al servidor, y el RAM Live Viewer. Ejemplo:
```c++
class Node {
public:
   string name;
   string refname;
   string type;
   int refnum;
   int offset;
   Node* next;
   string mem;
}

class LinkedList {
public:
   Node* start;
   int size;
   Node* tail;
}
```
La informacion almacenada en los nodos de la lista enlazada fue utilizada, en el caso del cliente, para tener control de cada linea que el usuario ingreso y asi poder enviar el nodo al interpretador del codigo y que este se encargara de dividir y interpretar la linea, en el caso del servidor se utiliza para tener control sobre los offsets que se crean y las variables que se almacena en dicho offset, y por ultimo en el caso del RAM Live Viewer se utilizo para mantener y accesar las variables que se despliegan en el RAM Live Viewer del usuario

Al igual tambien se utilizo diccionarios para almacenar las variables en el lado del cliente para asi accesar a la informacion de las mismas de manera en la que no se sobresaturara el servidor. Ejemplo:
```c++
#include <map>
map<string, int> ints;
map<string, long> longs;
...
```
Las variables almacenadas en estos diccionarios fueron utilizadas, en los casos en el que se definiera una variable y se le sumara una variable ya definida, para accesar la informacion de la variable ya definida.