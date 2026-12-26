# Ejercicio 4 · Reto: tres errores

**Episodio 4B · Ejercicio 4 de 4 · reto** · Tiempo orientativo: 6 minutos

## Enunciado

Este programa debería preguntar el nombre y las tazas, saludar y mostrar el total. Tiene **tres errores**, los tres relacionados con textos y números. Cópialo, ejecútalo y arréglalo hasta que salga lo que ves aquí.

```python
nombre = input("¿Cómo te llamas? ")
tazas = input("¿Cuántas tazas? ")
total = tazas * 1.25
print("Hola," + nombre)
print("Total:" + total)
```

Entradas, una por línea:

```text
Ana
2
```

Debajo de las dos preguntas, así debe quedar:

```text
Hola, Ana
Total: 2.5
```

<details>
<summary>💡 Pista</summary>

Dos errores los verás en rojo, de uno en uno. **El tercero no avisa**: el programa termina sin quejarse. Compara tu salida con la que debe salir, letra por letra, espacios incluidos.

</details>

## Cómo pensarlo

El círculo es el de siempre: **ejecutar → leer el mensaje → arreglar → volver a ejecutar**. Y cuando no haya nada en rojo, compara la salida con la esperada.

Hoy, tres preguntas:

1. Si viene de `input` y vas a hacer cuentas, **¿lo has convertido con `int`?**
2. Si juntas un texto y un número, **¿has puesto una coma en vez de un `+`?**
3. Si pegas textos con `+`, **¿están los espacios?**

## Solución

```python
nombre = input("¿Cómo te llamas? ")

# input siempre da un texto: int lo convierte en número.
tazas = int(input("¿Cuántas tazas? "))
total = tazas * 1.25

# Con +, el espacio va dentro de las comillas, después de la coma.
print("Hola, " + nombre)

# Un texto y un número se juntan con una coma, no con +.
print("Total:", total)
```

Salida:

```text
¿Cómo te llamas? Ana
¿Cuántas tazas? 2
Hola, Ana
Total: 2.5
```

### Cómo se llega hasta ahí, vuelta a vuelta

#### Vuelta 1 · Lo que viene de `input` es texto (línea 3)

En el Python Tutor de 0xCAFE aparece:

```text
¿Cómo te llamas? Ana
¿Cuántas tazas? 2
✕ TypeError en la línea 3: can't multiply sequence by non-int of type 'float'
Estás mezclando tipos que no encajan, como sumar un número y un texto.
```

El mensaje dice, en inglés, que no se puede multiplicar un texto por un decimal. Mira la pizarra: `tazas` guarda un `"2"` con comillas. El error sale en la línea 3, pero **se arregla en la 2**, que es donde se guarda la respuesta. **Arreglo:** `tazas = int(input("¿Cuántas tazas? "))`.

#### Vuelta 2 · Un texto y un número con `+` (línea 5)

```text
¿Cómo te llamas? Ana
¿Cuántas tazas? 2
Hola,Ana
✕ TypeError en la línea 5: can only concatenate str (not "float") to str
Estás mezclando tipos que no encajan, como sumar un número y un texto.
```

`"Total:"` es un texto y `total` es un número con decimales: el `+` no sabe si sumar o pegar. **Arreglo:** cambiar el `+` por una coma, `print("Total:", total)`.

Fíjate en que el saludo ha salido pegado: `Hola,Ana`. Es el tercer error, y Python no se queja de él.

#### Vuelta 3 · El espacio que no avisa (línea 4)

Ya no hay nada en rojo, pero la primera línea no es la que se pedía:

```text
¿Cómo te llamas? Ana
¿Cuántas tazas? 2
Hola,Ana
Total: 2.5
```

Con el `+`, Python pega exactamente lo que hay, y a `"Hola,"` le falta el espacio. **Arreglo:** añadirlo dentro de las comillas, después de la coma: `print("Hola, " + nombre)`.

## Si no usas el Python Tutor

En Python instalado en tu computadora, los errores salen con otro aspecto: un bloque que empieza por `Traceback`. Lo importante está en la última línea:

| Vuelta | Última línea del mensaje de Python |
|:------:|---|
| 1 | `TypeError: can't multiply sequence by non-int of type 'float'` |
| 2 | `TypeError: can only concatenate str (not "float") to str` |
| 3 | No hay mensaje: sale `Hola,Ana` en lugar de `Hola, Ana` |

## Fíjate

- **La línea del error no siempre es la línea que hay que cambiar.** En la vuelta 1, Python se queja en la 3, pero el arreglo está en la 2.
- También vale `print("Hola,", nombre)`, con una coma: Python pone el espacio por ti.
- Revisa la salida aunque no haya nada en rojo. Los errores que no avisan son los más fáciles de pasar por alto.

## Pruébalo

Copia el **programa con errores** (no la solución) en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), escribe `Ana` y `2` en **Entradas**, una por línea, y haz tú las tres vueltas. Después de cada ejecución, pulsa **Editar** para poder cambiar el código.

---

[← Ejercicio 3](03-que-sale.md) · [Índice del episodio](README.md) · [Siguiente: Ejercicio extra →](05-extra-a-cuanto-toca.md)
