# Bitácora de Requerimientos y Auditoría IA — Sesión 36

**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Traducción de Comparaciones y Saltos  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Edwin Armando Tuz Yeh  
**Matrícula:** 24531358  
**Track:** (C)

---

## 1. Fase 1: El Artesano (Dificultad Manual)

*Reto:* Instrucciones cmp, jmp y saltos condicionales.

**Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:**

La principal dificultad fue identificar qué instrucción de salto correspondía a cada operador de comparación. También tuve que diferenciar las comparaciones con signo y sin signo, porque utilizan instrucciones diferentes. Además, fue necesario respetar las firmas de las funciones y utilizar correctamente `strcmp` para comparar los operadores.

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
|---|---|
| **Contexto (C)** | C99 / GCC, utilizando bibliotecas estándar de C. |
| **Rol (R)** | Ingeniero de software especializado en sistemas y compiladores. |
| **Especificación (E)** | Implementar el mapeo de operadores relacionales a saltos condicionales, diferenciando comparaciones con signo y sin signo. Implementar la evaluación de comparaciones entre dos valores. |
| **Output (O)** | Código modular en C, respetando las firmas de `api_sesion36.h`, sin incluir `main()` en la implementación. |

### 2.2 Prompt Estructurado

```text
Contexto:
Estoy trabajando en la Sesión 36 de Lenguajes y Autómatas II.
Necesito implementar funciones en C para traducir comparaciones
a instrucciones de salto condicional de ensamblador x86.

Rol:
Actúa como un ingeniero de software especializado en
sistemas y compiladores.

Especificación:
Implementa las funciones:

const char *salto_para(const char *operador, int con_signo);
int evaluar_salto(const char *operador, long a, long b);

Los operadores permitidos son <, <=, >, >=, == y !=.

Para comparaciones con signo utiliza:
<  -> jl
<= -> jle
>  -> jg
>= -> jge

Para comparaciones sin signo utiliza:
<  -> jb
<= -> jbe
>  -> ja
>= -> jae

Para igualdad utiliza je y para diferencia jne.
Si el operador es desconocido, devuelve "nop".
En evaluar_salto devuelve 1 si la comparación es verdadera
y 0 si es falsa. Para operadores desconocidos devuelve 0.

Output:
Entrega únicamente código C modular, compatible con GCC,
sin función main(), incluyendo las bibliotecas necesarias.
Respeta exactamente las firmas proporcionadas.
```

## 3. Código Devuelto por el Modelo

```c
#include "api_sesion36.h"
#include <string.h>

const char *salto_para(const char *operador, int con_signo) {
    if (strcmp(operador, "<") == 0)
        return con_signo ? "jl" : "jb";

    if (strcmp(operador, "<=") == 0)
        return con_signo ? "jle" : "jbe";

    if (strcmp(operador, ">") == 0)
        return con_signo ? "jg" : "ja";

    if (strcmp(operador, ">=") == 0)
        return con_signo ? "jge" : "jae";

    if (strcmp(operador, "==") == 0)
        return "je";

    if (strcmp(operador, "!=") == 0)
        return "jne";

    return "nop";
}

int evaluar_salto(const char *operador, long a, long b) {
    if (strcmp(operador, "<") == 0) return a < b;
    if (strcmp(operador, "<=") == 0) return a <= b;
    if (strcmp(operador, ">") == 0) return a > b;
    if (strcmp(operador, ">=") == 0) return a >= b;
    if (strcmp(operador, "==") == 0) return a == b;
    if (strcmp(operador, "!=") == 0) return a != b;

    return 0;
}
```

## 4. Fase 3: El Auditor (Resultados del Test Harness)

**Pruebas ejecutadas:** Traducción de comparaciones y saltos condicionales.

### Salida del harness

```text
=== AUDITORIA SESION 36 - Instrucciones cmp, jmp y saltos condicionales ===
Caso                               esperado:              obtenido:              resultado
[ 1] salto_para("<", 1)            esperado: jl           obtenido: jl           OK
[ 2] salto_para("<", 0)            esperado: jb           obtenido: jb           OK
[ 3] salto_para("==", 0)           esperado: je           obtenido: je           OK
[ 4] evaluar_salto("<", 3, 5)      esperado: 1            obtenido: 1            OK
[ 5] evaluar_salto(">=", 5, 5)     esperado: 1            obtenido: 1            OK
[ 6] evaluar_salto("!=", 7, 7)     esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
```

**Lista de verificación:**

- [x] Caso base y límites superados sin Crash.
- [x] No existen accesos fuera de límites ni Memory Leaks.
- [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico

**¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?**

La IA no contempló explícitamente el caso de recibir un operador desconocido. Para solucionarlo, se agregó una condición final que devuelve `"nop"` en `salto_para()` y `0` en `evaluar_salto()`. También se verificó que las comparaciones de igualdad funcionaran correctamente cuando ambos valores son iguales.

---

**Firma digital:** [EDWINTUZYEH]
