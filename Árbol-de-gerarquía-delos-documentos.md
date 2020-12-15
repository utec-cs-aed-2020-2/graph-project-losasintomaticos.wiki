De la carpeta root se encuentran las cinco carpetas necesarias para el funcionamiento del proyecto, además del main.cpp En la primera carpeta, pasando de superior a inferior, el cmake-build-debug es la carpeta que compila el proyecto usando CMAKE. Esta carpeta se genera al principio y contiene los archivos necesarios para el funcionamiento de todo el proyecto.

Luego, dentro de la carpeta "Graph" se encuentran archivos como "graph.h", "DirectedGraph.h", "UndirectedGraph.h" y el "parser.h". Aquellos tienen las funciones necesarias para generar grafos; además, el parser genera un grafo a partir de un documento .JSON. Por otro lado, la carpeta "Algorithms" contiene los algoritmos del segundo hito. En la pagina del hito 2 hay más información sobre cada algoritmo.

La carpeta "include" es la librería usada por el rapidJSON para leer el archivo JSON. Esta contiene los archivos necesarios para el funcionamiento de la librería.

Dentro de la carpeta "Parser/Data" están los archivos JSON que pueden ser parseados. Finalmente, en la carpeta "Tester" se encuentra el archivo "TestMenu.h" donde se encuentra el código test para los algoritmos implementados.
