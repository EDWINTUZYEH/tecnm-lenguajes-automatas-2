# Bitácora de Requerimientos y Auditoría IA — Sesión 34

**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Marco de Pila y Prólogo/Epílogo  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Edwin Armando Tuz Yeh  
**Matrícula:** 24531358  
**Track:**   (c)

---

## 1. Fase 1: El Artesano (Dificultad Manual)

*Reto:* Configuración de punteros RBP y RSP.

**Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:**

> La principal dificultad fue calcular correctamente el espacio que necesita la función en la pila, considerando las variables locales y los registros que deben preservarse. También tuve que cuidar que el puntero RSP quedara alineado a 16 bytes y validar que los valores negativos fueran rechazados.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar. |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores. |
| **Especificación (E)** | Convención de llamada ABI System V. |
| **Output (O)** | Código modular para calcular el marco alineado y generar el epílogo de la función. |

### 2.2 Prompt Estructurado

```text
Actúa como un ingeniero de software especializado en sistemas
y compiladores.

Necesito implementar dos funciones en C para la sesión 34
de Lenguajes y Autómatas II.

La primera función debe llamarse:
int marco_alineado(int locales, int callee_saved);

Debe calcular el menor espacio necesario para las variables
locales, considerando los registros callee-saved y dejando
la pila alineada a 16 bytes.

Si locales o callee_saved son negativos, debe devolver -1.

La segunda función debe llamarse:
const char *epilogo(void);

Debe devolver exactamente la cadena:
"leave; ret"

Respeta las firmas de api_sesion34.h.
No incluyas main().
Utiliza código C compatible con GCC y que compile
con -Wall -Wextra -Werror.

Entrega el código completo y explica brevemente
su funcionamiento.
```

---

## 3. Código Devuelto por el Modelo

```c
#include "api_sesion34.h"
#include <stdio.h>
#include <string.h>

int marco_alineado(int locales, int callee_saved) {

    if (locales < 0 || callee_saved < 0) {
        return -1;
    }

    int residuo = (16 - ((locales - (callee_saved * 8)) % 16)) % 16;

    return locales + residuo;
}

const char *epilogo(void) {
    return "leave; ret";
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

*Pruebas ejecutadas:* Preservación de registros Callee-Saved.

### Salida del harness

```text
=== AUDITORIA SESION 34 - Configuracion de punteros RBP y RSP ===
Caso                               esperado:              obtenido:              resultado
[ 1] marco_alineado(0, 0)               esperado: 0            obtenido: 0            OK
[ 2] marco_alineado(8, 0)               esperado: 16           obtenido: 16           OK
[ 3] marco_alineado(24, 0)              esperado: 32           obtenido: 32           OK
[ 4] marco_alineado(8, 1)               esperado: 8            obtenido: 8            OK
[ 5] marco_alineado(-1, 0)              esperado: -1           obtenido: -1           OK
[ 6] epilogo()                          esperado: leave; ret   obtenido: leave; ret   OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion34.md
```

- [x] Caso base y límites superados sin *Crash*.
- [x] No existen accesos fuera de límites ni *Memory Leaks*.
- [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico

*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*

> La IA no consideró explícitamente el posible desbordamiento de enteros al multiplicar la cantidad de registros callee-saved por 8. Revisé la fórmula y comprobé los casos del harness, incluyendo valores negativos y diferentes cantidades de espacio local. Las seis pruebas fueron superadas correctamente.

---

**Firma digital:** [EDWINTUZYEH]
