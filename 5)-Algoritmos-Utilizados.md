# Algoritmos de Lógica CarpoolingTEC

## Algoritmo Dijkstra
Este algoritmo se utiliza para encontrar la ruta más corta desde un nodo inicio, hasta uno final, este algorimo se corre un a vez tomando en cuanta solo en destino de inicio, para después, pedirle que genere un camino desde un destino final, el cual, si no existe, se generará un camino nulo. 
Este algorimo funciona de la siguente forma:
1) Se marcan todos los destinos que no sean el inicial, como no explorados. 
2) Entre los vértices adyacentes al este se busca el que tenga el menor camino, para esto se utilizan dos funciones, la primera es la que busca los vecinos, luego a esta lista de vecinos, se busca cual es el que tenga el menor camino.
3) Con el nuevo vértice encontrado, se repite el proceso, hata llegar a nuestro destino, pero en este caso, se realiza, hasta llegar a todos los nodos que sea posible. Todos los caminos encontrados serán guardados den listas, para poder pedirlos en el siguiente paso.
4) Cuando el algoritmo termine se le coloca un destino final para pedirle el camino, el cual esta guardado en listas, lo único que faltaria por generar es una lista con los nodos. 
