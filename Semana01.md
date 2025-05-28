# 📘 Semana 1 - Fundamentos de Algoritmos y Estructuras de Datos

> Basado en *Brassard & Bratley, 2006*

---

## 🔢 ¿Qué es un Algoritmo?

Un **algoritmo** es una secuencia finita de pasos bien definidos que resuelven un problema específico. Debe ser claro, preciso y determinístico.

### ✅ Características:
- Finito (termina en algún momento).
- Preciso (cada paso es claro).
- Efectivo (resuelve el problema).

---

## 💾 Estructuras de Datos Básicas

Los algoritmos manipulan datos a través de **estructuras de datos**, que permiten organizar la información eficientemente.

### 🔹 Principales estructuras:

- **Arrays**: Colección de elementos en posiciones contiguas.
- **Listas**: Elementos conectados mediante referencias (listas enlazadas).
- **Pilas (Stacks)**: Acceso LIFO (último en entrar, primero en salir).
- **Colas (Queues)**: Acceso FIFO (primero en entrar, primero en salir).

### ☕ Ejemplo en Java: Uso de Array y Stack

```java
import java.util.Stack;

public class EstructuraDemo {
    public static void main(String[] args) {
        // Array simple
        int[] numeros = {10, 20, 30};
        System.out.println("Array:");
        for (int num : numeros) {
            System.out.println(num);
        }

        // Pila (Stack)
        Stack<String> pila = new Stack<>();
        pila.push("A");
        pila.push("B");
        pila.push("C");
        System.out.println("\nPila:");
        while (!pila.isEmpty()) {
            System.out.println(pila.pop());
        }
    }
}
