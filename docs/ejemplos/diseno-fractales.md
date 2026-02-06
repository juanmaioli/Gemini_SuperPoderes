# Go Fractals CLI - Diseño

## Resumen

Una herramienta de línea de comandos que genera fractales en arte ASCII. Soporta dos tipos de fractales con salida configurable.

## Uso

```bash
# Triángulo de Sierpinski
fractals sierpinski --size 32 --depth 5

# Conjunto de Mandelbrot
fractals mandelbrot --width 80 --height 24 --iterations 100

# Carácter personalizado
fractals sierpinski --size 16 --char '#'

# Ayuda
fractals --help
fractals sierpinski --help
```

## Comandos

### `sierpinski`

Genera un triángulo de Sierpinski utilizando la subdivisión recursiva.

Parámetros (Flags):
- `--size` (predeterminado: 32): Ancho de la base del triángulo en caracteres.
- `--depth` (predeterminado: 5): Profundidad de la recursión.
- `--char` (predeterminado: '*'): Carácter a usar para los puntos rellenos.

Salida: El triángulo impreso en stdout, una línea por fila.

### `mandelbrot`

Renderiza el conjunto de Mandelbrot como arte ASCII. Mapea el conteo de iteraciones a caracteres.

Parámetros (Flags):
- `--width` (predeterminado: 80): Ancho de salida en caracteres.
- `--height` (predeterminado: 24): Altura de salida en caracteres.
- `--iterations` (predeterminado: 100): Máximo de iteraciones para el cálculo de escape.
- `--char` (predeterminado: gradiente): Carácter único, u omitir para usar el gradiente " .:-=+*#%@".

Salida: Rectángulo impreso en stdout.

## Arquitectura

```
cmd/
  fractals/
    main.go           # Punto de entrada, configuración de la CLI
internal/
  sierpinski/
    sierpinski.go     # Algoritmo
    sierpinski_test.go
  mandelbrot/
    mandelbrot.go     # Algoritmo
    mandelbrot_test.go
  cli/
    root.go           # Comando raíz, ayuda
    sierpinski.go     # Subcomando Sierpinski
    mandelbrot.go     # Subcomando Mandelbrot
```

## Dependencias

- Go 1.21+
- `github.com/spf13/cobra` para la CLI

## Criterios de Aceptación

1. `fractals --help` muestra el uso.
2. `fractals sierpinski` genera un triángulo reconocible.
3. `fractals mandelbrot` genera un conjunto de Mandelbrot reconocible.
4. Los parámetros `--size`, `--width`, `--height`, `--depth`, `--iterations` funcionan.
5. `--char` personaliza el carácter de salida.
6. Las entradas inválidas producen mensajes de error claros.
7. Todas las pruebas pasan.