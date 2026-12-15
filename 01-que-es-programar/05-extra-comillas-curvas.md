# Ejercicio extra · El misterio de las comillas

**Episodio 1B · Ejercicio extra (opcional)** · Tiempo orientativo: 5 minutos

## Enunciado

Alguien copió este programa de un documento de texto. Parece idéntico al del episodio 1, pero da error. ¿Qué le pasa?

```python
print(“Hola, mundo”)
```

<details>
<summary>💡 Pista</summary>

Compara estas comillas con las que escribes tú en el editor. Míralas muy de cerca.

</details>

## Solución

Al ejecutarlo, el error sale enseguida:

```text
✕ Error de sintaxis en la línea 1: hay un carácter que Python no entiende
Revisa la línea marcada y la de justo antes.
```

**El culpable son las comillas.** Los procesadores de texto y algunas aplicaciones de mensajes cambian las comillas rectas por comillas curvas, porque quedan más bonitas. Pero Python solo entiende las rectas, las del teclado.

| Comillas | Aspecto | ¿Las entiende Python? |
|---|---|---|
| Curvas | `“ ”` | ❌ No |
| Rectas dobles | `" "` | ✅ Sí |
| Rectas simples | `' '` | ✅ Sí |

Arreglo: borrar las comillas curvas y escribir las rectas.

```python
print("Hola, mundo")
```

Salida:

```text
Hola, mundo
```

Y un dato más: las comillas simples también valen. Funciona igual:

```python
print('Hola, mundo')
```

Salida:

```text
Hola, mundo
```

Lo que no se puede es mezclarlas: si abres con unas, cierra con las mismas.

## Si no usas el Python Tutor

En otros editores, o en Python instalado en tu computadora, la última línea del mensaje dice:

```text
SyntaxError: invalid character '“' (U+201C)
```

Es decir, «carácter no válido», y te dice cuál es: la comilla curva de apertura.

## Para que no te pase

- Escribe el código en el editor, no en un procesador de texto.
- Si copias código de un documento o de un mensaje, revisa las comillas antes de ejecutarlo.

## Pruébalo

Copia el programa con las comillas curvas en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), ejecútalo y mira el error. Después pulsa **Editar**, cambia las comillas y vuelve a ejecutarlo.

---

[← Ejercicio anterior: El reto](04-reto-tres-errores.md) · [Volver al episodio](README.md)
