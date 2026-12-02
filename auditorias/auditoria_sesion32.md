# Bitácora de Requerimientos y Auditoría IA — Sesión 32

**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Asignación Ingenua de Registros  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Edwin Armando Tuz Yeh  
**Matrícula:** 24531358  
**Track:** (C)

---

## 1. Fase 1: El Artesano (Dificultad Manual)

*Reto:* Asignador directo de temporales a registros  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*

> El principal problema fue validar correctamente el nombre de cada temporal y calcular su desplazamiento de pila.
>  También fue necesario respetar el orden de los registros y evitar índices fuera de los límites permitidos.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Uso de registros de propósito general |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado

```text
Contexto: Estoy desarrollando un asignador ingenuo de registros para la materia Lenguajes y Autómatas II, utilizando C y GCC.

Rol: Actúa como un ingeniero de software especializado en sistemas y compiladores.

Especificación: Implementa las funciones slot_temporal(const char *temporal) y registro_de_trabajo(int indice).
Cada temporal tN debe ocupar 8 bytes y devolver el desplazamiento -8*(N+1).
Los registros deben asignarse en este orden: %rax, %rbx, %r10 y %r11. Los nombres inválidos deben devolver 0 y los índices fuera del rango deben devolver "ninguno". Respeta exactamente las firmas del archivo api_sesion32.h y utiliza código seguro, sin accesos fuera de límites.

Output: Proporciona únicamente código C modular, compatible con el contrato, sin función main(), y explica brevemente su complejidad.
```

---

## 3. Código Devuelto por el Modelo

```c
#include "api_sesion32.h"
#include <ctype.h>
#include <limits.h>

int slot_temporal(const char *temporal) {
    int n = 0;

    if (temporal == 0 || temporal[0] != 't' || temporal[1] == '\0')
        return 0;

    for (int i = 1; temporal[i] != '\0'; i++) {
        if (!isdigit((unsigned char)temporal[i]))
            return 0;

        int d = temporal[i] - '0';

        if (n > (INT_MAX / 8 - d) / 10)
            return 0;

        n = n * 10 + d;
    }

    if (n >= INT_MAX / 8)
        return 0;

    return -8 * (n + 1);
}

const char *registro_de_trabajo(int indice) {
    static const char *registros[] = {
        "%rax", "%rbx", "%r10", "%r11"
    };

    if (indice < 0 || indice >= 4)
        return "ninguno";

    return registros[indice];
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

*Pruebas ejecutadas:* Mapeo eficiente de registros RAX, RBX.

### Salida del harness

```text
=== AUDITORIA SESION 32 - Asignador directo de temporales a registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] slot_temporal("t0")                esperado: -8           obtenido: -8           OK
[ 2] slot_temporal("t7")                esperado: -64          obtenido: -64          OK
[ 3] slot_temporal("x")                 esperado: 0            obtenido: 0            OK
[ 4] registro_de_trabajo(0)             esperado: %rax         obtenido: %rax         OK
[ 5] registro_de_trabajo(3)             esperado: %r11         obtenido: %r11         OK
[ 6] registro_de_trabajo(4)             esperado: ninguno      obtenido: ninguno      OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion32.md
```

- [x] Caso base y límites superados sin *Crash*.
- [x] No existen accesos fuera de límites ni *Memory Leaks*.
- [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico

*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*

> Se identificó que era necesario validar nombres mal formados, como "t", "t2a" y "x", además de comprobar índices negativos o mayores o iguales a cuatro. Se solucionó agregando validaciones para rechazar entradas incorrectas y evitar accesos fuera de los límites del arreglo de registros.

---

**Firma digital:** [EDWINTUZYEH]
