# Asignación Dinámica de Memoria en C: Fundamentos, Práctica y Aplicación en xv6

#### **Introducción**

La gestión eficiente de la memoria es un aspecto central en el desarrollo y funcionamiento de los sistemas operativos modernos. En el contexto del curso de Sistemas Operativos, la asignación dinámica de memoria se estudia tanto desde un enfoque teórico como práctico, permitiendo entender cómo los programas pueden reservar y liberar memoria en tiempo de ejecución, optimizar recursos y evitar problemas graves como fugas de memoria y corrupción de datos.

El presente informe aborda los **conceptos clave de la asignación dinámica de memoria en C**, las diferencias entre los métodos de asignación, ejemplos prácticos, las problemáticas comunes relacionadas con su uso y mejora, así como su vínculo y potencial implementación en el núcleo de xv6. Se incluye además un análisis crítico y propuestas de mejora en código, orientadas tanto a la seguridad como a la eficiencia en el manejo de la memoria.

---

## **1. Fundamentos Teóricos de la Memoria Dinámica**

### 1.1 La Memoria en Sistemas Operativos

Un sistema operativo (SO) coordina tanto el hardware como el software, y entre sus atribuciones principales está la administración de la memoria. La memoria se divide típicamente en:

- **Pila (Stack):** Usada para variables locales y llamadas a funciones. Su tamaño es limitado y la liberación es automática con el retorno de la función.
- **Montón (Heap):** Usada para asignaciones dinámicas, gestionable directamente por el programa. Permite reservar, utilizar y liberar espacios de memoria flexibles en tiempo de ejecución.

### 1.2 ¿Qué es la Asignación Dinámica?

La **asignación dinámica de memoria** implica que un programa puede solicitar al sistema bloques de memoria durante su ejecución, decidir cuánto, cuándo y liberarla al terminar su uso. Esto resulta crucial para estructuras de datos que varían en tamaño como listas, árboles, etc.

---

## **2. Funciones Básicas para Asignación Dinámica en C**

El lenguaje C, por medio de la biblioteca `<stdlib.h>`, ofrece cuatro funciones principales:

### 2.1 **malloc()**

Reserva un bloque de memoria sin inicializar de un tamaño en bytes especificado.

```c
int *arr = (int *)malloc(sizeof(int) * n);
```

### 2.2 **calloc()**

Reserva un bloque de memoria para n elementos de tamaño determinado, inicializándolos todos a cero.

```c
int *arr = (int *)calloc(n, sizeof(int));
```

### 2.3 **realloc()**

Permite cambiar el tamaño de un bloque ya reservado sin perder su información (aunque puede ser movido físicamente).

```c
arr = (int *)realloc(arr, nuevas_posiciones * sizeof(int));
```

### 2.4 **free()**

Libera un bloque previamente asignado, devolviéndolo al sistema operativo.

```c
free(arr);
arr = NULL; // Evitar puntero colgante
```

---

## **3. Ejemplos Mejorados y Buenas Prácticas**

### 3.1 Ejemplo Básico Mejorado

**Asignación, uso, error y liberación controlada de memoria:**

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    int n = 5;
    int *arr = (int *)malloc(n * sizeof(int));
    if (arr == NULL) {
        fprintf(stderr, "Error: No se pudo asignar memoria\n");
        exit(EXIT_FAILURE);
    }

    for (int i = 0; i < n; i++) arr[i] = (i + 1) * 2;
    for (int i = 0; i < n; i++) printf("%d ", arr[i]);
    printf("\n");

    free(arr);
    arr = NULL;
    return 0;
}
```

**Mejoras realizadas:**
- Se verifica el puntero retornado por `malloc`.
- Mensaje por error estándar.
- Se libera la memoria y se "anula" el puntero.

### 3.2 Ejemplo con realloc seguro

Evitar perder la referencia si realloc falla:

```c
int *tmp = realloc(arr, nuevo_n * sizeof(int));
if (tmp == NULL) {
    // El bloque original sigue reservado
    free(arr);
    fprintf(stderr, "Error en la reasignación\n");
    exit(EXIT_FAILURE);
}
arr = tmp;
```

---

## **4. Problemas Comunes y Cómo Mejorarlos**

### 4.1 Fugas de Memoria

**Caso:** Olvidar liberar memoria después del uso.  
**Solución:** Registrar siempre los bloques asignados y liberarlos antes de terminar el programa.

### 4.2 Punteros Colgantes

**Caso:** Usar un puntero después de liberar su bloque.  
**Solución:** Inicializa siempre el puntero a NULL tras `free()` y verifica antes de accederlo.

### 4.3 Fragmentación y Gestión Eficiente

**Caso:** El heap puede fragmentarse si las asignaciones/desasignaciones son frecuentes y variables.  
**Solución:** Usar estructuras que agrupan (listas, pools de memoria) y minimizar el número de operaciones dinámicas.

### 4.4 Ejemplo de "Memory Leak" y solución

```c
void mem_leak() {
    int *p = (int*) malloc(10 * sizeof(int));
    // Sin free(p) se produce fuga
}
// Mejor:
void mem_correcto() {
    int *p = (int*) malloc(10 * sizeof(int));
    // Uso de la memoria...
    free(p);
}
```

---

## **5. Análisis Comparativo entre malloc y calloc**

| Función    | Inicialización | Parámetros           | Uso Típico   |
|------------|----------------|----------------------|--------------|
| malloc     | No             | Nº bytes             | Estructuras flexibles |
| calloc     | Sí (cero)      | Nº elementos + tamaño| Arrays grandes inicializados |

La elección depende de si se requiere o no la inicialización automática (por ejemplo, en estructuras complejas versus arrays numéricos).

---

## **6. Propuesta de Extensión Funcional en xv6**

### 6.1 **¿Por qué llevar esto a xv6?**

xv6 es un sistema operativo educativo basado en Unix. Permite experimentar con la gestión real de la memoria. Tradicionalmente, el manejo dinámico del heap de usuario no está implementado, pero se puede ampliar.

### 6.2 **Implementación de un `sys_malloc` para procesos de usuario en xv6**

Propuesta: Crear un nuevo "syscall" llamado `sys_malloc` que permita a los programas de usuario pedir memoria adicional al kernel, haciendo crecer el *heap* del proceso.

**Pasos:**
1. Modificar el kernel para agregar la syscall.
2. Implementar el ajuste del límite de memoria del proceso.
3. Exponer la función en la biblioteca de usuario.

**Ejemplo (prototipo):**

Archivo: `sysproc.c` (kernel xv6)

```c
uint64
sys_malloc(void) {
    uint64 n;
    if (argint(0, &n) < 0)
        return -1;
    struct proc *p = myproc();
    // Suponiendo que growproc ajusta la memoria
    if (growproc(n) < 0)
        return -1;
    return p->sz - n; // Retornar la dirección inicial del bloque
}
```
---
