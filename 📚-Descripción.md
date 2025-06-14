Un `Árbol Binario de Búsqueda (BST)` es una estructura de datos jerárquica que facilita la organización de información de manera eficiente. El cual se caracteriza por la siguiente propiedad fundamental para cada **nodo**:

* El subárbol izquierdo tienen valores menores que el nodo.
* El subárbol derecho tienen valores mayores que el nodo.

Esta estructura asegura que las operaciones de búsqueda, inserción y eliminación sean rápidas y eficaces.

### 🏗️ Componentes
Un BST está compuesto por nodos, y cada nodo tiene varios elementos fundamentales:

* `Value`: El valor que almacena el nodo.
* `Root Node`: El nodo principal del árbol, desde donde se derivan todos los demás nodos. Es el punto de inicio del árbol.
* `Leaf Node`: Los nodos que están al final de las ramas del árbol y no tienen hijos, es decir, no se conectan a ningún otro nodo más.
* `Left Node`: Los nodos en el subárbol izquierdo, que contienen valores siempre menores que el valor del `Root Node`.
* `Right Node`: Los nodos en el subárbol derecho, que contienen valores siempre mayores que el valor del `Root Node`.

<img src="https://github.com/Bryannsss140101/BinarySearchTree/blob/main/img/bst-img.png" alt="BST" width="400" height="300" style="border: 2px solid black;" />