# Bitácora de Requerimientos y Auditoría IA — Sesión 30

**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Hito 3: Generador de TAC End-to-End  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Edwin Armando Tuz Yeh  
**Matrícula:** [24531358]  
**Track:** (C)

---

## 1. Fase 1: El Artesano (Dificultad Manual)

**Reto:** Traductor completo de AST a TAC.

*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*

> La principal dificultad fue recorrer correctamente el árbol AST y generar las instrucciones TAC en el orden adecuado. También tuve que controlar el tamaño de los arreglos y evitar que las cadenas superaran los 64 caracteres permitidos. Otro problema fue identificar cuándo una operación podía resolverse mediante constantes sin generar instrucciones innecesarias.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar. |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores. |
| **Especificación (E)** | Traducir un AST a TAC optimizado, aplicar plegado de constantes e identidades algebraicas y controlar los límites de memoria. |
| **Output (O)** | Código modular en C, función `generar_tac_opt()` y análisis de complejidad. |

### 2.2 Prompt Estructurado

```text
CONTEXTO:
Estoy desarrollando un traductor de AST a TAC en C para la
materia Lenguajes y Autómatas II.

ROL:
Actúa como ingeniero de software especializado en compiladores
y optimización de código.

ESPECIFICACIÓN:
Implementa generar_tac_opt() respetando exactamente la firma
de api_sesion30.h.

Requisitos:
1. Recorrer el AST recursivamente.
2. Generar TAC utilizando temporales _t0, _t1, etc.
3. Aplicar plegado de constantes.
4. Aplicar las identidades x+0, x*1 y x*0.
5. No plegar divisiones entre cero.
6. Guardar el resultado final en resultado.
7. Respetar los límites de memoria.
8. No incluir main().
9. Evitar advertencias con -Wall -Wextra -Werror.

OUTPUT:
Entrega código C completo, modular y compilable,
respetando la interfaz original.
Explica la complejidad temporal y espacial.
```

---

## 3. Código Devuelto por el Modelo

```c
#include "api_sesion30.h"
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static int traducir(const Nodo *n, char lineas[][64], int max,
                    int *total, char *res, int cap) {
    char a[16], b[16], temp[16], *fin;
    long x, y, z;
    int ca, cb;

    if (!n || cap <= 0) return 0;

    if (n->tipo == 'N' || n->tipo == 'V') {
        snprintf(res, (size_t)cap, "%s", n->valor);
        return n->tipo == 'N';
    }

    if (n->tipo != 'B' || !n->izq || !n->der) return 0;

    ca = traducir(n->izq, lineas, max, total, a, sizeof(a));
    cb = traducir(n->der, lineas, max, total, b, sizeof(b));

    if (ca && cb) {
        x = strtol(a, &fin, 10);
        if (*fin) goto operacion;

        y = strtol(b, &fin, 10);
        if (*fin) goto operacion;

        switch (n->op) {
            case '+': z = x + y; break;
            case '-': z = x - y; break;
            case '*': z = x * y; break;
            case '/':
                if (y == 0) goto operacion;
                z = x / y;
                break;
            default: goto operacion;
        }

        snprintf(res, (size_t)cap, "%ld", z);
        return 1;
    }

    if (n->op == '+' && strcmp(b, "0") == 0) {
        snprintf(res, (size_t)cap, "%s", a);
        return ca;
    }

    if (n->op == '+' && strcmp(a, "0") == 0) {
        snprintf(res, (size_t)cap, "%s", b);
        return cb;
    }

    if (n->op == '*' && strcmp(b, "1") == 0) {
        snprintf(res, (size_t)cap, "%s", a);
        return ca;
    }

    if (n->op == '*' && strcmp(a, "1") == 0) {
        snprintf(res, (size_t)cap, "%s", b);
        return cb;
    }

    if (n->op == '*' &&
        (strcmp(a, "0") == 0 || strcmp(b, "0") == 0)) {
        snprintf(res, (size_t)cap, "0");
        return 1;
    }

operacion:
    if (*total >= max) return 0;

    snprintf(temp, sizeof(temp), "_t%d", *total);

    snprintf(lineas[*total], 64, "%s = %s %c %s",
             temp, a, n->op, b);

    (*total)++;
    snprintf(res, (size_t)cap, "%s", temp);

    return 0;
}

int generar_tac_opt(const Nodo *raiz, char lineas[][64],
                    int max, char *resultado, int cap) {
    int total = 0;

    if (!raiz || !lineas || !resultado || max <= 0 || cap <= 0)
        return 0;

    resultado[0] = '\0';

    traducir(raiz, lineas, max, &total, resultado, cap);

    return total;
}
```

**Complejidad:**
- Temporal: O(n), porque se recorre el árbol AST.
- Espacial: O(h), por las llamadas recursivas, donde h es la altura del árbol.

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

**Pruebas ejecutadas:** 6 casos de prueba del harness de la Sesión 30.

### Salida esperada del harness

```text
=== AUDITORIA SESION 30 - AST a TAC optimizado de punta a punta ===
Caso                               esperado:              obtenido:              resultado
[ 1] x + 2 * 3 (linea)                  esperado: _t0 = x + 6  obtenido: _t0 = x + 6  OK
[ 2] x + 2 * 3 (resultado)              esperado: _t0          obtenido: _t0          OK
[ 3] x * y + 2 * 3
     esperado: _t1 = _t0 + 6
     obtenido: _t1 = _t0 + 6
     -> OK
[ 4] todo constante: sin lineas         esperado: 0            obtenido: 0            OK
[ 5] todo constante: resultado          esperado: 45           obtenido: 45           OK
[ 6] x + 0 (identidad)                  esperado: x            obtenido: x            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE.
```

- [x] Caso base y límites superados sin Crash.
- [x] No se utiliza memoria dinámica, por lo que no hay Memory Leaks por asignaciones dinámicas.
- [x] La complejidad teórica corresponde al recorrido recursivo del árbol AST.

### Reporte Crítico

*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*

> La primera implementación presentó una advertencia de posible truncamiento al generar las instrucciones TAC. El problema se detectó al compilar con las opciones `-Wall -Wextra -Werror`. Lo solucioné limitando el tamaño de los arreglos temporales para controlar la longitud de las cadenas y evitar que las instrucciones superaran los 64 caracteres. También se contempló la división entre cero para evitar realizar un plegado incorrecto.

---

**Firma digital:** [EDWINTUZYEH]
