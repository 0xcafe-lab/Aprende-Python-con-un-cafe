# Ejercicio 3 · Un café de más

**Episodio 11B · Ejercicio 3 de 4** · Tiempo orientativo: 6 minutos

## Enunciado

Este programa recorre los pedidos. Si es un café, avisa: «Marchando». Y al final dice cuántos cafés van. Hay dos cafés y un té, así que debería decir 2, pero dice 3. Y nada en rojo.

```python
cafes = 0
for pedido in ["café", "té", "café"]:
    if pedido == "café":
        print("Marchando")
    cafes = cafes + 1
print("Cafés:", cafes)
```

Coloca un **`print` espía** dentro del bucle, que te enseñe el pedido y la cuenta en cada vuelta. Busca la primera vuelta que no cuadra y arregla el fallo.

Así debe quedar, ya sin el espía:

```text
Marchando
Marchando
Cafés: 2
```

<details>
<summary>💡 Pista</summary>

Pon el espía al final del bucle, **a la altura del `if`**, para que hable en todas las vueltas. Y antes de ejecutar, apunta en un papel lo que esperas en cada una. Café, té, café: ¿cuánto debería valer la cuenta?

</details>

## Cómo pensarlo

Primero, haz tú la cuenta. Después, coloca el espía:

```python
cafes = 0
for pedido in ["café", "té", "café"]:
    if pedido == "café":
        print("Marchando")
    cafes = cafes + 1
    print("espía", pedido, cafes)
print("Cafés:", cafes)
```

Salida con el espía:

```text
Marchando
espía café 1
espía té 2
Marchando
espía café 3
Cafés: 3
```

Y ahora compara, de arriba abajo, hasta la primera fila que no cuadra:

| Vuelta | Llega | Espero | Sale | ¿Cuadra? |
|:------:|-------|:------:|:----:|:--------:|
| 1 | café | `1` | `1` | Sí |
| 2 | té | `1` | `2` | **No** |
| 3 | café | `2` | `3` | No |

El fallo está ahí, entre el último paso bueno y el primero malo: **el té también ha sumado**. La línea 5 está a la altura del `if`, y no dentro, así que se hace siempre.

## Solución

```python
cafes = 0
for pedido in ["café", "té", "café"]:
    if pedido == "café":
        print("Marchando")
        # Dentro del if, con ocho espacios: solo suma con un café.
        cafes = cafes + 1
print("Cafés:", cafes)
```

Salida:

```text
Marchando
Marchando
Cafés: 2
```

## Fíjate

- **Haz tú la cuenta antes de ejecutar.** Sin saber lo que esperas, no puedes ver qué está mal.
- **Un buen espía se coloca donde pasa todo el mundo.** Si lo pones dentro del `if`, no ve el té, que es justo la vuelta que falla.
- Cuatro espacios cambian el resultado, y Python no avisa: para él, las dos versiones son correctas.
- Cuando el programa funcione, borra el espía.

## Pruébalo

Copia el programa con el fallo en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), añade el espía y pulsa **Ejecutar** y luego **Final**. Arregla la línea 5 sin quitar el espía y comprueba que ahora dice 1, 1 y 2. Después bórralo y ejecuta por última vez.

---

[← Ejercicio 2](02-la-linea-inocente.md) · [Índice del episodio](README.md) · [Siguiente: Ejercicio 4 →](04-reto-un-fallo-de-cada-clase.md)
