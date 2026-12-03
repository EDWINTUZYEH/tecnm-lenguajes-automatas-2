# Bitácora de Requerimientos y Auditoría IA — Sesión 37

**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Integración de Pipeline del Compilador  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Edwin Armando Tuz Yeh  
**Matrícula:** 24531358  
**Track:** (c)

---

## 1. Fase 1: El Artesano (Dificultad Manual)

*Reto:* Conexión de Frontend, TAC y Backend.

**Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:**

> Identifiqué que debía calcular correctamente el espacio necesario del buffer para evitar que la salida del ensamblador se cortara. También debía respetar la sintaxis x86-64, utilizar correctamente los saltos de línea y comprobar que los punteros no fueran NULL.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar. |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores. |
| **Especificación (E)** | Implementar `emitir_funcion()` respetando la firma del contrato, generando `.text`, `.globl`, etiqueta, prólogo, valor de retorno en `%rax` y epílogo. Validar punteros y capacidad del buffer antes de escribir. |
| **Output (O)** | Código modular en C y análisis de complejidad. |

### 2.2 Prompt Estructurado

```text
Contexto:
Estoy trabajando en la Sesión 37 de Lenguajes y Autómatas II.
Utilizo C con GCC y debo respetar el contrato api_sesion37.h.

Rol:
Actúa como ingeniero de software especializado en sistemas y compiladores.

Especificación:
Implementa la función:
int emitir_funcion(const char *nombre, int retorno, char *salida, int cap);

Debe generar un ensamblador x86-64 que contenga:
.text
.globl <nombre>
<nombre>:
pushq %rbp
movq %rsp, %rbp
movq $<retorno>, %rax
leave
ret

Comprueba los punteros NULL y el tamaño del buffer.
Si falta espacio, no escribas nada y devuelve -1.
Si todo es correcto, devuelve 0.
No modifiques la firma ni incluyas main().
El código debe compilar con -Wall -Wextra -Werror.

Output:
Entrega únicamente el código C completo y funcional.
```

---

## 3. Código Devuelto por el Modelo

```c
#include "api_sesion37.h"
#include <stdio.h>

int emitir_funcion(const char *nombre, int retorno, char *salida, int cap)
{
    int longitud;

    if (nombre == NULL || salida == NULL || cap <= 0)
        return -1;

    longitud = snprintf(NULL, 0,
        ".text\n"
        ".globl %s\n"
        "%s:\n"
        "    pushq %%rbp\n"
        "    movq %%rsp, %%rbp\n"
        "    movq $%d, %%rax\n"
        "    leave\n"
        "    ret\n",
        nombre, nombre, retorno);

    if (longitud < 0 || longitud >= cap)
        return -1;

    (void)snprintf(salida, (size_t)cap,
        ".text\n"
        ".globl %s\n"
        "%s:\n"
        "    pushq %%rbp\n"
        "    movq %%rsp, %%rbp\n"
        "    movq $%d, %%rax\n"
        "    leave\n"
        "    ret\n",
        nombre, nombre, retorno);

    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

*Pruebas ejecutadas:* Compilación de código fuente a ASM.

### Salida del harness

```text
=== AUDITORIA SESION 37 - Conexion de Frontend, TAC y Backend ===
Caso                               esperado:              obtenido:              resultado
[ 1] emitir_funcion("main", 7)          esperado: 0            obtenido: 0            OK
[ 2] salida .globl main                 esperado: 1            obtenido: 1            OK
[ 3] salida pushq %rbp                  esperado: 1            obtenido: 1            OK
[ 4] salida movq $7, %rax               esperado: 1            obtenido: 1            OK
[ 5] emitir_funcion(NULL)               esperado: -1           obtenido: -1           OK
[ 6] buffer de 16 bytes                 esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion37.md
```

- [x] Caso base y límites superados sin *Crash*.
- [x] No existen accesos fuera de límites ni *Memory Leaks*.
- [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico

*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*

> El caso borde más importante es cuando el buffer no tiene espacio suficiente para almacenar toda la salida, incluyendo el carácter nulo final. Se solucionó calculando primero la longitud necesaria con `snprintf(NULL, 0, ...)` y comprobando que fuera menor que la capacidad disponible antes de escribir. Así se evita modificar parcialmente el buffer cuando no hay espacio suficiente.

---

**Firma digital:** [EDWINTUZYEH]
