# Proyecto Hito 1: Los asintomaticos
Bienvendido al Wiki del proyecto Hito 1 del equipo de los asintomaticos!
En esta página se explicarán las funciones y métodos realizados para el proyecto, además de algunos ejemplos que demuestran su funcionamiento.

_(Nota: Para compilar el código del proyecto es necesario el uso de la herramienta de software CMAKE tanto para CLion 2020.2.1 o Visual Studio Code última versión)_
***
## Grafos
Los grafos implementados en el proyecto se dividen en dos categorías, los dirigidos y los no dirigidos. Al igual que en tareas anteriores, los grafos están basados en una estructura de vértices y aristas, donde los vértices tienen un ID y un _value_. Las aristas unen los vértices mediante el uso de IDs y se diferencian mediante un peso o _weight_. Las funciones `createEdge()` e `insertVertex()` hacen los mencionado anteriormente. La función `deleteEdge()` elimina una arista; la función `isConnected()` verifica la conexión entre dos vértices; la función `empty()` pregunta si el vértice se encuentra vacío; y la función `findById()` recorre todos los vértices hasta encontrar el pedido por el usuario según su ID.

Las grafos `UnDirectedGraph` y `DirectedGraph` son dos aplicaciones de la estructura mencionada anteriormente que se diferencian por el tipo de conexión que tienen los vértices entre ellos mismos. Para el primer grafo, los vértices se encuentran conectados por aristas dirigidas a otros vértices. El segundo grafo no tiene esta característica, sus conexiones no son dirigidas.

## Algoritmos
Para este proyecto se añadieron los algoritmos de Prim y Kruskal. Estos algoritmos basados en grafos son bastante útiles para ordenar objetos según una jerarquía o peso. Kruskal parte de un vértice aleatorio, Prim  sin embargo, requiere de un vértice madre para funcionar. El ejemplo que se usó para demostrar el funcionamiento de ambos algoritmos se muestra en la siguiente imagen.

![](https://i.imgur.com/rceHpnw.jpeg)
1. Ejemplo de grafo

Cuando se elige el algoritmo de Prim en el Menú, la consola mostrará el ejemplo mostrado anteriormente, puesto que ya se encuentra cargado en el programa. Lo mismo sucede cuando se elige el algoritmo de Kruskal en el Menú. Las respuestas de la consola se muestran a continuación de manera gráfica.

![](https://i.imgur.com/mW8WQOw.jpeg)
2. Grafo ejemplo según el algoritmo de Prim

![](https://i.imgur.com/7P2rOcZ.jpeg)
3. Grafo ejemplo según el algoritmo de Kruskal

## Parser
Para la primera entrega del proyecto se pidió crear una función capaz de leer un archivo JSON para luego convertirlo en un grafo. El archivo `parser.h` hace exactamente lo pedido gracias al uso de la librería RapidJSON. La función `readJSON()` lee el archivo JSON seleccionado y guarda los valores en una estructura tipo nodo con varios atributos; la función `clear_parser()` no elimina el documento leído, sino reestablece las variables de la estructura. La función `uGraphMake()` genera el grafo con aristas no dirigidas a partir del documento "parseado"; por otro lado, `dGraphMake()` genera el grafo con aristas dirigidas a partir del documento "parseado". 

Este documento tiene como información todos los aeropuertos del Perú. Al ser leído y transformado a grafo, los vértices se generan con los nombres de los aeropuertos (con su respectivo ID), y la arista se genera a base a la heurística, que se calcula con los valores de latitud y longitud. Esto permite obtener la distancia entre aeropuertos. Finalmente, las funciones `Get_ID()`, `euclid()`, `get_la` y `get_lo` obtienen el ID, la heurística, la latitud y la longitud respectivamente.

## Menu
El menú  es la interface creada en la consola para que el usuario pueda interactuar con el programa. Cuando el programa se compila, el menú muestra las siguientes opciones:
* Grafo Dirigido
* Grafo No Dirigido
* Grafo a base de un documento JSON
* Grafo Prim
* Grafo Kruskal
* Salir

El usuario tiene la opción de digitar entre los números del 1-6 para elegir la opción deseada. En caso se escoga un número erróneo el programa le pedirá al usuario digitar nuevamente una opción correcta.