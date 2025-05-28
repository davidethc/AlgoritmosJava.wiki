# 3. Notación Asintótica  
*Basado en: Brassard & Bratley, 2006*

---

## Introducción

La **notación asintótica** es una herramienta clave en el análisis de algoritmos que permite evaluar su eficiencia en términos de tiempo y espacio en función del tamaño de la entrada, especialmente cuando este tamaño tiende a infinito.  
Facilita la comparación entre algoritmos sin depender de detalles específicos de hardware o implementación.

---

## Tipos de Notación Asintótica

### 1. Big O (O)

- Indica el **límite superior** del tiempo o espacio requerido en el peor caso.  
- Ejemplo: O(n), O(n²).

---

### 2. Theta (Θ)

- Describe una **cota ajustada**, tanto superior como inferior.  
- Representa el rendimiento **promedio o típico**.  
- Ejemplo: Θ(n) indica crecimiento lineal del tiempo con respecto al tamaño de entrada.

---

### 3. Omega (Ω)

- Marca un **límite inferior** del rendimiento.  
- Se usa para describir el **mejor caso posible**.  
- Ejemplo: Ω(n) significa que el algoritmo no puede ser más rápido que lineal en el mejor escenario.

---

## Importancia de la Notación Asintótica

Permite a los desarrolladores:

- Comparar la eficiencia de diferentes algoritmos.  
- Predecir el comportamiento a medida que aumenta el tamaño de la entrada.  
- Tomar decisiones informadas en selección y diseño de algoritmos.

---

## Ejemplos Prácticos

Se analizan algoritmos comunes utilizando estas notaciones para ilustrar su aplicación en escenarios reales.

---

## Conclusión

Comprender la notación asintótica es fundamental para evaluar y optimizar algoritmos, facilitando decisiones eficientes en programación y desarrollo de software.
