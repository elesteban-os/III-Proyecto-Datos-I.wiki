## Descripción de Algoritmos realizados
### Clase Graph
- Graph(City[], int[], int[], int[][]): Constructor que crea una lista de nodos dado un arreglo de ciudades y de posiciones x y y para los nodos, además recibe una matriz de adyacencia para las aristas
- createEdges(): método que usa la matriz de adyacencia almacenada para crear aristas entre los nodos
- resetNodes(): método que devuelve algunos valores de los nodos, que son modificados en el algoritmo Dijkstra y de no reiniciarse afectarían próximos usos, a su valor inicial
### Clase Node
- Node(City, int, int): Constructor que crea un nodo dada una ciudade y posiciones x y y para su lugar en la interfaz gráfica
- addEdgeTo(Node): método que crea una arista hacia otro nodo y la guarda en una lista 
- getEdgeWeightTo(Node): método que busca y retorna el peso de la arista que apunta al nodo dado 
- getAdjacentss(): método que obtiene los nodos a los que apuntan todos los ejes del nodo actual y devuelve una lista con estos
- getters y setters
### Clase Edge
- Edge(Node, Node): Constructor que crea una arista dado un nodo del que parte y un nodo al que llega, además utiliza el API de Google para obtener la distancia entre sus ciudadess y calcular el tiempo que toma ir de uno a otra a 80km/h
- getters
### Clase City
- City(String, String, String, String, String): Constructor que crea una ciudad dados diferentes strings con datos sobre esta
- getInfo(): método que retorna un String con toda la información de la ciudad
- getters
### Clase QuickSort
- sort(City[]): método que recibe un arreglo de ciudades a ordenar alfabeticamente y retorna un arreglo de Strings con los nombres de las ciudades ordenados
- quickSort(int, int): método recursivo que elige un pivote y ordena los elementos mayores y menores que el pivote
### Clase Dijkstra
- getShorestPath(Node, Node): método que recibe un nodo de origen para calcular la distancia más corta de este hacia todos los demás, para esto se añaden todos sus nodos adyacentes a una lista de no visitados, se cambia el camino más corto de cada uno, por el que proviene del origen, y se empieza a analizar cada nodo en la lista de no visitados, agregando los adyacentes de cada uno a la lista de no visitados si no están en una lista de visitados, y visitando cada nodo cambiando sus caminos por los más cortos y cambiándolos a la lista de los visitados, hasta que la lista de no visitados se encuentre vacía, en este momento se usa el nodo de destino introducido, para retornar una lista enlazada con el camino más corto a este desde el origen dado
- getCLosestNode(Node ArrayList<Node>): método que recibe el último nodo visitado y una lista de nodos por visitar, y retorna el nodo de la lista más cercano al último visitado 
- getMinimumDistance(Node, Node): método que recibe dos nodos y verifica si el camino del sengudo al primero es más corto que el camino más corto que guarda el primero, si este camino es más corto se reemplaza 