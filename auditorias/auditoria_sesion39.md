
# Bitácora de Requerimientos y Auditoría IA — Sesión 39

**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Auditoría de Rendimiento y Memoria  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Edwin Armando Tuz Yeh  
**Matrícula:** 24531358  
**Track:** (C)
---

## 1. Fase 1: El Artesano (Dificultad Manual)

*Reto:* Inspección de tiempos y fugas de memoria

*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*

> Al implementar las funciones identifiqué que debía calcular correctamente los bloques de arena mediante una división con redondeo hacia arriba. También tuve que considerar que una liberación no puede ocurrir si antes no existe una reserva. En la lectura de la bitácora fue necesario separar los tokens y validar que únicamente fueran m o f. La principal dificultad fue controlar estos casos sin generar errores de compilación ni utilizar memoria dinámica innecesaria.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C11 / GCC sin bibliotecas no estándar, respetando la interfaz de api_sesion39.h. |
| **Rol (R)** | Ingeniero de software especializado en sistemas y compiladores. |
| **Especificación (E)** | Implementar bloques_arena() para calcular los bloques necesarios mediante redondeo hacia arriba y fugas_en_log() para contar reservas pendientes, rechazando liberaciones excesivas y tokens inválidos. Evitar memoria dinámica y respetar las firmas originales. |
| **Output (O)** | Código modular en C, sin main(), compatible con -Wall -Wextra -Werror y análisis de complejidad temporal y espacial. |

### 2.2 Prompt Estructurado

```text
Contexto:
Estoy desarrollando la Sesión 39 de Lenguajes y Autómatas II.
Trabajo en C11 con GCC y debo respetar las funciones declaradas
en api_sesion39.h.

Rol:
Actúa como ingeniero de software especializado en sistemas
y compiladores.

Especificación:
Implementa las funciones:
int bloques_arena(int objetos, int tamano, int bloque);
int fugas_en_log(const char *log);

La función bloques_arena debe calcular cuántos bloques completos
se necesitan para almacenar los objetos, considerando que cada
bloque se llena antes de solicitar otro y que el resultado debe
redondearse hacia arriba.

La función fugas_en_log debe analizar una cadena con tokens
separados por espacios. El token m representa una reserva y f
representa una liberación. Debe devolver las reservas que siguen
activas. Si existen más liberaciones que reservas o aparece un
token inválido, debe devolver -1.

No cambies las firmas, no agregues main(), no utilices memoria
dinámica y evita advertencias de compilación.

Output:
Entrega únicamente el código C completo y un análisis breve
de complejidad temporal y espacial.
```

---

## 3. Código Devuelto por el Modelo

```c
#include "api_sesion39.h"
#include <stdio.h>
#include <string.h>

int bloques_arena(int objetos, int tamano, int bloque) {
    if (objetos <= 0) return 0;
    if (tamano <= 0 || bloque <= 0) return -1;

    int capacidad = bloque / tamano;

    if (capacidad <= 0) return -1;

    return objetos / capacidad + (objetos % capacidad != 0);
}

int fugas_en_log(const char *log) {
    if (log == NULL) return -1;

    int reservas = 0;
    int liberaciones = 0;
    char token[64];
    int posicion = 0;

    while (sscanf(log, " %63s%n", token, &posicion) == 1) {
        if (strcmp(token, "m") == 0) {
            reservas++;
        } else if (strcmp(token, "f") == 0) {
            liberaciones++;

            if (liberaciones > reservas) {
                return -1;
            }
        } else {
            return -1;
        }

        log += posicion;
    }

    return reservas - liberaciones;
}
```

**Análisis de complejidad:**

- `bloques_arena()`: tiempo O(1) y espacio O(1).
- `fugas_en_log()`: tiempo O(n), donde n es la longitud de la bitácora, y espacio O(1).

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

*Pruebas ejecutadas:* Seis casos de prueba para verificar el cálculo de bloques de arena y la detección de reservas pendientes e inconsistencias en la bitácora.

### Salida del harness

```text
=== AUDITORIA SESION 39 - Inspeccion de tiempos y fugas de memoria ===
Caso                               esperado:              obtenido:              resultado
[ 1] bloques_arena(1000, 32, 4096)      esperado: 8            obtenido: 8            OK
[ 2] bloques_arena(10, 32, 1024)        esperado: 1            obtenido: 1            OK
[ 3] bloques_arena(0, 32, 4096)         esperado: 0            obtenido: 0            OK
[ 4] fugas_en_log("m f")                esperado: 0            obtenido: 0            OK
[ 5] fugas_en_log("m m f")              esperado: 1            obtenido: 1            OK
[ 6] fugas_en_log("f")                  esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion39.md
```

- [x] Caso base y límites superados sin *Crash*.
- [x] No existen accesos fuera de límites ni *Memory Leaks* en las funciones implementadas.
- [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico

*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*

> Un caso borde importante es una bitácora con más liberaciones que reservas, por ejemplo "f". También se debe considerar la presencia de tokens inválidos y una cadena nula. Para solucionarlo, se agregó una validación que comprueba que cada liberación tenga una reserva previa y que los únicos tokens permitidos sean m y f. De esta manera se devuelve -1 cuando la bitácora es inconsistente. También se evita utilizar memoria dinámica para no generar reservas adicionales.

---

**Firma digital:** [EDWINTUZYEH]
