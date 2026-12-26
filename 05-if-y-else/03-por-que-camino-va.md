# Ejercicio 3 · ¿Por qué camino va?

**Episodio 5B · Ejercicio 3 de 4** · Tiempo orientativo: 4 minutos

## Enunciado

Esta vez no tienes que escribir nada en la computadora. Lee el programa y apunta en un papel, **sin ejecutarlo**:

- qué mostrará si en Entradas hay un `4`;
- qué mostrará si hay un `5`.

Ojo, que tiene trampas.

```python
tazas = int(input("¿Cuántas tazas? "))
if tazas > 4:
    print("Cafetera grande")
elif tazas >= 2:
    print("Cafetera mediana")
else:
    print("Cafetera pequeña")
print("¡A preparar!")
```

<details>
<summary>💡 Pista</summary>

«Mayor que cuatro» **no** incluye el cuatro; «mayor o igual que dos» **sí** incluye el dos. Y Python mira las condiciones en orden: en cuanto una da `True`, ya no pregunta las demás.

</details>

## Cómo pensarlo

Con un `4`:

| Línea | Pregunta | Respuesta | Qué pasa |
|:-----:|----------|:---------:|----------|
| 2 | ¿4 es mayor que 4? | `False` | Son iguales, así que no. Se salta la línea 3 |
| 4 | ¿4 es mayor o igual que 2? | `True` | Sale «Cafetera mediana» |
| 6 | — | — | El `else` ni se mira |
| 8 | — | — | No lleva sangría: sale siempre |

Con un `5`:

| Línea | Pregunta | Respuesta | Qué pasa |
|:-----:|----------|:---------:|----------|
| 2 | ¿5 es mayor que 4? | `True` | Sale «Cafetera grande» |
| 4 | — | — | 5 también es mayor o igual que 2, pero Python **ya no lo pregunta** |
| 8 | — | — | No lleva sangría: sale siempre |

## Solución

```python
tazas = int(input("¿Cuántas tazas? "))

if tazas > 4:                    # 5 o más (el 4 no entra)
    print("Cafetera grande")
elif tazas >= 2:                 # solo se pregunta si lo de arriba dio False
    print("Cafetera mediana")
else:                            # todo lo demás: 1, 0...
    print("Cafetera pequeña")

print("¡A preparar!")            # sin sangría: siempre
```

Salida con `4`:

```text
¿Cuántas tazas? 4
Cafetera mediana
¡A preparar!
```

Salida con `5`:

```text
¿Cuántas tazas? 5
Cafetera grande
¡A preparar!
```

## Fíjate

- **El borde.** Si fallaste el `4`, es por el signo: `>` no incluye el número y `>=` sí. Cuando dudes, prueba siempre con el número justo del borde.
- **El orden importa.** Python se queda con la primera condición que da `True`. Si pusieras `tazas >= 2` arriba del todo, con un `5` saldría «Cafetera mediana» y la grande no saldría nunca.
- De los tres caminos solo se recorre uno.

## Pruébalo

Cuando hayas apuntado tus respuestas, copia el programa del enunciado en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), escribe un `4` en **Entradas** y ve línea a línea con **Ejecutar** y **Adelante**. Después cambia el `4` por un `5`: verás que la flecha salta de la línea 3 a la 8.

---

[← Ejercicio 2](02-la-clave-del-wifi.md) · [Índice del episodio](README.md) · [Siguiente: Ejercicio 4 →](04-reto-tres-errores.md)
