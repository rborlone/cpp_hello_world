# Hello World en C++

Un programa básico de C++ para retomar reforzamiento de programación.

## 📁 Estructura del Proyecto

```
cpp_hello_world/
├── main.cpp          # Código fuente del programa
├── CMakeLists.txt    # Configuración de CMake
└── README.md         # Este archivo
```

## 📝 Explicación del Código

### main.cpp

```cpp
#include <iostream>

int main() {
    std::cout << "Hello, World!" << std::endl;
    return 0;
}
```

**Línea por línea:**

1. `#include <iostream>` 
   - Incluye la biblioteca estándar de entrada/salida
   - Necesaria para usar `std::cout`

2. `int main()`
   - Función principal del programa
   - Todo programa en C++ debe tener una función `main()`
   - `int` indica que retorna un número entero

3. `std::cout << "Hello, World!" << std::endl;`
   - `std::cout` es el objeto de salida estándar (consola)
   - `<<` es el operador de inserción (envía datos a cout)
   - `std::endl` inserta un salto de línea y limpia el buffer

4. `return 0;`
   - Retorna 0 al sistema operativo
   - Por convención, 0 significa que el programa terminó exitosamente

### CMakeLists.txt

```cmake
cmake_minimum_required(VERSION 3.10)
project(HelloWorld)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED True)
add_executable(hello main.cpp)
```

**Configuración:**
- Requiere CMake versión 3.10 o superior
- Nombre del proyecto: HelloWorld
- Usa el estándar C++17
- Crea un ejecutable llamado `hello` a partir de `main.cpp`

## 🚀 Cómo Compilar y Ejecutar

### Con CMake (recomendado)

```bash
# Configurar y compilar
cmake -B build
cmake --build build

# Ejecutar
./build/hello
```

### Con g++ (alternativa simple)

```bash
g++ main.cpp -o hello
./hello
```

## 📤 Salida Esperada

```
Hello, World!
```

## 🎯 Conceptos Clave de C++

- **Directivas de preprocesador**: `#include`
- **Función main**: Punto de entrada del programa
- **Namespace std**: Biblioteca estándar de C++
- **cout**: Salida a consola
- **Valores de retorno**: Códigos de salida del programa

---

**Feliz reforzamiento de programación! 🚀**
