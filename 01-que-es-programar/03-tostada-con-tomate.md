# Ejercicio 3 · Tostada con tomate

**Episodio 1B · Ejercicio 3 de 4** · Tiempo orientativo: 3 minutos

## Enunciado

Escribe los cinco pasos de la receta de una tostada con tomate, cada uno en su línea, numerados y en el orden correcto.

<details>
<summary>💡 Pista</summary>

Antes de escribir código, escribe la receta en papel, paso a paso. Después, cada paso será un `print`.

</details>

## Cómo pensarlo

Aquí el trabajo importante va **antes** del código: pensar la receta. Recuerda las tres reglas de un buen algoritmo:

1. **Pasos claros.**
2. **En un orden que tenga sentido.**
3. **Con un final.**

Si la receta está bien pensada, el programa casi se escribe solo: un `print` por cada paso.

## Solución

```python
# Un print por paso. Python los ejecuta de arriba abajo,
# en el mismo orden en que están escritos.
print("1. Corta una rebanada de pan")
print("2. Tuéstala")
print("3. Pica un tomate")
print("4. Ponlo sobre el pan")
print("5. Añade aceite y sal")
```

Salida:

```text
1. Corta una rebanada de pan
2. Tuéstala
3. Pica un tomate
4. Ponlo sobre el pan
5. Añade aceite y sal
```

Tu receta puede tener otras palabras: lo importante es que los pasos sean claros, estén en orden y terminen.

## Fíjate

Si cambias dos líneas de sitio, Python obedece igual y la receta sale desordenada. Por ejemplo, con los pasos 2 y 4 cambiados:

```text
1. Corta una rebanada de pan
4. Ponlo sobre el pan
3. Pica un tomate
2. Tuéstala
5. Añade aceite y sal
```

Python no sabe de cocina: hace exactamente lo que dice el programa, en el orden en que está escrito.

## Un detalle más (opcional): la línea en blanco

Añade un título arriba y, entre el título y los pasos, un `print` con los paréntesis vacíos. Si no le das nada que mostrar, Python deja una línea en blanco.

```python
print("Tostada con tomate")
print()  # sin nada dentro: deja una línea en blanco
print("1. Corta una rebanada de pan")
print("2. Tuéstala")
print("3. Pica un tomate")
print("4. Ponlo sobre el pan")
print("5. Añade aceite y sal")
```

Salida:

```text
Tostada con tomate

1. Corta una rebanada de pan
2. Tuéstala
3. Pica un tomate
4. Ponlo sobre el pan
5. Añade aceite y sal
```

## Pruébalo

Copia la solución en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/) y pulsa **Ejecutar**. Con **Adelante** puedes ir paso a paso y ver cómo Python ejecuta las líneas una a una, de arriba abajo.

---

[← Ejercicio anterior: Una taza de café](02-taza-de-cafe.md) · [Ejercicio siguiente: El reto →](04-reto-tres-errores.md) · [Volver al episodio](README.md)
