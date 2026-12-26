# Ejercicio 1 · ¿Quedan tazas?

**Episodio 5B · Ejercicio 1 de 4** · Tiempo orientativo: 3 minutos

## Enunciado

Pregunta cuántas tazas quedan en la cafetera. Si queda alguna, muestra «Sírvete un café». Si no queda ninguna, muestra «Hay que preparar más».

Así debe quedar si la respuesta es `3`:

```text
¿Cuántas tazas quedan? 3
Sírvete un café
```

Y así si la respuesta es `0`:

```text
¿Cuántas tazas quedan? 0
Hay que preparar más
```

<details>
<summary>💡 Pista</summary>

La respuesta llega como texto, así que conviértela con `int`. Que quede alguna es que haya **más de cero**. Y no olvides los dos puntos ni la sangría.

</details>

## Cómo pensarlo

1. **La pregunta.** La respuesta va a la caja `quedan`, ya convertida en número.
2. **La condición.** ¿`quedan` es mayor que cero?
   - `True` → «Sírvete un café».
   - `False` → no queda ninguna: «Hay que preparar más».

Un camino o el otro, nunca los dos.

## Solución

```python
# Preguntamos y convertimos la respuesta en un número entero.
quedan = int(input("¿Cuántas tazas quedan? "))

# ¿Queda alguna? Que quede alguna es que haya más de cero.
if quedan > 0:
    # Con sangría: solo se ejecuta si la condición es True.
    print("Sírvete un café")
else:
    # El otro camino: solo si la condición es False.
    print("Hay que preparar más")
```

Salida con `3`:

```text
¿Cuántas tazas quedan? 3
Sírvete un café
```

Salida con `0`:

```text
¿Cuántas tazas quedan? 0
Hay que preparar más
```

## Fíjate

- El `if` y el `else` acaban en **dos puntos**, y lo que va dentro de cada uno lleva **cuatro espacios** delante.
- El `else` no lleva condición: es «en cualquier otro caso».
- También funciona al revés: `if quedan == 0:` con «Hay que preparar más» dentro, y «Sírvete un café» en el `else`.

## Pruébalo

Copia la solución en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), escribe un `3` en **Entradas** y ve línea a línea con **Ejecutar** y **Adelante**. Después cambia el `3` por un `0` y vuelve a ejecutar: verás que la flecha se salta el primer `print`.

---

[← Volver al índice del episodio](README.md) · [Siguiente: Ejercicio 2 →](02-la-clave-del-wifi.md)
