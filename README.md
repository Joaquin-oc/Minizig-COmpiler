# Compiladores MiniZig | Proyecto de Compiladores

En el presente proyecto realizamos un compilador completo para **MiniZig**, un lenguaje de programación inspirado en [Zig](https://ziglang.org/), que genera código **Assembly x86-64** (Linux).

> MiniZig adopta gran parte de la sintaxis y construcciones de Zig, pero **no** es una implementación completa del lenguaje oficial.

---

## Integrantes

| Nombre |
|---|
| Joaquin Andre Ocaña Aniya |
| Valeria Valentina Rios Gomez |
| Adriana Lucia Castro Quiñones |

---

## Descripción

El proyecto implementa las principales etapas del proceso de compilación:

1. **Análisis léxico** (scanner)
2. **Análisis sintáctico** (parser)
3. **Construcción del AST** (Árbol de Sintaxis Abstracta)
4. **Optimizaciones**
5. **Generación de código Assembly x86-64**

Además, incluye un **backend en Node.js** que expone el compilador mediante una **API HTTP**, facilitando su integración con una interfaz web.

---

## Repositorios

- **Compilador / Backend:** https://github.com/valeriarios1502/Compiladores_MiniZig
- **Frontend:** https://github.com/LuceNyx/proyectocompiladores2-front

---

## Características del lenguaje

- Declaraciones `var` y `const`
- Tipos: `i32`, `u32`, `u8`, `i64`, `f64` y tipos definidos por el usuario
- Literales: enteros, flotantes, hexadecimales (`0x`), binarios (`0b`), strings, chars, booleanos, `null` y `undefined`
- Funciones con `fn` y `pub fn`, incluyendo parámetros `comptime`
- `struct` y `union`
- Expresiones aritméticas, relacionales y lógicas
- Control de flujo: `if`, `else`, `while`, `for`, `switch`, `break`, `continue`, `return`
- `print`, `new`, `free` y `defer`
- Templates y lambdas
- Arrays y matrices (2D)
- `try`, `catch`, `enum`, `error`, punteros, referencias y opcionales

### Ejemplo

```zig
pub fn fib(n: i64) i64 {
    if (n < 2) then {
        return n;
    }
    return fib(n - 1) + fib(n - 2);
}

pub fn main() i64 {
    var result: i64 = fib(35);
    print(result);
    return result;
}
```

La gramática completa se encuentra en la documentación del proyecto.

---

## Instalación y uso

### 1. Clonar el repositorio

```bash
git clone https://github.com/valeriarios1502/Compiladores_MiniZig.git
cd Compiladores_MiniZig
```

### 2. Compilar el compilador

```bash
g++ -std=c++17 main.cpp scanner.cpp token.cpp parser.cpp ast.cpp Typechecker.cpp visitor.cpp -o compilador
```

### 3. Ejecutar sobre un archivo de entrada

```bash
# Linux / macOS
./compilador inputs/input1.txt

# Windows (CMD / PowerShell)
.\compilador.exe inputs\input1.txt
```

### 4. Ejecutar todos los inputs

```bash
python3 run_all_inputs.py
```

### 5. Backend (API HTTP)

```bash
npm install
```

> El Assembly generado está orientado a **Linux x86-64**. En macOS con Apple Silicon (ARM64) o en Windows, se recomienda ensamblar y ejecutar dentro de un contenedor Docker.

---

## Evaluación experimental

Se compararon MiniZig, **Clang/LLVM**, **Rustc** y **Go Compiler** con tres benchmarks equivalentes (loops, arrays y recursión), todos ejecutados en un contenedor Docker Linux x86-64. Los detalles están en el informe.

**Herramientas de medición:** `hyperfine` (tiempo de compilación y ejecución), `/usr/bin/time -v` (memoria), `size` (tamaño de secciones) y `count_asm.py` (conteo de instrucciones Assembly).

---

## Conclusiones

- MiniZig logra **tiempos de compilación bajos** (~330–360 ms), comparables con Go y bastante menores que Clang y Rustc, gracias a una cadena de compilación más simple.
- Genera **binarios pequeños** (~2 KB), similares a Clang y mucho menores que Rust y Go (que incluyen runtime y librería estándar).
- Su capacidad de optimización es limitada frente a compiladores maduros.

### Trabajo futuro

- Eliminación de código muerto
- Propagación de constantes
- Desenrollado de bucles
- Optimización de llamadas recursivas
- Registrar el tiempo de ejecución de los binarios generados por MiniZig
