# Go Fractals CLI - Plan de Implementación

Ejecutá este plan utilizando la habilidad `superpowers:subagent-driven-development`.

## Contexto

Construcción de una herramienta CLI que genera fractales en ASCII. Consultá `diseno-fractales.md` para la especificación completa.

## Tareas

### Tarea 1: Configuración del Proyecto

Crear el módulo de Go y la estructura de directorios.

**Hacer:**
- Inicializar `go.mod` con el nombre de módulo `github.com/superpowers-test/fractals`.
- Crear la estructura de directorios: `cmd/fractals/`, `internal/sierpinski/`, `internal/mandelbrot/`, `internal/cli/`.
- Crear un `cmd/fractals/main.go` mínimo que imprima "fractals cli".
- Añadir la dependencia `github.com/spf13/cobra`.

**Verificar:**
- `go build ./cmd/fractals` tiene éxito.
- `./fractals` imprime "fractals cli".

---

### Tarea 2: Framework de CLI con Ayuda

Configurar el comando raíz de Cobra con salida de ayuda.

**Hacer:**
- Crear `internal/cli/root.go` con el comando raíz.
- Configurar el texto de ayuda que muestra los subcomandos disponibles.
- Conectar el comando raíz en `main.go`.

**Verificar:**
- `./fractals --help` muestra el uso con "sierpinski" y "mandelbrot" listados como comandos disponibles.
- `./fractals` (sin argumentos) muestra la ayuda.

---

### Tarea 3: Algoritmo de Sierpinski

Implementar el algoritmo de generación del triángulo de Sierpinski.

**Hacer:**
- Crear `internal/sierpinski/sierpinski.go`.
- Implementar `Generate(size, depth int, char rune) []string` que retorne las líneas del triángulo.
- Usar el algoritmo de subdivisión recursiva de puntos medios.
- Crear `internal/sierpinski/sierpinski_test.go` con las pruebas:
  - Triángulo pequeño (size=4, depth=2) coincide con la salida esperada.
  - Size=1 retorna un solo carácter.
  - Depth=0 retorna un triángulo relleno.

**Verificar:**
- `go test ./internal/sierpinski/...` pasa.

---

### Tarea 4: Integración de Sierpinski en la CLI

Conectar el algoritmo de Sierpinski a un subcomando de la CLI.

**Hacer:**
- Crear `internal/cli/sierpinski.go` con el subcomando `sierpinski`.
- Añadir parámetros: `--size` (predeterminado 32), `--depth` (predeterminado 5), `--char` (predeterminado '*').
- Llamar a `sierpinski.Generate()` e imprimir el resultado en stdout.

**Verificar:**
- `./fractals sierpinski` genera un triángulo.
- `./fractals sierpinski --size 16 --depth 3` genera un triángulo más pequeño.
- `./fractals sierpinski --help` muestra la documentación de los parámetros.

---

### Tarea 5: Algoritmo de Mandelbrot

Implementar el renderizador ASCII del conjunto de Mandelbrot.

**Hacer:**
- Crear `internal/mandelbrot/mandelbrot.go`.
- Implementar `Render(width, height, maxIter int, char string) []string`.
- Mapear la región del plano complejo (real de -2.5 a 1.0, imaginario de -1.0 a 1.0) a las dimensiones de salida.
- Mapear el conteo de iteraciones al gradiente de caracteres " .:-=+*#%@" (o a un carácter único si se proporciona).
- Crear `internal/mandelbrot/mandelbrot_test.go` con las pruebas:
  - Las dimensiones de salida coinciden con el ancho/alto solicitado.
  - Un punto conocido dentro del conjunto (0,0) se mapea al carácter de iteración máxima.
  - Un punto conocido fuera del conjunto (2,0) se mapea a un carácter de iteración baja.

**Verificar:**
- `go test ./internal/mandelbrot/...` pasa.

---

### Tarea 6: Integración de Mandelbrot en la CLI

Conectar el algoritmo de Mandelbrot a un subcomando de la CLI.

**Hacer:**
- Crear `internal/cli/mandelbrot.go` con el subcomando `mandelbrot`.
- Añadir parámetros: `--width` (predeterminado 80), `--height` (predeterminado 24), `--iterations` (predeterminado 100), `--char` (predeterminado "").
- Llamar a `mandelbrot.Render()` e imprimir el resultado en stdout.

**Verificar:**
- `./fractals mandelbrot` genera un conjunto de Mandelbrot reconocible.
- `./fractals mandelbrot --width 40 --height 12` genera una versión más pequeña.
- `./fractals mandelbrot --help` muestra la documentación de los parámetros.

---

### Tarea 7: Configuración del Juego de Caracteres

Asegurar que el parámetro `--char` funcione de manera consistente en ambos comandos.

**Hacer:**
- Verificar que el parámetro `--char` de Sierpinski pase el carácter al algoritmo.
- Para Mandelbrot, `--char` debería usar un solo carácter en lugar del gradiente.
- Añadir pruebas para la salida de caracteres personalizados.

**Verificar:**
- `./fractals sierpinski --char '#'` usa el carácter '#'.
- `./fractals mandelbrot --char '.'` usa '.' para todos los puntos rellenos.
- Las pruebas pasan.

---

### Tarea 8: Validación de Entradas y Manejo de Errores

Añadir validación para entradas inválidas.

**Hacer:**
- Sierpinski: size debe ser > 0, depth debe ser >= 0.
- Mandelbrot: width/height deben ser > 0, iterations debe ser > 0.
- Retornar mensajes de error claros para entradas inválidas.
- Añadir pruebas para casos de error.

**Verificar:**
- `./fractals sierpinski --size 0` imprime el error y sale con código distinto de cero.
- `./fractals mandelbrot --width -1` imprime el error y sale con código distinto de cero.
- Los mensajes de error son claros y útiles.

---

### Tarea 9: Pruebas de Integración

Añadir pruebas de integración que invoquen la CLI.

**Hacer:**
- Crear `cmd/fractals/main_test.go` o `test/integration_test.go`.
- Probar la invocación completa de la CLI para ambos comandos.
- Verificar el formato de salida y los códigos de salida.
- Probar que los casos de error retornen un código de salida distinto de cero.

**Verificar:**
- `go test ./...` pasa todas las pruebas, incluidas las de integración.

---

### Tarea 10: README

Documentar el uso y ejemplos.

**Hacer:**
- Crear un `README.md` con:
  - Descripción del proyecto.
  - Instalación: `go install ./cmd/fractals`.
  - Ejemplos de uso para ambos comandos.
  - Ejemplo de salida (muestras pequeñas).

**Verificar:**
- El README describe con precisión la herramienta.
- Los ejemplos en el README realmente funcionan.