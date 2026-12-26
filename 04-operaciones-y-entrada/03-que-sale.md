# Ejercicio 3 · ¿Qué sale?

**Episodio 4B · Ejercicio 3 de 4** · Tiempo orientativo: 4 minutos

## Enunciado

Esta vez no tienes que escribir nada en la computadora. Lee el programa y apunta en un papel **las cuatro líneas que va a mostrar**, en orden y **sin ejecutarlo**. Ojo, que tiene trampas.

```python
a = 6
b = "6"
print(a + a)
print(b + b)
print(a / 2)
print("Total:", a * 2)
```

<details>
<summary>💡 Pista</summary>

Mira si cada caja guarda un número o un texto. Con números, el `+` suma. Con textos, el `+` pega. Y recuerda qué da siempre la barra `/`, y qué hace la coma entre dos cosas.

</details>

## Cómo pensarlo

| Línea | Qué hace | Sale |
|:-----:|----------|:----:|
| 1 | `a` guarda un 6 sin comillas: un número | — |
| 2 | `b` guarda un 6 entre comillas: un texto | — |
| 3 | Dos números con `+` se suman: seis más seis | `12` |
| 4 | Dos textos con `+` se pegan: un «6» detrás de otro | `66` |
| 5 | Seis entre dos son tres, pero la barra siempre da decimales | `3.0` |
| 6 | La coma pone un espacio entre el texto y el resultado de `a * 2` | `Total: 12` |

## Solución

```python
a = 6                    # un número
b = "6"                  # un texto

print(a + a)             # números: suma
print(b + b)             # textos: pega
print(a / 2)             # la división siempre da un float
print("Total:", a * 2)   # la coma pone el espacio
```

Salida:

```text
12
66
3.0
Total: 12
```

## Fíjate

- La misma operación, `+`, da resultados distintos **según el tipo**: `12` con números y `66` con textos.
- El `66` de la segunda línea no es el número sesenta y seis: es un texto con dos caracteres. En la salida se ven igual, así que no te fíes solo de lo que ves.
- `a / 2` da `3.0` y no `3`, aunque la división sea exacta.

## Pruébalo

Cuando hayas apuntado tu respuesta, copia el programa en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), pulsa **Ejecutar** y ve línea a línea con **Adelante**. En la pizarra, `a` sale en azul, porque es un número, y `b` en verde y con comillas, porque es un texto.

---

[← Ejercicio 2](02-pregunta-y-saluda.md) · [Índice del episodio](README.md) · [Siguiente: Ejercicio 4 →](04-reto-tres-errores.md)
