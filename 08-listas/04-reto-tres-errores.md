# Ejercicio 4 · Reto: tres errores

**Episodio 8B · Ejercicio 4 de 4 · reto** · Tiempo orientativo: 6 minutos

## Enunciado

Este programa debería añadir agua a los pedidos, decir cuál es el último y servir los cuatro, uno en cada línea. Tiene **tres errores**. Cópialo, ejecútalo y arréglalo hasta que salga lo que ves aquí.

```python
pedidos = ["café", "tostada", "té"
pedidos.append("agua")
print("El último:", pedidos[4])
for pedido in pedidos:
    print("Sirvo:", pedidos)
```

Así debe quedar:

```text
El último: agua
Sirvo: café
Sirvo: tostada
Sirvo: té
Sirvo: agua
```

<details>
<summary>💡 Pista</summary>

El primer error sale nada más pulsar Ejecutar. El segundo, con el programa ya en marcha. Y el tercero no sale en rojo: **lee qué se sirve en cada línea**.

</details>

## Cómo pensarlo

El círculo es el de siempre: **ejecutar → leer el mensaje → arreglar → volver a ejecutar**.

Y cuando hay listas, mira tres sitios:

1. **Los corchetes.** Si uno se abre, tiene que cerrarse.
2. **Las posiciones.** La última es una menos que la longitud.
3. **Los nombres.** ¿Quieres la lista entera o solo la nota de esta vuelta?

## Solución

```python
# El corchete que se abre se cierra.
pedidos = ["café", "tostada", "té"]
pedidos.append("agua")

# -1 es siempre la última, aunque la lista crezca.
print("El último:", pedidos[-1])

# pedidos es toda la tira; pedido, la nota que toca.
for pedido in pedidos:
    print("Sirvo:", pedido)
```

Salida:

```text
El último: agua
Sirvo: café
Sirvo: tostada
Sirvo: té
Sirvo: agua
```

### Cómo se llega hasta ahí, vuelta a vuelta

#### Vuelta 1 · El corchete (línea 1)

En el Python Tutor de 0xCAFE aparece, sin dar ni un paso:

```text
✕ Error de sintaxis en la línea 1: '[' abierto y sin cerrar
Revisa la línea marcada y la de justo antes.
```

Hay un corchete que se abre y no se cierra. **Arreglo:** `pedidos = ["café", "tostada", "té"]`.

#### Vuelta 2 · Una posición de más (línea 3)

Ahora el programa arranca y añade el agua, pero se para:

```text
✕ IndexError en la línea 3: list index out of range
Pides una posición que la lista no tiene. Recuerda: se empieza a contar en 0.
```

Mira la pizarra: hay cuatro notas, y la última es la `3`. La posición `4` no existe. **Arreglo:** `print("El último:", pedidos[-1])`. También vale `pedidos[3]`, pero `-1` sigue siendo la última aunque la lista crezca.

#### Vuelta 3 · La lista entera (línea 5)

No sale nada en rojo y la primera línea está bien. Pero mira lo que se sirve:

```text
El último: agua
Sirvo: ['café', 'tostada', 'té', 'agua']
Sirvo: ['café', 'tostada', 'té', 'agua']
Sirvo: ['café', 'tostada', 'té', 'agua']
Sirvo: ['café', 'tostada', 'té', 'agua']
```

El bucle da sus cuatro vueltas; lo que falla es lo que muestra. `pedidos` es toda la tira; `pedido`, la nota que toca. Sobra una «s». **Arreglo:** `print("Sirvo:", pedido)`.

Tres errores, tres vueltas.

## Si no usas el Python Tutor

En Python instalado en tu computadora, los errores salen con otro aspecto. Lo importante está en la última línea:

| Vuelta | Última línea del mensaje de Python |
|:------:|---|
| 1 | `SyntaxError: '[' was never closed` |
| 2 | `IndexError: list index out of range` |
| 3 | No hay mensaje: el programa termina, pero sirve la lista entera cuatro veces |

## Fíjate

- **La longitud no es una posición.** Con cuatro valores, las posiciones van de la `0` a la `3`.
- Una sola letra cambia el programa: `pedidos` y `pedido` son dos cajas distintas. Como existen las dos, Python no avisa.
- El agua sale la última porque `append` siempre añade al final.

## Pruébalo

Copia el **programa con errores** (no la solución) en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/) y haz tú las tres vueltas. Si el código queda en solo lectura, pulsa **Editar** para poder cambiarlo.

---

[← Ejercicio 3](03-que-queda-en-la-lista.md) · [Índice del episodio](README.md) · [Siguiente: Ejercicio extra →](05-extra-tacha-lo-que-sirves.md)
