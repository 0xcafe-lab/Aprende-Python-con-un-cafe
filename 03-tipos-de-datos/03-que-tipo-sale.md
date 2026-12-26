# Ejercicio 3 · ¿Qué tipo sale?

**Episodio 3B · Ejercicio 3 de 4** · Tiempo orientativo: 4 minutos

## Enunciado

Esta vez no tienes que escribir nada en la computadora. Lee el programa y apunta en un papel **los cuatro tipos que va a mostrar**, en orden y **sin ejecutarlo**. Ojo, que tiene trampas.

```python
tazas = "3"
precio = 2.0
abierto = "False"
copia = tazas
tazas = 3
print(type(tazas))
print(type(copia))
print(type(precio))
print(type(abierto))
```

<details>
<summary>💡 Pista</summary>

Dibuja una caja por etiqueta y, debajo de cada valor, escribe su tipo. Si una caja cambia, el tipo puede cambiar con ella. Y recuerda: **las comillas mandan**, aunque dentro haya un número.

</details>

## Cómo pensarlo

Sigue el programa una línea cada vez y apunta qué hay en cada caja después de ejecutarla:

| Línea | Qué hace | `tazas` | `precio` | `abierto` | `copia` |
|:-----:|----------|:-------:|:--------:|:---------:|:-------:|
| 1 | Guarda un 3 **entre comillas**: es un texto | `"3"` | — | — | — |
| 2 | Lleva punto: es un decimal, aunque detrás solo haya un cero | `"3"` | `2.0` | — | — |
| 3 | Parece verdadero o falso, pero va entre comillas: es un texto | `"3"` | `2.0` | `"False"` | — |
| 4 | Copia lo que hay en `tazas`: el texto «3» | `"3"` | `2.0` | `"False"` | `"3"` |
| 5 | `tazas` pasa a guardar un 3 **sin comillas**: un entero | `3` | `2.0` | `"False"` | `"3"` |

Las líneas 6 a 9 no cambian nada: solo preguntan el tipo de cada caja y lo muestran.

## Solución

```python
tazas = "3"             # con comillas: un texto
precio = 2.0            # con punto: un decimal
abierto = "False"       # con comillas: un texto
copia = tazas           # copia el texto «3»
tazas = 3               # ahora tazas guarda un entero; copia no se mueve

print(type(tazas))      # el 3 sin comillas: int
print(type(copia))      # el "3" de antes: str
print(type(precio))     # el punto manda: float
print(type(abierto))    # las comillas mandan: str
```

Salida:

```text
<class 'int'>
<class 'str'>
<class 'float'>
<class 'str'>
```

## Fíjate

- **El tipo va con el valor, no con la etiqueta.** `tazas` empieza guardando un texto y acaba guardando un número: la misma caja puede cambiar de tipo.
- **La copia no se mueve.** `copia` se quedó con el texto que había en `tazas` en la línea 4.
- **`2.0` es un `float`**, aunque valga lo mismo que `2`. El punto decide.
- **`"False"` es un texto**, igual que `"café"`. Para que sea verdadero o falso tiene que ir sin comillas.

## Pruébalo

Cuando hayas apuntado tu respuesta, copia el programa en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), pulsa **Ejecutar** y ve línea a línea con **Adelante**. El color de cada valor en la pizarra también te da la pista: los textos salen en verde y los números en azul.

---

[← Ejercicio 2](02-preguntale-a-python.md) · [Índice del episodio](README.md) · [Siguiente: Ejercicio 4 →](04-reto-tres-errores.md)
