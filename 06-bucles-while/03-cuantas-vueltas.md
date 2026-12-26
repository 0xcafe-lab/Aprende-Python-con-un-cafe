# Ejercicio 3 · ¿Cuántas vueltas?

**Episodio 6B · Ejercicio 3 de 4** · Tiempo orientativo: 4 minutos

## Enunciado

Esta vez no tienes que escribir nada en la computadora. Lee el programa y apunta en un papel, **sin ejecutarlo**:

- cuántas vueltas da el bucle;
- todo lo que va a mostrar, en orden.

Ojo con la última línea.

```python
n = 1
while n < 10:
    print(n)
    n = n + 3
print("Al final:", n)
```

<details>
<summary>💡 Pista</summary>

Dibuja la caja `n` y ve vuelta a vuelta. En cada una, primero pregunta si `n` es menor que diez, después apunta lo que muestra y, por último, suma tres. Fíjate en que aquí no se suma de uno en uno.

</details>

## Cómo pensarlo

| Vuelta | ¿`n < 10`? | Muestra | `n` después de sumar 3 |
|:------:|:----------:|:-------:|:----------------------:|
| 1 | `1 < 10` → `True` | `1` | `4` |
| 2 | `4 < 10` → `True` | `4` | `7` |
| 3 | `7 < 10` → `True` | `7` | `10` |
| — | `10 < 10` → `False` | sale del bucle | `10` |

Son **tres vueltas**. La pregunta se hace cuatro veces, pero la última da `False` y ya no entra.

## Solución

```python
n = 1                    # empieza en 1
while n < 10:            # el 10 no entra: 10 no es menor que 10
    print(n)             # muestra n ANTES de sumar
    n = n + 3            # sube de tres en tres
print("Al final:", n)    # el primer valor que ya no cumple la condición
```

Salida:

```text
1
4
7
Al final: 10
```

## Fíjate

- **El `10` no sale dentro del bucle, pero sí al final.** La caja llega a `10` al terminar la tercera vuelta; en ese momento la condición da `False` y el programa sale.
- Al acabar un bucle así, la caja guarda **el primer valor que ya no cumple la condición**, no el último que se mostró.
- Con `n <= 10` habría una vuelta más: saldría también el `10` y, al final, `13`.

## Pruébalo

Cuando hayas apuntado tu respuesta, copia el programa en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), pulsa **Ejecutar** y ve línea a línea con **Adelante**. Cuenta cuántas veces sube la flecha a la línea 2.

---

[← Ejercicio 2](02-sirve-las-tazas.md) · [Índice del episodio](README.md) · [Siguiente: Ejercicio 4 →](04-reto-tres-errores.md)
