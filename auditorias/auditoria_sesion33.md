# Bitácora de Requerimientos y Auditoría IA — Sesión 33

**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Derramamiento a Memoria (Spilling)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Edwin Armando Tuz Yeh  
**Matrícula:** 24531358  
**Track:** (C)

---

## 1. Fase 1: El Artesano (Dificultad Manual)

*Reto:* Manejo de pila ante agotamiento de registros.

**Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:**

> Al programar identifiqué que el principal problema aparece cuando existen más valores vivos que registros disponibles. Fue necesario calcular cuántos valores no caben y seleccionar cuál debe enviarse a memoria. También tuve que considerar los arreglos vacíos y los punteros NULL para evitar errores durante la ejecución.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC, utilizando bibliotecas estándar y sin dependencias externas. |
| **Rol (R)** | Ingeniero de software especializado en sistemas y compiladores. |
| **Especificación (E)** | Implementar `ranuras_derrame()` para calcular los valores que exceden los registros disponibles y `victima_desalojo()` para seleccionar el valor cuyo próximo uso esté más lejano. Resolver empates con el índice menor y controlar entradas NULL o vacías. |
| **Output (O)** | Código C modular, compatible con `api_sesion33.h`, sin función `main()` y con análisis de complejidad. |

### 2.2 Prompt Estructurado

```text
Contexto:
Estoy desarrollando un ejercicio de Lenguajes y Autómatas II
en C99 utilizando GCC.

Rol:
Actúa como ingeniero de software especializado en compiladores.

Especificación:
Implementa las funciones:
int ranuras_derrame(int vivas, int registros);
int victima_desalojo(const int *proximos, int n);

La primera debe devolver la cantidad de valores vivos
que exceden los registros disponibles.

La segunda debe seleccionar el índice cuyo próximo uso
sea más lejano. Si existen empates, debe ganar el índice
menor. Si el arreglo es NULL o n es menor o igual a cero,
debe devolver -1.

Output:
Entrega únicamente código C modular, compatible con
api_sesion33.h, sin main(), sin advertencias con
-Wall -Wextra -Werror y explica su complejidad.
```

---

## 3. Código Devuelto por el Modelo

```c
#include "api_sesion33.h"

int ranuras_derrame(int vivas, int registros) {
    if (vivas <= registros) {
        return 0;
    }

    return vivas - registros;
}

int victima_desalojo(const int *proximos, int n) {
    if (proximos == NULL || n <= 0) {
        return -1;
    }

    int victima = 0;

    for (int i = 1; i < n; i++) {
        if (proximos[i] > proximos[victima]) {
            victima = i;
        }
    }

    return victima;
}
```

**Complejidad:**
- `ranuras_derrame()`: O(1), porque realiza una comparación y una resta.
- `victima_desalojo()`: O(n), porque recorre el arreglo una sola vez.
- Memoria auxiliar: O(1), porque utiliza únicamente variables locales.

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

*Pruebas ejecutadas:* Se verificaron los seis casos del harness, incluyendo el manejo de más valores vivos que registros disponibles.

### Salida del harness

```text
=== AUDITORIA SESION 33 - Manejo de pila ante agotamiento de registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] ranuras_derrame(12, 8)        esperado: 4            obtenido: 4            OK
[ 2] ranuras_derrame(10, 8)        esperado: 2            obtenido: 2            OK
[ 3] ranuras_derrame(3, 8)         esperado: 0            obtenido: 0            OK
[ 4] victima_desalojo({1,9,4}, 3)  esperado: 1            obtenido: 1            OK
[ 5] victima_desalojo({2,2,2}, 3)  esperado: 0            obtenido: 0            OK
[ 6] victima_desalojo(NULL, 0)     esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion33.md
```

- [x] Caso base y límites superados sin *Crash*.
- [x] No existen accesos fuera de límites ni *Memory Leaks*.
- [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico

**¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?**

> Se verificó especialmente el caso de un arreglo NULL o vacío, ya que intentar recorrerlo podría provocar errores. Se solucionó agregando una condición que devuelve -1 cuando el puntero es NULL o el tamaño es menor o igual a cero. También se comprobó que, cuando varios valores tienen el mismo próximo uso, se seleccione el índice menor.

---

**Firma digital:** [EDWINTUZYEH]
