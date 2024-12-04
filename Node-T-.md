La estructura `Node<T>` es un nodo básico para un árbol binario que almacena un valor de tipo `T` y tiene punteros a sus nodos-hijos izquierdo y derecho. Se utiliza en la implementación de árboles binarios, como árboles de búsqueda o árboles balanceados.

## Atributos

* `data`: Almacena el valor del nodo (de tipo `T`).
* `left`: Puntero al hijo izquierdo.
* `right`: Puntero al hijo derecho.

## Metodos

### Constructor
```cpp
explicit Node(const T &data)
    : data(data), left(nullptr), right(nullptr) {}
```
### Sobrecarga del Operador `<<`
```cpp
friend std::ostream &operator<<(std::ostream &os, const Node *other) {
    const auto aux = other == nullptr ? T(-1) : other->data;
    os << aux;
    return os;
}
```

