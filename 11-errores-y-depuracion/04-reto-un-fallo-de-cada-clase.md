# Ejercicio 4 · Reto: un fallo de cada clase

**Episodio 11B · Ejercicio 4 de 4 · reto** · Tiempo orientativo: 8 minutos

## Enunciado

Han pedido dos cafés, a 2 cada uno, y un pan, que cuesta 1. El programa debería decir `Total: 5`, pero tiene **tres fallos, uno de cada clase**: el primero no le deja arrancar, el segundo lo para a medias y el tercero hace que salga mal, sin avisar. Arréglalos de uno en uno, y ejecuta después de cada cambio.

```python
precios = {"café": 2, "pan": "1"}
total = 1
for pedido in ["café", "café", "pan"]:
    total = total + precios[pedido]
print("Total:", total
```

Así debe quedar:

```text
Total: 5
```

<details>
<summary>💡 Pista</summary>

Una pista para cada fallo. En el primero, cuenta los paréntesis: los que se abren y los que se cierran. En el segundo, ya has leído ese mensaje hoy, en el ejercicio 1. En el tercero, haz tú la cuenta y sigue la caja `total` **desde el principio del todo**.

</details>

## Cómo pensarlo

No intentes verlo todo de golpe. Ejecutas, y te haces una pregunta: **¿hay mensaje?**

- **Si lo hay,** lee qué, dónde y detalle, y busca dónde empezó.
- **Si no lo hay,** compara lo que esperas con lo que sale.

En los dos casos, cambia **una sola cosa** y vuelve a ejecutar. Los fallos aparecen en orden: mientras el programa no arranque, los otros dos ni se ven.

## Solución

```python
# El precio del pan, sin comillas: es un número.
precios = {"café": 2, "pan": 1}

# Antes del primer pedido todavía no se debe nada.
total = 0

for pedido in ["café", "café", "pan"]:
    total = total + precios[pedido]

# El paréntesis que se abre se cierra.
print("Total:", total)
```

Salida:

```text
Total: 5
```

### Cómo se llega hasta ahí, vuelta a vuelta

#### Vuelta 1 · No arranca (línea 5)

En el Python Tutor de 0xCAFE aparece, sin dar ni un paso:

```text
✕ Error de sintaxis en la línea 5: '(' abierto y sin cerrar
Revisa la línea marcada y la de justo antes.
```

Está en la última línea y, aun así, no se ha ejecutado ni la primera: Python lee el programa entero antes de empezar. **Arreglo:** `print("Total:", total)`.

#### Vuelta 2 · Se para a medias (salta en la línea 4, nace en la 1)

```text
✕ TypeError en la línea 4: unsupported operand type(s) for +: 'int' and 'str'
Estás mezclando tipos que no encajan, como sumar un número y un texto.
```

Es el mensaje A del ejercicio 1: un número más un texto. Pero la línea 4 solo suma, y está bien escrita. Mira las cajas: `total` guarda un número y `pedido` dice `"pan"`. ¿Y cuánto cuesta el pan en la carta? `"1"`, entre comillas. Los cafés han pasado sin problema porque su precio sí es un número. **Arreglo**, en la línea 1: `precios = {"café": 2, "pan": 1}`.

#### Vuelta 3 · Sale mal (línea 2)

No sale nada en rojo:

```text
Total: 6
```

Pero esperabas `5`. Sigue la caja `total` desde el principio:

| Momento | Espero | Sale |
|---------|:------:|:----:|
| Antes del primer pedido | `0` | `1` |
| Después del primer café | `2` | `3` |
| Después del segundo café | `4` | `5` |
| Después del pan | `5` | `6` |

La primera fila ya está mal, y todavía no se ha cobrado nada. Así que el bucle es inocente: la culpa es de la línea 2. **Arreglo:** `total = 0`.

Tres fallos, tres vueltas.

## Si no usas el Python Tutor

En Python instalado en tu computadora, los errores salen con otro aspecto. Lo importante está en la última línea:

| Vuelta | Última línea del mensaje de Python |
|:------:|---|
| 1 | `SyntaxError: '(' was never closed` |
| 2 | `TypeError: unsupported operand type(s) for +: 'int' and 'str'` |
| 3 | No hay mensaje: el programa termina, pero sale `Total: 6` |

## Fíjate

- **El último fallo solo se ve si antes has hecho tú la cuenta.** `Total: 6` parece una respuesta tan buena como cualquier otra.
- **Una sola cosa cada vez.** Si cambias tres a la vez y algo empeora, no sabrás cuál ha sido.
- Otra vez, la línea marcada era inocente: el `TypeError` saltó en la 4, pero nació en la 1.

## Pruébalo

Copia el **programa con errores** (no la solución) en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/) y haz tú las tres vueltas. En la tercera, pulsa **Inicio** y avanza con **Adelante**, mirando solo la caja `total`. Si el código queda en solo lectura, pulsa **Editar** para poder cambiarlo.

---

[← Ejercicio 3](03-un-cafe-de-mas.md) · [Índice del episodio](README.md) · [Siguiente: Ejercicio extra →](05-extra-la-cuenta-a-prueba-de-todo.md)
