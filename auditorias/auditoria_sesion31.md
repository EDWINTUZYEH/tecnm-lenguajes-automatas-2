# Bitácora de Requerimientos y Auditoría IA — Sesión 31

**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Introducción a Ensamblador x86-64  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Edwin Armando Tuz Yeh  
**Matrícula:** 24531358  
**Track:** (C)
---

## 1. Fase 1: El Artesano (Dificultad Manual)

*Reto:* Mapeo de TAC a instrucciones mov/add/sub.

*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*

> La principal dificultad fue interpretar correctamente la sintaxis del cuádruplo TAC y separar el operador de los dos operandos. También tuve que validar los números negativos y los espacios para evitar errores al realizar las operaciones. Otra restricción fue respetar las firmas de las funciones y no agregar un main(), porque el harness ya incluye uno.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C11 / GCC sin bibliotecas no estándar. |
| **Rol (R)** | Ingeniero de software especializado en sistemas y compiladores. |
| **Especificación (E)** | Mapear los operadores TAC a mnemónicos GNU AT&T y ejecutar cuádruplos aritméticos con operandos decimales con signo. |
| **Output (O)** | Código modular en C, respetando las firmas originales, sin main() y compatible con el harness. |

### 2.2 Prompt Estructurado

```text
Actúa como un ingeniero de software especializado en C y compiladores.

Necesito implementar dos funciones para la sesión 31 de Lenguajes y Autómatas II.

Las funciones deben respetar exactamente estas firmas:

const char *mnemonico(char op);
long ejecutar_tac(const char *tac);

Especificaciones:

1. mnemonico() debe devolver:
   '+' -> "addq"
   '-' -> "subq"
   '*' -> "imulq"
   cualquier otro operador -> "nop"

2. ejecutar_tac() debe interpretar cuádruplos
   con la forma tN = A op B.

3. Los operandos son números decimales con signo.

4. Debe realizar correctamente las operaciones
   de suma, resta y multiplicación.

5. Si el cuádruplo está mal formado,
   debe devolver cero.

6. No modificar las firmas originales.
7. No incluir main().
8. No agregar bibliotecas innecesarias.
9. Utilizar C11 y evitar advertencias con:
   gcc -std=c11 -Wall -Wextra -Werror

Entrega únicamente el código C completo
y un análisis breve de su complejidad.
```

---

## 3. Código Devuelto por el Modelo

```c
#include "api_sesion31.h"
#include <stdlib.h>
#include <ctype.h>
#include <errno.h>

const char *mnemonico(char op) {
    switch (op) {
        case '+': return "addq";
        case '-': return "subq";
        case '*': return "imulq";
        default: return "nop";
    }
}

long ejecutar_tac(const char *tac) {
    char *p, *fin;
    long a, b;
    char op;

    if (tac == NULL) return 0;

    p = (char *)tac;

    while (isspace((unsigned char)*p)) p++;

    if (*p++ != 't' || !isdigit((unsigned char)*p))
        return 0;

    while (isdigit((unsigned char)*p)) p++;

    while (isspace((unsigned char)*p)) p++;
    if (*p++ != '=') return 0;

    while (isspace((unsigned char)*p)) p++;

    errno = 0;
    a = strtol(p, &fin, 10);
    if (p == fin || errno == ERANGE) return 0;
    p = fin;

    while (isspace((unsigned char)*p)) p++;
    op = *p++;

    if (op != '+' && op != '-' && op != '*')
        return 0;

    while (isspace((unsigned char)*p)) p++;

    errno = 0;
    b = strtol(p, &fin, 10);
    if (p == fin || errno == ERANGE) return 0;
    p = fin;

    while (isspace((unsigned char)*p)) p++;
    if (*p != '\0') return 0;

    switch (op) {
        case '+': return a + b;
        case '-': return a - b;
        case '*': return a * b;
        default: return 0;
    }
}
```

**Análisis de complejidad:**

- Tiempo: O(n), porque se recorre la cadena TAC para interpretar sus componentes.
- Espacio: O(1), porque solamente se utilizan variables locales y no se reserva memoria dinámica.

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

*Pruebas ejecutadas:* Ejecución de operaciones aritméticas en CPU.

### Salida del harness

```text
=== AUDITORIA SESION 31 - Mapeo de TAC a instrucciones mov/add/sub ===
Caso                               esperado:              obtenido:              resultado
[ 1] mnemonico('+')                     esperado: addq         obtenido: addq         OK
[ 2] mnemonico('*')                     esperado: imulq        obtenido: imulq        OK
[ 3] mnemonico('?')                     esperado: nop          obtenido: nop          OK
[ 4] ejecutar_tac("t0 = 4 + 5")         esperado: 9            obtenido: 9            OK
[ 5] ejecutar_tac("t1 = 10 - 25")       esperado: -15          obtenido: -15          OK
[ 6] ejecutar_tac("t2 = 7 * 6")         esperado: 42           obtenido: 42           OK

RESULTADO: 6/6 pruebas superadas
```

* [x] Caso base y límites superados sin Crash.
* [x] No existen accesos fuera de límites ni Memory Leaks.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico

*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*

> Un caso que debía considerarse era recibir caracteres adicionales después del segundo operando, por ejemplo: `t0 = 4 + 5 basura`. Una lectura que no valide el final de la cadena podría aceptar una expresión incorrecta. Para solucionarlo agregué una comprobación que permite únicamente espacios en blanco después del segundo número y rechaza cualquier otro carácter. También se valida que los operandos sean números válidos y que no exista desbordamiento durante su conversión.

---

**Firma digital:** [EDWINTUZYEH]
