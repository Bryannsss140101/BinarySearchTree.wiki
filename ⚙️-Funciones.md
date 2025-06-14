Las siguientes funciones permiten trabajar de manera eficiente con un `Árbol Binario de Búsqueda (BST)`. Cada función está diseñada para facilitar la manipulación y consulta de los datos almacenados en el árbol.

* `insert` - Inserta un nodo en el árbol
  
   ```cpp
   Node<T> *insert(const T &data, Node<T> *node) {
     if (node == nullptr)
         return new Node<T>(data);
     if (data < node->data)
         node->left = insert(data, node->left);
     else
         node->right = insert(data, node->right);
     return node;
  }

* `search` - Buscar un nodo en el árbol

  ```cpp
  Node<T> *search(const T &data, Node<T> *node) {
    if (node == nullptr)
        return nullptr;
    if (data == node->data)
        return node;
    auto aux_node = data < node->data ? node->left : node->right;
    return search(data, aux_node);
  }

* `size` - Obtener el tamaño del árbol

  ```cpp
  int size(Node<T> *node) {
    if (node == nullptr)
        return 0;
    return 1 + size(node->left) + size(node->right);
  }

* `height` - Calcular la altura del árbol

  ```cpp
  int height(Node<T> *node) {
    if (node == nullptr)
        return 0;
    return 1 + std::max(height(node->left), height(node->right));
  }

* `inorder` - Recorrido en orden

  ```cpp
  void inorder(Node<T> *node) {
    if (node == nullptr)
        return;
    inorder(node->left);
    std::cout << node->data << " ";
    inorder(node->right);
  }

* `preorder` - Recorrido en preorden

  ```cpp
  void preorder(Node<T> *node) {
    if (node == nullptr)
        return;
    std::cout << node->data << " ";
    inorder(node->left);
    inorder(node->right);
  }

* `postorder` - Recorrido en postorden

  ```cpp
  void postorder(Node<T> *node) {
    if (node == nullptr)
        return;
    inorder(node->left);
    inorder(node->right);
    std::cout << node->data << " ";
  }

### 📊 **Complejidad Algorítmica**

La complejidad de las operaciones en un `Árbol Binario de Búsqueda (BST)` depende de si el árbol esta balanceado o no.

|⚙️**Función**    | ✔️ **Mejor caso** |❌ **Peor caso** |🔢 **Complejidad**  |
|-----------------|---------------|---------------|----------------|
| `insert`        | O(log n)      | O(n)          | O(log n) / O(n)|
| `search`        | O(log n)      | O(n)          | O(log n) / O(n)|
| `size`          | O(1)          | O(n)          | O(n)           |
| `height`        | O(1)          | O(n)          | O(n)           |
| `inorder`       | O(n)          | O(n)          | O(n)           |
| `preorder`      | O(n)          | O(n)          | O(n)           |
| `postorder`     | O(n)          | O(n)          | O(n)           |