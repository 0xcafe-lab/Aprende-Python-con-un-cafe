# Ejercicio 1 · La cuenta del café

**Episodio 4B · Ejercicio 1 de 4** · Tiempo orientativo: 3 minutos

## Enunciado

Crea una variable `tazas` con un `3` y otra, `precio`, con `1.5`. Calcula en una tercera, `total`, lo que cuestan, y muéstralo con la palabra «Total:» delante.

Así debe quedar:

```text
Total: 4.5
```

<details>
<summary>💡 Pista</summary>

El total es tazas por precio, con el asterisco: `*`. Y para mostrar un texto y una caja en la misma línea, sepáralos con una **coma** dentro del `print`.

</details>

## Cómo pensarlo

Son tres cajas:

1. En `tazas` va un `3`.
2. En `precio` va un `1.5`.
3. En `total` **no escribimos el resultado**: dejamos que Python lo calcule. Abre `tazas`, abre `precio`, multiplica y guarda lo que sale.

Al final, `print` muestra el texto «Total:» y la caja `total`.

## Solución

```python
# Los datos de la cuenta.
tazas = 3
precio = 1.5

# Python abre las dos cajas, multiplica y guarda el resultado.
total = tazas * precio

# La coma separa el texto y la caja, y pone un espacio entre los dos.
print("Total:", total)
```

Salida:

```text
Total: 4.5
```

## Fíjate

- Si cambias `tazas = 3` por `tazas = 5` y ejecutas otra vez, el total se actualiza solo. Por eso conviene calcularlo y no escribir `total = 4.5`.
- El espacio que sale detrás de «Total:» lo pone la coma. No hace falta escribirlo dentro de las comillas.
- La multiplicación se escribe con `*`. Con una `x` (`tazas x precio`) sale un error de sintaxis.

## Pruébalo

Copia la solución en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), pulsa **Ejecutar** y luego **Final**. En la pizarra verás las tres cajas. Pulsa **Editar** y prueba con tus tazas y tu precio.

---

[← Volver al índice del episodio](README.md) · [Siguiente: Ejercicio 2 →](02-pregunta-y-saluda.md)
