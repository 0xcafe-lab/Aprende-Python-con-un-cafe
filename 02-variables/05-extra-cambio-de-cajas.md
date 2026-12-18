# Ejercicio extra · Cambio de cajas

**Episodio 2B · Ejercicio extra · opcional** · Tiempo orientativo: 5 minutos

## Enunciado

Para quien quiera más. Tienes dos cajas: `izquierda` guarda café y `derecha` guarda té.

```python
izquierda = "café"
derecha = "té"
```

**Intercambia su contenido**: que `izquierda` acabe con té y `derecha` con café. Después, muéstralas, primero `izquierda` y luego `derecha`.

Así debe quedar:

```text
té
café
```

<details>
<summary>💡 Pista</summary>

Si guardas té en `izquierda` sin más, el café desaparece. Antes de que eso pase, **ponlo a salvo**. Piensa en una tercera caja.

</details>

## Cómo pensarlo

Una caja solo guarda una cosa a la vez: al guardar algo nuevo, lo que había se pierde. Por eso, para intercambiar dos cajas hace falta un sitio donde dejar el primer contenido mientras se hace el cambio.

Piensa en dos tazas que quieres intercambiar de lugar: necesitas una tercera taza vacía.

### El primer intento (que falla)

```python
izquierda = "café"
derecha = "té"
izquierda = derecha
derecha = izquierda
print(izquierda)
print(derecha)
```

Salida:

```text
té
té
```

Se ha perdido el café. Sigue las líneas:

| Línea | Qué hace | `izquierda` | `derecha` |
|:-----:|----------|:-----------:|:---------:|
| 2 | Estado de partida | `"café"` | `"té"` |
| 3 | `izquierda = derecha`: el té entra en `izquierda` y **el café sale y se pierde** | `"té"` | `"té"` |
| 4 | `derecha = izquierda`: copia lo que hay en `izquierda`, que ya es té | `"té"` | `"té"` |

## Solución

```python
izquierda = "café"
derecha = "té"

# Ponemos el café a salvo en una tercera caja.
libre = izquierda

# Ahora ya podemos pisar «izquierda»: el café está en «libre».
izquierda = derecha

# Y rescatamos el café de la tercera caja.
derecha = libre

print(izquierda)
print(derecha)
```

Salida:

```text
té
café
```

Así evoluciona cada caja:

| Línea | Qué hace | `izquierda` | `derecha` | `libre` |
|:-----:|----------|:-----------:|:---------:|:-------:|
| 2 | Estado de partida | `"café"` | `"té"` | — |
| 3 | `libre = izquierda`: el café se copia a salvo | `"café"` | `"té"` | `"café"` |
| 4 | `izquierda = derecha`: entra el té | `"té"` | `"té"` | `"café"` |
| 5 | `derecha = libre`: sale el café guardado | `"té"` | `"café"` | `"café"` |

## Fíjate

- **El orden de las líneas importa.** Primero se pone a salvo, después se pisa. Si cambias el orden de las líneas 3 y 4, el café se pierde igual que en el primer intento.
- La tercera caja no tiene por qué llamarse `libre`: sirven `auxiliar`, `temporal`, `taza_extra`… Vale cualquier etiqueta que cumpla las reglas.
- Python tiene un atajo para intercambiar dos cajas en una sola línea. De momento, con la tercera caja se ve mejor qué ocurre por dentro, y esa idea sirve en cualquier lenguaje.

## Pruébalo

Copia primero el intento que falla en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), pulsa **Ejecutar** y avanza paso a paso: verás en la pizarra cómo el café desaparece. Después prueba la solución con la tercera caja. Si quieres cambiar algo, pulsa **Editar**.

---

[← Ejercicio 4](04-reto-tres-errores.md) · [Índice del episodio](README.md)
