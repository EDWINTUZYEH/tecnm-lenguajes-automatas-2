# Bitácora de Requerimientos y Auditoría IA — Sesión 40

**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Hito 4: Demostración Final del Compilador  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Edwin Armando Tuz Yeh  
**Matrícula:** 24531358  
**Track:** (C)
---

## 1. Fase 1: El Artesano (Dificultad Manual)

*Reto:* Compilador Modular Funcional Completo.

**Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:**

> Al implementar la función `ejecutar_programa()`, identifiqué la dificultad de recorrer correctamente las sentencias separadas por punto y coma y conservar los valores de las variables durante la ejecución. También fue necesario controlar el límite de 16 variables establecido por la estructura `Variable` y reconocer correctamente las operaciones permitidas (+, - y *). Otro aspecto importante fue identificar la instrucción `return` para devolver el resultado y finalizar la ejecución.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar. |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores. |
| **Especificación (E)** | Implementar `ejecutar_programa()` para interpretar asignaciones y `return`, utilizando las funciones auxiliares proporcionadas. |
| **Output (O)** | Código modular en C, compatible con `api_sesion40.h` y el harness, sin incluir `main()`. |

### 2.2 Prompt Estructurado

```text
Contexto:
Estoy desarrollando un compilador modular en C para la materia Lenguajes y Autómatas II. Necesito implementar la función ejecutar_programa() de la Sesión 40 utilizando api_sesion40.h y las funciones auxiliares proporcionadas.

Rol:
Actúa como un ingeniero de software especializado en programación en C y compiladores.

Especificación:
Implementa ejecutar_programa(const char *fuente) respetando exactamente la firma establecida.
El programa debe:
- Recorrer las sentencias separadas por punto y coma.
- Procesar asignaciones de variables.
- Conservar los valores de las variables durante la ejecución.
- Admitir las operaciones +, - y * con dos átomos.
- Reconocer return, devolver el resultado de su expresión y finalizar.
- Considerar que las variables no asignadas valen cero.
- Devolver cero si la fuente es NULL, está vacía o no contiene return.
- Respetar el máximo de 16 variables.
- Utilizar las funciones auxiliares proporcionadas.
- No modificar la estructura Variable ni agregar main().
- Ser compatible con gcc -std=c11 -Wall -Wextra -Werror.

Output:
Entrega únicamente el código completo de la función y las funciones auxiliares que sean necesarias, sin modificar el contrato de la API ni agregar funcionalidades que no se solicitan.
```

---

## 3. Código Devuelto por el Modelo

