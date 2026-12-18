# Ejercicio 1 · Tu nombre en una caja

**Episodio 2B · Ejercicio 1 de 4** · Tiempo orientativo: 2 minutos

## Enunciado

Guarda tu nombre en una variable llamada `nombre` y, a continuación, muéstralo con `print`.

Así debe quedar (con tu nombre en lugar de Ana):

```text
Ana
```

<details>
<summary>💡 Pista</summary>

Son dos líneas. La primera guarda tu nombre en la caja, con el signo igual. La segunda lo muestra con `print`. Y dentro del paréntesis, la etiqueta va **sin comillas**.

</details>

## Cómo pensarlo

1. **¿Qué guardo?** → mi nombre, que es un texto, así que va entre comillas.
2. **¿En qué caja?** → en la que lleva la etiqueta `nombre`.
3. **¿Cómo lo muestro?** → con `print` y la etiqueta de la caja, sin comillas.

## Solución

```python
# Guardamos un texto en la caja que lleva la etiqueta «nombre».
# El texto va entre comillas; la etiqueta, no.
nombre = "Ana"

# print abre la caja y muestra lo que hay dentro.
# Dentro del paréntesis va la etiqueta, sin comillas.
print(nombre)
```

Salida:

```text
Ana
```

Ahora cambia `Ana` por tu nombre y vuelve a ejecutarlo. Solo tienes que tocar la primera línea.

## Fíjate

- La etiqueta va **sin comillas** dentro de `print`. Con comillas, `print("nombre")` mostraría la palabra «nombre» y no lo que hay dentro de la caja.
- La etiqueta tiene que estar escrita igual en las dos líneas, mayúsculas incluidas. Si en la segunda escribes `print(Nombre)`, Python no encuentra esa caja y da un error de nombre.
- Primero se guarda y después se muestra. Las líneas se ejecutan de arriba abajo.

## Pruébalo

Copia la solución en el [Python Tutor de 0xCAFE](https://www.0xcafe.es/recursos/python-tutor/), pulsa **Ejecutar** y luego **Final**. En la pizarra verás la variable `nombre` con su contenido. Si quieres cambiar algo, pulsa **Editar**.

---

[← Volver al índice del episodio](README.md) · [Siguiente: Ejercicio 2 →](02-dos-cajas.md)
