# Ejercicio 2 · Dos cajas

**Episodio 2B · Ejercicio 2 de 4** · Tiempo orientativo: 3 minutos

## Enunciado

Guarda tu nombre y tu café favorito, cada uno en su caja, y muestra los dos.

Esta vez **elige tú las etiquetas**: que cuenten qué hay dentro y que no lleven espacios.

Así debe quedar (con tus datos en lugar de estos):

```text
Ana
con leche
```

<details>
<summary>💡 Pista</summary>

Dos cajas son dos líneas para guardar y dos para mostrar. Y si quieres una etiqueta de dos palabras, como «café favorito», únelas con un guion bajo: `_`.

</details>

## Cómo pensarlo

1. **Dos cajas**, cada una con su etiqueta. Las reglas son las del episodio:
   - sin espacios (si son dos palabras, se unen con `_`);
   - sin empezar por un número;
   - que cuenten qué hay dentro.
2. **Un `print` para cada caja**, en el orden en que quieras verlas.

## Solución

```python
# Primera caja: el nombre. Es un texto, así que va entre comillas.
nombre = "Ana"

# Segunda caja: la etiqueta son dos palabras, unidas con un guion bajo.
cafe_favorito = "con leche"

# Un print para cada caja, con la etiqueta sin comillas.
print(nombre)
print(cafe_favorito)
```

Salida:

```text
Ana
con leche
```

Cambia los textos por los tuyos. Las etiquetas también puedes cambiarlas (`bebida`, `mi_nombre`…), siempre que cumplan las reglas y las escribas igual en todas las líneas.

## Fíjate

- `cafe favorito` (con espacio) no vale como etiqueta; `cafe_favorito` sí. Python no sabría dónde acaba la etiqueta.
- Si te sale un **error de nombre** (`NameError`), comprueba que cada etiqueta está escrita **igual en todas las líneas**, mayúsculas incluidas. Por ejemplo, este programa falla en la línea 4 porque `cafe_Favorito` no es `cafe_favorito`:

  ```python
  nombre = "Ana"
  cafe_favorito = "con leche"
  print(nombre)
  print(cafe_Favorito)
  ```

  En el Python Tutor de 0xCAFE se ve así: `✕ NameError en la línea 4: name 'cafe_Favorito' is not defined`. En tu computadora, con Python 3.13, el final del mensaje es:

  ```text
  NameError: name 'cafe_Favorito' is not defined. Did you mean: 'cafe_favorito'?
  ```

  Según tu versión de Python, la sugerencia «Did you mean» puede no aparecer.
- Las etiquetas del ejemplo no llevan tilde (`cafe`, no `café`). Es una costumbre práctica: así no tienes que acordarte de escribirla igual en todas las líneas.

## Pruébalo

Copia la solución en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), pulsa **Ejecutar** y luego **Final**. En la pizarra verás las dos variables, una por cada caja. Si quieres cambiar algo, pulsa **Editar**.

---

[← Ejercicio 1](01-tu-nombre-en-una-caja.md) · [Índice del episodio](README.md) · [Siguiente: Ejercicio 3 →](03-que-sale.md)