```c
#include "api_sesion40.h"

static int es_letra(char c) {
    return (c >= 'a' && c <= 'z') ||
           (c >= 'A' && c <= 'Z') || c == '_';
}

static int es_alnum(char c) {
    return es_letra(c) || (c >= '0' && c <= '9');
}

static const char *saltar(const char *p) {
    while (*p == ' ' || *p == '\t' || *p == '\n' || *p == '\r')
        p++;
    return p;
}

static const char *leer_nombre(const char *p, char *destino) {
    int i = 0;

    while (es_alnum(*p)) {
        if (i < 15)
            destino[i++] = *p;
        p++;
    }

    destino[i] = '\0';
    return p;
}

static int comparar(const char *a, const char *b) {
    while (*a && *a == *b) {
        a++;
        b++;
    }
    return (unsigned char)*a - (unsigned char)*b;
}

static long buscar(const Variable *vars, int n, const char *nombre) {
    for (int i = 0; i < n; i++) {
        if (comparar(vars[i].nombre, nombre) == 0)
            return vars[i].valor;
    }
    return 0;
}

static const char *leer_atomo(const char *p, const Variable *vars,
                              int n, long *valor) {
    int signo = 1;
    p = saltar(p);

    if (*p == '+' || *p == '-') {
        if (*p == '-')
            signo = -1;
        p++;
    }

    p = saltar(p);

    if (*p >= '0' && *p <= '9') {
        long v = 0;

        while (*p >= '0' && *p <= '9') {
            v = v * 10 + (*p - '0');
            p++;
        }

        *valor = signo * v;
        return p;
    }

    if (es_letra(*p)) {
        char nombre[16];
        p = leer_nombre(p, nombre);
        *valor = signo * buscar(vars, n, nombre);
        return p;
    }

    *valor = 0;
    return p;
}

static long evaluar(const char *p, const Variable *vars,
                    int n, const char **fin) {
    long a = 0;
    long b = 0;

    p = leer_atomo(p, vars, n, &a);
    p = saltar(p);

    if (*p == '+' || *p == '-' || *p == '*') {
        char op = *p++;
        p = leer_atomo(p, vars, n, &b);

        if (op == '+')
            a += b;
        else if (op == '-')
            a -= b;
        else
            a *= b;
    }

    *fin = p;
    return a;
}

long ejecutar_programa(const char *fuente) {
    Variable vars[16];
    int n = 0;

    if (fuente == 0)
        return 0;

    const char *p = saltar(fuente);

    while (*p != '\0') {
        p = saltar(p);

        if (*p == '\0')
            break;

        if (p[0] == 'r' && p[1] == 'e' && p[2] == 't' &&
            p[3] == 'u' && p[4] == 'r' && p[5] == 'n' &&
            (p[6] == '\0' || p[6] == ' ' || p[6] == '\t' ||
             p[6] == '\n' || p[6] == '\r' || p[6] == ';')) {
            p += 6;
            const char *fin;
            return evaluar(p, vars, n, &fin);
        }

        if (es_letra(*p)) {
            char nombre[16];
            p = leer_nombre(p, nombre);
            p = saltar(p);

            if (*p == '=') {
                p++;

                const char *fin;
                long valor = evaluar(p, vars, n, &fin);
                int encontrada = 0;

                for (int i = 0; i < n; i++) {
                    if (comparar(vars[i].nombre, nombre) == 0) {
                        vars[i].valor = valor;
                        encontrada = 1;
                        break;
                    }
                }

                if (!encontrada && n < 16) {
                    int i = 0;

                    while (nombre[i] != '\0') {
                        vars[n].nombre[i] = nombre[i];
                        i++;
                    }

                    vars[n].nombre[i] = '\0';
                    vars[n].valor = valor;
                    n++;
                }

                p = fin;
            }
        }

        p = saltar(p);

        if (*p == ';')
            p++;
        else if (*p != '\0') {
            while (*p != '\0' && *p != ';')
                p++;

            if (*p == ';')
                p++;
        }
    }

    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

*Pruebas ejecutadas:* Seis programas representativos.

### Salida del harness

```text
=== AUDITORIA SESION 40 - Compilador Modular Funcional Completo ===
Caso                               esperado:              obtenido:              resultado
[ 1] x = 5; return x + 3                esperado: 8            obtenido: 8            OK
[ 2] x = 2; y = x * 3; return y - 1     esperado: 5            obtenido: 5            OK
[ 3] a = 4; b = a * a; return b         esperado: 16           obtenido: 16           OK
[ 4] return 7                           esperado: 7            obtenido: 7            OK
[ 5] x = 0; return x                    esperado: 0            obtenido: 0            OK
[ 6] return z                           esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
```

* [x] Caso base y límites superados sin Crash.
* [ ] No existen accesos fuera de límites ni Memory Leaks.
* [ ] La complejidad teórica coincide con la implementada.

### Reporte Crítico

**¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?**

> La implementación inicial necesitaba considerar el límite de almacenamiento de nombres de variables y la capacidad máxima de 16 variables. Se revisó que los nombres se guardaran dentro de los 16 caracteres disponibles, incluyendo el carácter nulo, y que no se agregaran nuevas variables cuando la tabla estuviera llena. También se verificó que las variables no asignadas devolvieran cero. Los seis casos del harness permiten comprobar las operaciones, las asignaciones y el funcionamiento de return.

---

**Firma digital:** [EDWINTUZYEH]
