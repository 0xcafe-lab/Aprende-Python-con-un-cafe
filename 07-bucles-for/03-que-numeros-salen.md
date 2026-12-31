# Ejercicio 3 · ¿Qué números salen?

**Episodio 7B · Ejercicio 3 de 4** · Tiempo orientativo: 4 minutos

## Enunciado

Esta vez no tienes que escribir nada en la computadora. Hay dos bucles, uno detrás de otro: el A y el B. Lee el programa y apunta en un papel, **sin ejecutarlo**:

- qué números muestra cada bucle;
- qué dice la última línea.

```python
for n in range(3):
    print("A:", n)
for n in range(2, 10, 3):
    print("B:", n)
print("Al final:", n)
```

<details>
<summary>💡 Pista</summary>

El primer `range` solo tiene un número. ¿Recuerdas dónde empieza? En el segundo, ve sumando el paso, sin llegar al 10. Y la última línea muestra lo que se quedó en la caja.

</details>

## Cómo pensarlo

| Bucle | Empieza en | Paso | Números que entran | El siguiente |
|:-----:|:----------:|:----:|:------------------:|--------------|
| A: `range(3)` | `0` | 1 | 0, 1 y 2 | `3`: es el final y no entra |
| B: `range(2, 10, 3)` | `2` | 3 | 2, 5 y 8 | `11`: ya se pasa del 10 |

¿Y la última línea? En la caja `n` se queda el último número que entró: `8`.

## Solución

```python
for n in range(3):          # con un solo número, empieza en 0
    print("A:", n)
for n in range(2, 10, 3):   # de tres en tres: 2, 5 y 8
    print("B:", n)
print("Al final:", n)       # el último número que entró
```

Salida:

```text
A: 0
A: 1
A: 2
B: 2
B: 5
B: 8
Al final: 8
```

## Fíjate

- **`range(3)` da tres números, pero el 3 no sale:** empieza en cero.
- Si apuntaste un `11` al final, tiene su lógica. En un `while`, la caja acaba en el primer valor que **ya no cumple** la condición. En un `for`, se queda en el último que **sí entró**.
- Los dos bucles usan la misma caja, `n`. El segundo no sigue por donde iba el primero: empieza de nuevo, en su propio `2`.

## Pruébalo

Cuando hayas apuntado tu respuesta, copia el programa en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), pulsa **Ejecutar** y ve línea a línea con **Adelante**. No pierdas de vista la caja `n`.

---

[← Ejercicio 2](02-la-tabla-de-multiplicar.md) · [Índice del episodio](README.md) · [Siguiente: Ejercicio 4 →](04-reto-tres-errores.md)
