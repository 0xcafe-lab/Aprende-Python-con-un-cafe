# Ejercicio extra · Par o impar

**Episodio 5B · Ejercicio extra · opcional** · Tiempo orientativo: 4 minutos

## Enunciado

Para quien quiera más. Tienes galletas para acompañar dos cafés. Pregunta cuántas hay y di si **se reparten a medias** o si **sobra una**.

Para esto te hace falta un signo nuevo, el de porcentaje: `%`. En Python da **el resto de una división**.

Así debe quedar con `7` galletas:

```text
¿Cuántas galletas hay? 7
Sobra una
```

Y así con `8`:

```text
¿Cuántas galletas hay? 8
Se reparten a medias
```

<details>
<summary>💡 Pista</summary>

Siete entre dos da tres, y sobra uno. Ese uno es el resto, y en Python se escribe `7 % 2`. Si el resto de dividir entre dos es cero, no sobra ninguna.

</details>

## Cómo pensarlo

Mira qué sobra al repartir entre dos:

| Galletas | Para cada café | Sobran | En Python |
|:--------:|:--------------:|:------:|:---------:|
| 6 | 3 | 0 | `6 % 2` da `0` |
| 7 | 3 | 1 | `7 % 2` da `1` |
| 8 | 4 | 0 | `8 % 2` da `0` |

Así que la pregunta es: **¿el resto de dividir entre dos es igual a cero?**

- `True` → se reparten a medias.
- `False` → sobra una.

## Solución

```python
galletas = int(input("¿Cuántas galletas hay? "))

# galletas % 2 es lo que sobra al repartirlas entre dos.
if galletas % 2 == 0:
    print("Se reparten a medias")
else:
    print("Sobra una")
```

Salida con `7`:

```text
¿Cuántas galletas hay? 7
Sobra una
```

Salida con `8`:

```text
¿Cuántas galletas hay? 8
Se reparten a medias
```

## Fíjate

- A los números que se reparten entre dos sin que sobre nada se les llama **pares**. A los demás, **impares**.
- En Python, `%` no calcula porcentajes. Solo comparte el signo.
- Sirve con cualquier número, no solo con el dos: `10 % 3` da `1`, porque al repartir diez entre tres sobra uno.

## Pruébalo

Copia la solución en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), escribe un `7` en **Entradas** y pulsa **Ejecutar** y luego **Final**. Después prueba con `8`, con `1` y con `0`. ¿Te esperabas lo que sale con el cero?

---

[← Ejercicio 4](04-reto-tres-errores.md) · [Índice del episodio](README.md)
