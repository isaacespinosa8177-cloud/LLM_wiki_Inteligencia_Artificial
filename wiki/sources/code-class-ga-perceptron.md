---
title: "Code — GA-trained perceptron (1D/2D notebooks)"
type: source
tags: [code, python, neural-networks, genetic-algorithms]
sources: [code-class-ga-perceptron]
updated: 2026-12-08
---
# Code — GA-trained perceptron (Perceptrón entrenado con un algoritmo genético)

> **Summary (EN):** Two class notebooks (exported from Colab) that train a perceptron **without gradients**: a binary genetic algorithm searches for the weights w1, w2 and bias b that minimize the number of misclassified points. `ga_perceptron.py` works on linearly separable data and draws the decision line. `ga_perceptron2d.py` first tries the same on non-linear data, then adds a third feature x1² + x2², so that a plane in 3-D (a circle in the original 2-D space) can separate the classes. It joins Unit 4 (GA) with Unit 5 (perceptron).

## Ficha

| Archivo | Qué hace |
|---|---|
| [raw/code/class/ga_perceptron.py](../../raw/code/class/ga_perceptron.py) | Lee `X.csv`/`y.csv`. Un GA con 24 bits (3 genes de 8 bits: w1, w2, b) minimiza los errores del perceptrón. Grafica el error por época y la recta de decisión. |
| [raw/code/class/ga_perceptron2d.py](../../raw/code/class/ga_perceptron2d.py) | Lee `Xnonlinear.csv`/`ynonlinear.csv`. Parte 1: el mismo GA con una recta, que no puede separar estos datos. Parte 2: agrega x3 = x1² + x2², usa 4 genes (32 bits) y grafica el plano de decisión en 3-D. |

Los CSV de datos **no están en el repositorio**, así que no se pudo ejecutar el código para reportar resultados reales.

## Resumen

**Representación (qué es un individuo).** Un individuo es una lista de bits. Cada gen tiene 8 bits: el primero es el **signo** (1 = negativo) y los otros 7 son un número binario de 0 a 127. Ese número se divide por `SCALE = 3`. Así, cada peso puede valer entre −42.33 y +42.33, en pasos de 1/3.

Ejemplo: el gen `1 0000110` tiene signo negativo y magnitud 6, así que vale −6/3 = **−2.0**.

**Aptitud (fitness).** Es la **cantidad de puntos mal clasificados** por el perceptrón `predecir`, que responde 1 si w1·x1 + w2·x2 + b ≥ 0 y 0 en otro caso. Se **minimiza**: menos errores = mejor individuo.

**Bucle del GA** (parámetros: población 100, 100 épocas, K = 20, mutación 0.08 por bit):
1. **Selección por truncamiento:** se ordena la población por aptitud y se quedan los 20 mejores.
2. **Elitismo:** esos 20 pasan intactos a la siguiente generación.
3. Se rellena hasta 100 con hijos: dos padres al azar entre los 20, **cruce de un punto** y **mutación bit-flip**.
4. Se guarda el error del mejor individuo de cada época.

**Idea de la parte 2 (datos no lineales).** Si una clase forma un "círculo" dentro de la otra, ninguna recta las separa, igual que pasa con XOR. En vez de agregar capas ocultas, el código agrega una **característica nueva**, x3 = x1² + x2² (la distancia al origen al cuadrado). En 3-D los datos sí se separan con un plano, y ese plano, visto desde arriba, es un círculo en el plano original. Esta idea de transformar las entradas es la misma que usan los *kernels* de las SVM (complemento: conocimiento general).

## Notas de lectura

- **No hay gradientes.** Un perceptrón con salida escalón no es derivable, así que la regla clásica usa el error directamente ([Neural Networks](../concepts/neural-networks.md)). Aquí se usa un [algoritmo genético](../concepts/genetic-algorithms.md), que solo necesita poder **evaluar** la aptitud. Es la misma idea con la que Kennedy y Eberhart entrenaron redes con PSO.
- **Costo:** `fitness` se recalcula muchas veces por época (al ordenar, en `min` y en dos `print`). Con pocos datos no importa, pero guardar la aptitud de cada individuo ahorraría tiempo.
- **Codificación con signo y magnitud:** `1 0000000` y `0 0000000` valen los dos 0. Es un detalle menor de representación ([EA Representation](../concepts/ea-representation-and-variation.md)).
- En `ga_perceptron.py` la línea `plt.title(...)` está repetida al final. No tiene efecto.

## Conceptos que alimenta

- [Neural Networks](../concepts/neural-networks.md)
- [Genetic Algorithms](../concepts/genetic-algorithms.md)
- [EA Selection and Population Management](../concepts/ea-selection-and-population-management.md) (truncamiento y elitismo)
- [Machine Learning Paradigms](../concepts/machine-learning-paradigms.md)
- Ejercicios a mano con este código: [Practice — GA for the perceptron + composite](../study/practice-unit-5-ga-perceptron-composite.md)
