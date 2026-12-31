# Ejercicio 4 · Reto: tres errores

**Episodio 7B · Ejercicio 4 de 4 · reto** · Tiempo orientativo: 6 minutos

## Enunciado

Con un `3`, este programa debería servir las tazas 1, 2 y 3 y, al final, mostrar «Todas servidas». Tiene **tres errores**. Cópialo, ejecútalo y arréglalo hasta que salga lo que ves aquí.

```python
tazas = input("¿Cuántas tazas? ")
for taza in range(1, tazas)
    print("Sirvo la taza", taza)
print("Todas servidas")
```

En Entradas, escribe un `3`. Así debe quedar:

```text
¿Cuántas tazas? 3
Sirvo la taza 1
Sirvo la taza 2
Sirvo la taza 3
Todas servidas
```

<details>
<summary>💡 Pista</summary>

El primer error sale nada más pulsar Ejecutar. El segundo, con el programa ya en marcha. Y el tercero no sale en rojo: **cuenta las tazas**.

</details>

## Cómo pensarlo

El círculo es el de siempre: **ejecutar → leer el mensaje → arreglar → volver a ejecutar**.

Y cuando no queda nada en rojo, todavía falta un paso: **comparar la salida con la que esperabas**, línea a línea. Si te sobra o te falta una vuelta, mira el final de `range`.

## Solución

```python
# range necesita un número entero: hay que convertir la respuesta con int.
tazas = int(input("¿Cuántas tazas? "))

# Los dos puntos, al final. Y + 1, para que la última taza también entre.
for taza in range(1, tazas + 1):
    print("Sirvo la taza", taza)

print("Todas servidas")
```

Salida:

```text
¿Cuántas tazas? 3
Sirvo la taza 1
Sirvo la taza 2
Sirvo la taza 3
Todas servidas
```

### Cómo se llega hasta ahí, vuelta a vuelta

#### Vuelta 1 · Los dos puntos (línea 2)

En el Python Tutor de 0xCAFE aparece, sin dar ni un paso:

```text
✕ Error de sintaxis en la línea 2: falta «:» al final de la línea
Revisa la línea marcada y la de justo antes.
```

El `for` lleva dos puntos, igual que el `if` y el `while`. **Arreglo:** `for taza in range(1, tazas):`.

#### Vuelta 2 · `range` no cuenta con textos (línea 2)

Ahora el programa pregunta, pero se para al llegar al `for`:

```text
¿Cuántas tazas? 3
✕ TypeError en la línea 2: 'str' object cannot be interpreted as an integer
Estás mezclando tipos que no encajan, como sumar un número y un texto.
```

El mensaje dice, en inglés, que un texto no puede hacer de número entero. Mira la pizarra: `tazas` guarda un `"3"` con comillas, porque viene de `input`. **Arreglo**, en la línea 1: `tazas = int(input("¿Cuántas tazas? "))`.

#### Vuelta 3 · Falta una taza (línea 2)

No sale nada en rojo, pero cuenta:

```text
¿Cuántas tazas? 3
Sirvo la taza 1
Sirvo la taza 2
Todas servidas
```

¿Y la taza 3? `range` se para justo antes del final, y el final es `tazas`, que guarda un `3`. **Arreglo:** `for taza in range(1, tazas + 1):`.

Tres errores, tres vueltas.

## Si no usas el Python Tutor

En Python instalado en tu computadora, los errores salen con otro aspecto. Lo importante está en la última línea:

| Vuelta | Última línea del mensaje de Python |
|:------:|---|
| 1 | `SyntaxError: expected ':'` |
| 2 | `TypeError: 'str' object cannot be interpreted as an integer` |
| 3 | No hay mensaje: el programa termina, pero falta una taza |

## Fíjate

- **Que no salga nada en rojo no quiere decir que esté bien.** El tercer error solo se ve si comparas la salida con la que esperabas.
- Para llegar hasta un número que está en una caja, el final es esa caja **más uno**: `range(1, tazas + 1)`.
- Con un `0` no se sirve ninguna taza: `range(1, 1)` no da ningún número y sale directamente «Todas servidas».

## Pruébalo

Copia el **programa con errores** (no la solución) en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), escribe un `3` en **Entradas** y haz tú las tres vueltas. Si el código queda en solo lectura, pulsa **Editar** para poder cambiarlo.

---

[← Ejercicio 3](03-que-numeros-salen.md) · [Índice del episodio](README.md) · [Siguiente: Ejercicio extra →](05-extra-dos-mesas-tres-tazas.md)
