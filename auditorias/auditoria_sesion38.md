
# Bitácora de Requerimientos y Auditoría IA — Sesión 38

**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Enlace y Creación de Binarios ELF  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Edwin Armando Tuz Yeh  
**Matrícula:** 24531358  
**Track:** (c)
---

## 1. Fase 1: El Artesano (Dificultad Manual)

*Reto:* Llamada a ensamblador as y enlazador gcc.

*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*

> La principal dificultad fue identificar cómo contar únicamente los símbolos que terminan en `:U`, sin contar los que terminan en `:T`. También fue necesario manejar correctamente las cadenas vacías y utilizar el operador `& 0xFF` para obtener el código de salida limitado a 8 bits. Se debe evitar modificar la cadena original al recorrer sus tokens.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar. |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores. |
| **Especificación (E)** | Implementar `codigo_salida()` para recortar el retorno de `main` a 8 bits y `simbolos_sin_resolver()` para contar los símbolos terminados en `:U`. |
| **Output (O)** | Código modular en C, respetando las firmas de `api_sesion38.h`, sin incluir `main()`, y análisis de complejidad. |

### 2.2 Prompt Estructurado

```text
Contexto:
Estoy trabajando en la sesión 38 de Lenguajes y Autómatas II.
Necesito implementar dos funciones en C utilizando GCC y
respetando el contrato de api_sesion38.h.

Rol:
Actúa como ingeniero de software especializado en sistemas,
compiladores y programación en C.

Especificación:
1. Implementar int codigo_salida(int retorno_main).
   Debe devolver retorno_main & 0xFF para representar
   el código de salida de 8 bits.

2. Implementar int simbolos_sin_resolver(const char *tabla).
   Debe contar únicamente los tokens separados por espacios
   que terminan exactamente en :U.
   Los tokens terminados en :T no deben contarse.
   Una cadena vacía debe devolver 0.
   Una cadena NULL también debe manejarse de forma segura.

3. Respetar exactamente las firmas declaradas en
   api_sesion38.h.
4. No incluir la función main().
5. Utilizar únicamente bibliotecas estándar necesarias.
6. El código debe compilar con:
   gcc -std=c11 -Wall -Wextra -Werror.

Output:
Entrega únicamente el código C modular de ambas funciones
y un análisis breve de complejidad temporal y espacial.
```

---

## 3. Código Devuelto por el Modelo

```c
#include "api_sesion38.h"
#include <stdio.h>
#include <string.h>

int codigo_salida(int retorno_main) {
    return retorno_main & 0xFF;
}

int simbolos_sin_resolver(const char *tabla) {
    int contador = 0;
    char copia[1024];
    char *token;

    if (tabla == NULL || tabla[0] == '\0') {
        return 0;
    }

    snprintf(copia, sizeof(copia), "%s", tabla);

    token = strtok(copia, " \t\n");

    while (token != NULL) {
        size_t longitud = strlen(token);

        if (longitud >= 2 &&
            token[longitud - 2] == ':' &&
            token[longitud - 1] == 'U') {
            contador++;
        }

        token = strtok(NULL, " \t\n");
    }

    return contador;
}
```

**Análisis de complejidad:**

- `codigo_salida()`: tiempo O(1) y espacio O(1).
- `simbolos_sin_resolver()`: tiempo O(n) y espacio O(1) adicional, considerando el límite fijo de 1024 caracteres de la copia.

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

*Pruebas ejecutadas:* Comprobación del código de salida (`$?`) y conteo de símbolos sin resolver.

### Salida del harness

```text
=== AUDITORIA SESION 38 - Llamada a ensamblador as y enlazador gcc ===
Caso                               esperado:              obtenido:              resultado
[ 1] codigo_salida(42)              esperado: 42           obtenido: 42           OK
[ 2] codigo_salida(256)             esperado: 0            obtenido: 0            OK
[ 3] codigo_salida(-1)              esperado: 255          obtenido: 255          OK
[ 4] simbolos_sin_resolver("printf:U malloc:U main:T") esperado: 2 obtenido: 2 OK
[ 5] simbolos_sin_resolver("")      esperado: 0            obtenido: 0            OK
[ 6] simbolos_sin_resolver("main:T") esperado: 0           obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion38.md
```

- [x] Caso base y límites superados sin Crash.
- [x] No existen accesos fuera de límites ni Memory Leaks en los casos probados.
- [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico

*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*

> La IA no consideró inicialmente el manejo de una cadena NULL ni el límite de tamaño del arreglo utilizado para copiar la tabla de símbolos. Se agregó una validación para cadenas NULL y vacías. También se utilizó `snprintf()` para evitar escribir fuera de los límites del arreglo. Sin embargo, la implementación conserva un límite de 1023 caracteres útiles, por lo que tablas mayores requieren una estrategia de recorrido sin copia para procesarse completamente.

---

**Firma digital:** [EDWINTUZYEH]
