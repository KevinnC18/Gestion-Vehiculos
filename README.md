## Sistema de Vehículos (POO en Java)

Proyecto sencillo en Java para practicar los **principios básicos de Programación Orientada a Objetos (POO)** mediante la modelación de un concesionario de vehículos (carros y motos).

El sistema permite:
- **Crear vehículos** (carros y motos) con atributos como marca, submarca, modelo, kilometraje, tiempo de aceleración 0‑100 y distancia de frenado.
- **Almacenar vehículos en una lista** usando colecciones de Java (`List` y `ArrayList`).
- **Mostrar información detallada** de cada vehículo y sus características de aceleración y frenado en consola.

---

## Estructura del proyecto

- **`src/vehiculos/Vehiculo.java`**  
  Clase **abstracta** que representa un vehículo genérico.  
  - Atributos: `marca`, `submarca`, `km`, `vel` (0‑100), `fren` (distancia de frenado), `modelo`.  
  - Métodos:
    - Getters y setters para todos los atributos.
    - `mostrarDatos()` para imprimir la información básica del vehículo.
    - Métodos abstractos `acelerar()` y `frenar()` que las subclases deben implementar.

- **`src/vehiculos/Carro.java`**  
  Clase concreta que **extiende** `Vehiculo`.  
  - Implementa `acelerar()` y `frenar()` mostrando mensajes específicos para carros.

- **`src/vehiculos/Moto.java`**  
  Clase concreta que **extiende** `Vehiculo`.  
  - Implementa `acelerar()` y `frenar()` mostrando mensajes específicos para motos.

- **`src/vehiculos/Lista.java`**  
  Clase que administra una **lista de vehículos**.  
  - Usa `List<Vehiculo>` y `ArrayList` para almacenar objetos.  
  - `agregarVehiculo(Vehiculo vehiculo)`: agrega un vehículo a la lista.  
  - `mostrarVehiculo()`: recorre la lista y llama a `mostrarDatos()`, `acelerar()` y `frenar()` de cada vehículo.

- **`src/vehiculos/Main.java`**  
  Clase con el método `main`.  
  - Crea una instancia de `Lista`.  
  - Agrega varios objetos `Carro` y `Moto` con distintos datos.  
  - Llama a `mostrarVehiculo()` para imprimir toda la información en consola.

---

## Conceptos de POO utilizados

- **Abstracción**:  
  - `Vehiculo` es una clase abstracta que define qué es un vehículo de forma general (atributos y métodos comunes).

- **Herencia**:  
  - `Carro` y `Moto` **heredan** de `Vehiculo` (`extends Vehiculo`) y reutilizan sus atributos y métodos.

- **Polimorfismo**:  
  - La lista en `Lista` es de tipo `List<Vehiculo>`, pero guarda tanto `Carro` como `Moto`.  
  - Al llamar `acelerar()` y `frenar()` sobre cada elemento, se ejecuta la versión correspondiente al tipo real del objeto (carro o moto).

- **Encapsulamiento**:  
  - Los atributos de `Vehiculo` son privados y se accede a ellos mediante getters y setters (`getMarca()`, `setMarca()`, etc.).

- **Colecciones genéricas**:  
  - Uso de `List<Vehiculo>` y `ArrayList<>` para manejar un conjunto de objetos.

---

## Requisitos

- **Java JDK 8 o superior** instalado.  
- Opcional: **NetBeans** o cualquier IDE compatible con proyectos Java estándar (Eclipse, IntelliJ IDEA, VS Code con extensiones de Java).

---

## Cómo ejecutar el proyecto

### Opción 1: Desde NetBeans (recomendado si ya tienes el proyecto como proyecto de NetBeans)

1. Abrir NetBeans.
2. Ir a **File > Open Project...**.
3. Seleccionar la carpeta `SistemaDeVehiculos`.
4. Asegurarse de que `Main` esté configurada como clase principal del proyecto (si NetBeans lo pide).
5. Ejecutar con el botón **Run** o con `F6`.

### Opción 2: Desde la línea de comandos (javac / java)

1. Abrir una terminal en la carpeta raíz del proyecto `SistemaDeVehiculos`.
2. Compilar las clases:

   ```bash
   javac -d build src/vehiculos/*.java
   ```

3. Ejecutar el programa indicando el `CLASSPATH` y la clase principal:

   ```bash
   java -cp build vehiculos.Main
   ```

Si todo está correcto, verás en la consola la lista de vehículos con sus datos, tiempos de aceleración y distancias de frenado.

---

## Posibles mejoras

- Permitir que el usuario ingrese vehículos por teclado en lugar de codificarlos en `Main`.
- Agregar validaciones para los datos (por ejemplo, que el modelo y los kilómetros sean valores válidos).
- Extender el sistema con más tipos de vehículos (camiones, autobuses, etc.).
- Guardar y leer la lista de vehículos desde un archivo (persistencia básica).

