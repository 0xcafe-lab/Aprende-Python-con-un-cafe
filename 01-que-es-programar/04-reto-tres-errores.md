# Ejercicio 4 · El reto: tres errores

**Episodio 1B · Ejercicio 4 de 4 · reto** · Tiempo orientativo: 5 minutos

## Enunciado

Este programa no funciona. Tiene tres errores, de los tres tipos que se vieron en el episodio 1. Cópialo, ejecútalo y arréglalo hasta que se muestre la receta entera.

```python
print("Receta del café")
Print("1. Calienta el agua")
print(Disfruta)
print("Fin"
```

Así debe quedar la salida:

```text
Receta del café
1. Calienta el agua
Disfruta
Fin
```

<details>
<summary>💡 Pista</summary>

Python te enseña los errores de uno en uno. Arregla el primero, vuelve a ejecutar y mira cuál sale después. Y fíjate en qué tipo de error es y en qué línea está.

</details>

## Cómo pensarlo

Arreglar un programa es un círculo muy sencillo:

1. **Ejecutas.**
2. **¿Hay un error?** Lees el mensaje: qué tipo de error es y en qué línea está.
3. **Lo arreglas.**
4. **Vuelves a ejecutar.**

Cuando ya no hay errores, has terminado. No significa que lo estés haciendo mal: es lo que hacen todos los programadores, todos los días.

## Solución, vuelta a vuelta

### Primera vuelta: el paréntesis (línea 4)

Pulsas **Ejecutar** y el error sale enseguida, sin dar ni un paso:

```text
✕ Error de sintaxis en la línea 4: '(' abierto y sin cerrar
Revisa la línea marcada y la de justo antes.
```

Ni siquiera sale «Receta del café». Con un **error de sintaxis**, Python se niega a empezar el programa: lo revisa entero antes de ejecutar nada. Por eso este error sale el primero, aunque esté en la última línea.

Arreglo: cerrar el paréntesis → `print("Fin")`.

### Segunda vuelta: la mayúscula (línea 2)

Ahora la primera línea sí funciona, pero la segunda falla:

```text
Receta del café
✕ NameError en la línea 2: name 'Print' is not defined
Usas un nombre que no existe todavía. ¿Está bien escrito? ¿Le has dado valor antes?
```

Es un **error de nombre**, y la pista da la clave: «¿Está bien escrito?». Para Python, `Print` y `print` son nombres distintos, y solo existe `print`, en minúscula.

Arreglo: `Print` → `print`.

### Tercera vuelta: las comillas (línea 3)

Ya salen dos líneas, y falla la tercera:

```text
Receta del café
1. Calienta el agua
✕ NameError en la línea 3: name 'Disfruta' is not defined
Usas un nombre que no existe todavía. ¿Está bien escrito? ¿Le has dado valor antes?
```

`Disfruta` no lleva comillas, así que Python no lo toma como un texto: busca algo que se llame `Disfruta`, y no existe. (Qué es exactamente un nombre en Python lo verás en el episodio 2, el de las variables).

Arreglo: poner las comillas → `print("Disfruta")`.

### El programa arreglado

```python
print("Receta del café")
print("1. Calienta el agua")  # print en minúscula
print("Disfruta")             # el texto, entre comillas
print("Fin")                  # el paréntesis, cerrado
```

Salida:

```text
Receta del café
1. Calienta el agua
Disfruta
Fin
```

Tres errores, tres vueltas del círculo.

## Si no usas el Python Tutor

En otros editores, o en Python instalado en tu computadora, los errores salen con otro aspecto: un bloque que empieza por `Traceback` (o por `File`, en el de sintaxis). Dicen lo mismo, y lo importante está en la última línea:

| Vuelta | Última línea del mensaje de Python |
|---|---|
| 1 | `SyntaxError: '(' was never closed` |
| 2 | `NameError: name 'Print' is not defined. Did you mean: 'print'?` |
| 3 | `NameError: name 'Disfruta' is not defined` |

## Pruébalo

Copia el programa con errores en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/) y haz tú las tres vueltas. Recuerda: después de ejecutar, pulsa **Editar** para poder cambiar el código.

---

[← Ejercicio anterior: Tostada con tomate](03-tostada-con-tomate.md) · [Ejercicio extra: El misterio de las comillas →](05-extra-comillas-curvas.md) · [Volver al episodio](README.md)
