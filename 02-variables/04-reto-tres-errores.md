# Ejercicio 4 · Reto: tres errores

**Episodio 2B · Ejercicio 4 de 4 · reto** · Tiempo orientativo: 5 minutos

## Enunciado

Este programa no funciona. Tiene **tres errores** con variables, de los que vimos en el episodio. Cópialo, ejecútalo y arréglalos hasta que salga lo que ves aquí.

```python
print(nombre)
nombre = "Ana"
mi cafe = "con leche"
print(Mi_cafe)
```

Así debe quedar:

```text
Ana
con leche
```

<details>
<summary>💡 Pista</summary>

Python te enseña los errores **de uno en uno**, y no siempre en el orden de las líneas: el primer error no tiene por qué estar en la línea 1. Arregla el primero, vuelve a ejecutar y mira cuál sale después. Y recuerda que el mensaje se lee empezando por la **última línea**.

</details>

## Cómo pensarlo

El método es siempre el mismo: **ejecutar → ¿hay error? → leer la última línea → arreglar → volver a ejecutar**.

Con variables, además, hay tres preguntas que ayudan en casi todos los errores:

1. **¿Existe ya la caja?** Si no, créala antes de usarla.
2. **¿Está escrita exactamente igual?** Mayúsculas incluidas.
3. **¿Su etiqueta tiene algún espacio?** Si lo tiene, usa `_`.

## Solución

```python
# La caja «nombre» se crea ANTES de usarla.
nombre = "Ana"
print(nombre)

# La etiqueta no puede llevar espacios: guion bajo.
mi_cafe = "con leche"

# Escrita exactamente igual que arriba: todo en minúscula.
print(mi_cafe)
```

Salida:

```text
Ana
con leche
```

### Cómo se llega hasta ahí, vuelta a vuelta

Los tres errores salen **en un orden que no es el de las líneas**. Esa es la lección del ejercicio.

#### Vuelta 1 · El espacio (línea 3)

Ejecutas el programa tal como está. En el Python Tutor de 0xCAFE aparece:

```text
✕ Error de sintaxis en la línea 3: sintaxis no válida
```

El tutor marca la línea 3 y se queda en **Paso 0 / 0**: no ha llegado a ejecutar ni una línea. Con un error de sintaxis, Python se niega a empezar el programa, y por eso todavía no se ha quejado de la línea 1.

Una etiqueta no puede llevar espacios: Python no sabe dónde acaba. En tu computadora, con Python 3.13, se ve así (la última línea es la que importa):

```text
  File "main.py", line 3
    mi cafe = "con leche"
       ^^^^
SyntaxError: invalid syntax
```

La flecha señala «cafe», la segunda palabra de la línea 3. **Arreglo:** sustituye el espacio por un guion bajo, `mi_cafe`.

#### Vuelta 2 · La caja que no existe (línea 1)

```python
print(nombre)
nombre = "Ana"
mi_cafe = "con leche"
print(Mi_cafe)
```

Ahora el programa sí empieza. En el tutor:

```text
✕ NameError en la línea 1: name 'nombre' is not defined
```

En tu computadora:

```text
Traceback (most recent call last):
  File "main.py", line 1, in <module>
    print(nombre)
          ^^^^^^
NameError: name 'nombre' is not defined
```

Python ejecuta de arriba abajo: en la línea 1 intenta mostrar la caja `nombre`, pero esa caja se crea en la línea 2. **Arreglo:** intercambia las líneas 1 y 2, para guardar antes de mostrar.

#### Vuelta 3 · La etiqueta con otra letra (línea 4)

```python
nombre = "Ana"
print(nombre)
mi_cafe = "con leche"
print(Mi_cafe)
```

Sale `Ana` y, a continuación, el último error. En el tutor:

```text
✕ NameError en la línea 4: name 'Mi_cafe' is not defined
```

En tu computadora:

```text
Ana
Traceback (most recent call last):
  File "main.py", line 4, in <module>
    print(Mi_cafe)
          ^^^^^^^
NameError: name 'Mi_cafe' is not defined. Did you mean: 'mi_cafe'?
```

La caja se creó como `mi_cafe`, en minúscula, y aquí se pide `Mi_cafe`, con mayúscula. Para Python son dos etiquetas distintas. **Arreglo:** escribe `mi_cafe` igual que en la línea 3. Ejecuta otra vez y sale lo que se pedía.

## Fíjate

- Los errores de **sintaxis** salen antes que los demás, porque Python lee todo el programa antes de ejecutar nada. Los errores de **nombre** salen durante la ejecución, cuando llega a esa línea.
- El mensaje se lee **empezando por la última línea**: ahí está el tipo de error (`SyntaxError`, `NameError`) y qué falla.
- Hay más de una solución válida. Por ejemplo, también funciona poner las dos líneas de `=` arriba y los dos `print` debajo, siempre que cada caja esté creada antes de mostrarla.
- Según tu versión de Python, el mensaje puede cambiar un poco (por ejemplo, la sugerencia «Did you mean» no aparece en versiones antiguas), pero el tipo de error y la línea son los mismos.

## Pruébalo

Copia el **programa con errores** (no la solución) en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), pulsa **Ejecutar** y lee el mensaje. Arregla un error, pulsa **Editar** y ejecuta de nuevo, hasta que los tres hayan desaparecido.

---

[← Ejercicio 3](03-que-sale.md) · [Índice del episodio](README.md) · [Siguiente: Ejercicio extra →](05-extra-cambio-de-cajas.md)
