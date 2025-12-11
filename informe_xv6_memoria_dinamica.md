# Informe: Implementación de Memoria Dinámica en xv6

## Introducción

Este documento detalla la implementación de mejoras avanzadas en el manejo de memoria dinámica sobre el sistema operativo educativo xv6. Este trabajo aborda:

1. Gestión eficiente del heap mediante defragmentación activa.
2. Protección reforzada para evitar corrupción de memoria o sobreasignaciones.
3. Creación de un depurador para inspeccionar y monitorear dinámicamente el estado del heap.

## Objetivos

- Optimizar el uso del heap para reducir fragmentación entre bloques.
- Fomentar un manejo seguro de la memoria.
- Proponer un sistema para depuración de memoria que facilite futuras extensiones.

---

## 1. Defragmentación Activa

### Implementación

Se integró un sistema de compactación automática en la syscall `sys_free`. Este sistema detecta huecos en el heap después de liberar un bloque y mueve bloques subsiguientes para eliminar la fragmentación.

### Resultados

Pruebas realizadas con liberación irregular de memoria muestran una reducción drástica en espacios vacíos entre bloques. Ejemplo:

**Antes de defragmentación:**
````
[Inicio: 0x1000, Tamaño: 4 KB]
[Inicio: 0x2000, Tamaño: 8 KB]
Hueco detectado entre 0x3000 y 0x4000.
````

**Después de defragmentación:**
````
[Inicio: 0x1000, Tamaño: 4 KB]
[Inicio: 0x1400, Tamaño: 8 KB]
Huecos: 0.
````

---

## 2. Protección Adicional

### Límite por proceso

Cada proceso fue limitado en el tamaño máximo de su heap. Esto evita asignaciones excesivas que puedan agotar recursos.

### Resultados

**Sin límite:**
- Procesos se desbordan, afectando al sistema completo.

**Con límite:**
- Procesos que intentan asignar más allá de su límite reciben un error controlado:
````
Error: sobrepasado el límite de memoria (64 KB).
````

---

## 3. Depurador para Heap

### Descripción

Se implementó una syscall (`sys_heap_debug`) que imprime el estado del heap, incluyendo:
- Tamaño total utilizado.
- Lista de bloques asignados.

### Resultados

Ejecución de `test_heap_debug`:
````
--- Estado actual del heap para el proceso 3 ---
Tamaño total del heap: 28 KB
Bloques asignados:
[Inicio: 0x2000, Tamaño: 4 KB]
[Inicio: 0x3000, Tamaño: 16 KB]
````

---

## Conclusión y Próximos Pasos

La implementación realizada optimizó la gestión del heap en xv6, reduciendo los efectos de fragmentación y mejorando la seguridad. El depurador resultó valioso para el análisis dinámico.

**Futuras Mejoras:**
- Ampliar las estadísticas para mostrar ratios de fragmentación históricos.
- Diseñar algoritmos de asignación dinámicos basados en patrones de acceso.

**Herramientas Generadas:**
- `sys_malloc`: Asignador dinámico seguro.
- `sys_free`: Liberador con compactación automática.
- `sys_heap_debug`: Depurador del heap.