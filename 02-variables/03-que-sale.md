# Ejercicio 3 · ¿Qué sale?

**Episodio 2B · Ejercicio 3 de 4** · Tiempo orientativo: 3 minutos

## Enunciado

Esta vez no tienes que escribir el programa, sino **adivinar qué mostrará**. Léelo línea a línea y apunta en un papel lo que crees que saldrá, **sin ejecutarlo**.

```python
nombre = "Ana"
copia = nombre
etiqueta = "nombre"
nombre = "Luis"
print(nombre)
print(copia)
print(etiqueta)
```

<details>
<summary>💡 Pista</summary>

Dibuja las cajas en el papel, una por etiqueta. Ve línea por línea y, cada vez que una caja cambie, tacha lo anterior y escribe lo nuevo. Y fíjate bien en **dónde hay comillas**: con comillas es un texto; sin comillas, es otra caja.

</details>

## Cómo pensarlo

Sigue el programa una línea cada vez y apunta qué hay en cada caja después de ejecutarla:

| Línea | Qué hace | `nombre` | `copia` | `etiqueta` |
|:-----:|----------|:--------:|:-------:|:----------:|
| 1 | Guarda el texto «Ana» | `"Ana"` | — | — |
| 2 | Sin comillas: copia **el contenido** de la caja `nombre` | `"Ana"` | `"Ana"` | — |
| 3 | Con comillas: guarda **la palabra** «nombre», no la caja | `"Ana"` | `"Ana"` | `"nombre"` |
| 4 | Cambia el contenido de `nombre` | `"Luis"` | `"Ana"` | `"nombre"` |

Las líneas 5, 6 y 7 no cambian nada: solo muestran el contenido de cada caja, una tras otra.

## Solución

```python
nombre = "Ana"          # nombre → "Ana"
copia = nombre          # sin comillas: copia el contenido, «Ana»
etiqueta = "nombre"     # con comillas: guarda la palabra «nombre»
nombre = "Luis"         # nombre pasa a «Luis»; copia no se mueve

print(nombre)           # abre «nombre»: Luis
print(copia)            # abre «copia»: Ana
print(etiqueta)         # abre «etiqueta»: solo guarda una palabra, nombre
```

Salida:

```text
Luis
Ana
nombre
```

## Fíjate

- **Sin comillas** (`copia = nombre`), Python busca la caja con esa etiqueta y copia lo que hay dentro. **Con comillas** (`etiqueta = "nombre"`), guarda el texto tal cual.
- **La copia no se mueve.** Cuando `nombre` pasa a ser «Luis», `copia` sigue con «Ana»: se copió el contenido en ese momento, no se enlazaron las cajas.
- Si el tercer resultado te ha sorprendido, no te preocupes: la diferencia entre las comillas y la caja es de lo que más cuesta al empezar.

## Pruébalo

Cuando hayas apuntado tu respuesta, copia el programa en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), pulsa **Ejecutar** y avanza paso a paso. En la pizarra verás cómo cambia cada caja después de cada línea. Al llegar a **Final** comprueba si tu papel coincide con la salida.

---

[← Ejercicio 2](02-dos-cajas.md) · [Índice del episodio](README.md) · [Siguiente: Ejercicio 4 →](04-reto-tres-errores.md)
