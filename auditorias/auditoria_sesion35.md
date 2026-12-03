# Bitácora de Requerimientos y Auditoría IA — Sesión 35

**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Paso de Argumentos por Registro  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Edwin Armando Tuz Yeh  
**Matrícula:** 24531358  
**Track:** (C)
---

## 1. Fase 1: El Artesano (Dificultad Manual)

*Reto:* Mapeo a registros RDI, RSI, RDX, RCX, R8, R9.

**Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:**

La principal dificultad fue identificar el orden correcto de los registros para los argumentos enteros y flotantes. También tuve que cuidar los límites de los arreglos para evitar acceder a posiciones inexistentes. Para solucionarlo utilicé condiciones que verifican cuántos registros están disponibles antes de asignar uno.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
|---|---|
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar. |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores. |
| **Especificación (E)** | Asignar argumentos enteros y flotantes a los registros System V AMD64, contar los argumentos que pasan a la pila y respetar la alineación de pila a 16 bytes. |
| **Output (O)** | Código modular y análisis de complejidad. |

### 2.2 Prompt Estructurado

```text
Actúa como un ingeniero de software especializado en sistemas
y compiladores.

Necesito implementar dos funciones en lenguaje C para la
convención ABI System V AMD64.

La función registro_argumento(int indice, char tipo)
debe asignar los argumentos enteros a los registros
%rdi, %rsi, %rdx, %rcx, %r8 y %r9.

Los argumentos flotantes deben asignarse a los registros
%xmm0 hasta %xmm7, utilizando contadores independientes.

Si se exceden los registros disponibles, debe devolver "pila".

La función en_pila(int total, int flotantes) debe calcular
cuántos argumentos terminan en la pila, considerando
separadamente los límites de enteros y flotantes.

Respeta exactamente las firmas de api_sesion35.h.
No agregues main() y utiliza código modular.

Incluye validaciones de límites y evita accesos fuera
de los arreglos.

Utiliza únicamente bibliotecas estándar de C.
```

---

## 3. Código Devuelto por el Modelo

```c
#include <stdio.h>
#include <string.h>
#include "api_sesion35.h"

const char *registro_argumento(int indice, char tipo) {

    static const char *enteros[] = {
        "%rdi", "%rsi", "%rdx",
        "%rcx", "%r8", "%r9"
    };

    static const char *flotantes[] = {
        "%xmm0", "%xmm1", "%xmm2", "%xmm3",
        "%xmm4", "%xmm5", "%xmm6", "%xmm7"
    };

    if (indice < 0)
        return "pila";

    if (tipo == 'e' || tipo == 'p')
        return indice < 6 ? enteros[indice] : "pila";

    if (tipo == 'f' || tipo == 'd')
        return indice < 8 ? flotantes[indice] : "pila";

    return "pila";
}

int en_pila(int total, int flotantes) {

    if (total < 0 || flotantes < 0 || flotantes > total)
        return 0;

    int enteros = total - flotantes;

    int pila_enteros = enteros > 6 ? enteros - 6 : 0;
    int pila_flotantes = flotantes > 8 ? flotantes - 8 : 0;

    return pila_enteros + pila_flotantes;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

**Pruebas ejecutadas:** Funciones con múltiples parámetros.

### Salida del harness

```text
=== AUDITORIA SESION 35 - Mapeo a registros RDI, RSI, RDX, RCX, R8, R9 ===
Caso                               esperado:              obtenido:              resultado
[ 1] registro_argumento(0, 'e')         esperado: %rdi         obtenido: %rdi         OK
[ 2] registro_argumento(5, 'e')         esperado: %r9          obtenido: %r9          OK
[ 3] registro_argumento(3, 'f')         esperado: %xmm3        obtenido: %xmm3        OK
[ 4] registro_argumento(6, 'e')         esperado: pila         obtenido: pila         OK
[ 5] en_pila(8, 0)                      esperado: 2            obtenido: 2            OK
[ 6] en_pila(7, 3)                      esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE.
```

- [x] Caso base y límites superados sin Crash.
- [x] No existen accesos fuera de límites ni Memory Leaks.
- [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico

**¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?**

La IA podía omitir la validación de índices negativos y tipos de argumentos no reconocidos. Para solucionarlo agregué condiciones que verifican los valores antes de acceder a los arreglos. También comprobé que los argumentos enteros y flotantes utilicen contadores independientes. La complejidad de las funciones es O(1), porque realizan operaciones y comparaciones constantes.

---

**Firma digital:** [EDWINTUZYEH]
