# Ejercicio 2 · Una taza de café

**Episodio 1B · Ejercicio 2 de 4** · Tiempo orientativo: 3 minutos

## Enunciado

Con varios `print`, dibuja esta taza usando solo los símbolos del teclado:

```text
    ( (
     ) )
  +-------+
  |       |]
  +-------+
```

<details>
<summary>💡 Pista</summary>

Cada fila del dibujo es un `print`. Y los espacios de la izquierda también cuentan, así que ponlos dentro de las comillas.

</details>

## Cómo pensarlo

1. **Mira el dibujo fila a fila.** Hay cinco filas, así que necesitas cinco `print`.
2. **Cada `print` dibuja una fila**, de arriba abajo, igual que los pasos de una receta.
3. **Cuenta los espacios de la izquierda de cada fila**: son los que hacen que la taza no salga torcida.

| Fila | Espacios a la izquierda |
|---|---|
| `( (` | 4 |
| `) )` | 5 |
| `+-------+` | 2 |
| `\|       \|]` | 2 |
| `+-------+` | 2 |

## Solución

```python
# Cada print dibuja una fila del dibujo, de arriba abajo.
# Los espacios del principio van DENTRO de las comillas.
print("    ( (")       # 4 espacios: el humo
print("     ) )")      # 5 espacios
print("  +-------+")   # 2 espacios: el borde de arriba
print("  |       |]")  # 2 espacios: la taza y el asa
print("  +-------+")   # 2 espacios: la base
```

Salida:

```text
    ( (
     ) )
  +-------+
  |       |]
  +-------+
```

> Lo que va después de `#` es un **comentario**: Python no lo ejecuta. Sirve para explicar el código a quien lo lee. No hace falta que lo escribas en tu solución.

## Fíjate

- Si la taza te sale torcida, casi seguro que falta o sobra algún espacio al principio de una línea. Es lo primero que hay que revisar.
- Los espacios que van **fuera** de las comillas no se ven en la salida. Solo cuenta lo que va **dentro**.

## Pruébalo

Copia la solución en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), pulsa **Ejecutar** y luego **Final**. Prueba a quitar los espacios de una fila y mira cómo se tuerce la taza.

---

[← Ejercicio anterior: Preséntate](01-presentate.md) · [Ejercicio siguiente: Tostada con tomate →](03-tostada-con-tomate.md) · [Volver al episodio](README.md)
