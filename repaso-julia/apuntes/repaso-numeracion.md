# Repaso · numeración: complemento a 2, XOR y memoria

Tres cosas de los sistemas de numeración (UD1) que conviene tener claras, porque entran en el examen final (F): cómo se escriben y se restan los negativos en complemento a 2, por qué una XOR es un inversor controlado y cuánta memoria se direcciona con un nº de bits.

---

## 1. El complemento a 2

**La representación con signo: el complemento a 2.** Un entero se puede guardar de cuatro formas: **sin signo** (solo positivos), **signo y magnitud** (el bit de la izquierda es el signo, 0 positivo y 1 negativo, y el resto es el valor), **complemento a 1** y **complemento a 2**. Para los negativos, el ordenador usa un número fijo de bits (por ejemplo, 8) y el complemento a 2:

- Si el número es positivo, se escribe en binario con todos sus bits: 27 = 00011011.
- Para escribir el negativo, se **invierten todos los bits** (los 0 pasan a 1 y los 1 a 0), que es el **complemento a 1** (la operación NOT), y se **suma 1**, que da el **complemento a 2**: 00011011 → 11100100 → **11100101** = −27.
- **Un negativo pequeño con muchos bits:** se escribe con el **mínimo de bits** y después se **rellenan con 1 los bits que faltan a la izquierda** (extensión de signo). El mínimo tiene que incluir el bit de signo: el positivo se escribe con un 0 delante. −3 con 16 bits: 3 = `011` → `101` (−3 con 3 bits) → **1111111111111101**. Con un positivo se rellena con 0.
- El bit de más a la izquierda indica el signo: **0 positivo, 1 negativo**.
- Con 8 bits, el complemento a 2 va de **−128 a 127**. Un número que no cabe en ese rango no se puede escribir con 8 bits.

**La resta en complemento a 2.** A − B se calcula como A + (−B):

1. Se escriben los dos números con el mismo número de bits.
2. Se calcula el complemento a 2 del que se resta.
3. Se suman.
4. Si sale un acarreo más allá del último bit, **se descarta**.
5. Si el resultado empieza por 0, es positivo y se lee directamente. Si empieza por 1, es negativo: su valor se obtiene haciendo otra vez el complemento a 2.

Ejemplo, 45 − 27 con 8 bits:

```
  45      00101101
 −27    + 11100101     (complemento a 2 de 00011011)
         ---------
         100010010     → se descarta el 1 de la izquierda: 00010010 = 18
```

Ejemplo, 27 − 45 con 8 bits:

```
  27      00011011
 −45    + 11010011     (complemento a 2 de 00101101)
         ---------
          11101110     → empieza por 1: es negativo
```

El complemento a 2 de 11101110 es 00010010 = 18, así que el resultado es **−18**.

**Compara: binario puro y complemento a 2**

| | Binario puro (entero sin signo) | Complemento a 2 |
|---|---|---|
| Qué números escribe | Solo positivos y el 0 | Positivos y negativos |
| Rango con 8 bits | 0 a 255 | −128 a 127 |
| 11100101 vale | 229 | −27 |
| Cómo se resta | Con «préstamos», y solo si el primero es mayor | Sumando el complemento a 2 |

Por eso, antes de hacer una operación, hay que decir **en qué representación** se trabaja y **con cuántos bits**.

> **Para saber más.** Cuando el resultado de una suma no cabe en los bits disponibles hay **desbordamiento** (*overflow*). En binario puro con 8 bits, 182 + 91 = 273, que necesita 9 bits (100010001): con 8 bits el resultado sería incorrecto. Los lenguajes de programación tienen el mismo límite: en Java, un `byte` es un número en complemento a 2 de 8 bits, de −128 a 127.
>
> En complemento a 2, el **acarreo final** (el bit de más por la izquierda) **se ignora**, y hay desbordamiento cuando:
>
> - se suman dos números **positivos** y el resultado sale **negativo**;
> - se suman dos números **negativos** y el resultado sale **positivo**.
>
> **No hay desbordamiento** si se suman números **de distinto signo**. Con 8 bits:
>
> ```
> Dos positivos, sale negativo: desbordamiento
>    100    01100100
>  + 100  + 01100100
>  = 200    11001000   → empieza por 1: −56 (200 no cabe en 8 bits)
>
> Dos negativos, sale positivo: desbordamiento
>   −100    10011100
>  + −50  + 11001110
>  = −150 1 01101010   → se ignora el 1 de la izquierda: 01101010 = 106 (−150 no cabe)
>
> Distinto signo: nunca hay desbordamiento
>     45    00101101
>  + −27  + 11100101
>  =  18  1 00010010   → se ignora el 1 de la izquierda: 00010010 = 18
> ```

> **Para saber más: cómo lo detecta el circuito.** Un sumador de 4 bits se hace con cuatro **sumadores completos** (FA, *Full Adder*), uno por bit, que se pasan el acarreo de uno a otro: C1, C2, C3 y C4. El desbordamiento se detecta con **una sola puerta XOR**: hay desbordamiento si el acarreo que **entra** en el bit de signo (C3) es **distinto** del que **sale** (C4).
>
> **V = C4 XOR C3**
>
> | Suma con 4 bits | Resultado | C3 (entra en el signo) | C4 (sale) | V |
> |---|---|---|---|---|
> | 0101 (+5) + 0100 (+4) | 1001 (−7) | 1 | 0 | **1**: +9 no cabe en 4 bits |
> | 1011 (−5) + 1100 (−4) | 0111 (+7) | 0 | 1 | **1**: −9 no cabe |
> | 0101 (+5) + 1100 (−4) | 0001 (+1) | 1 | 1 | 0 |
> | 0011 (+3) + 0010 (+2) | 0101 (+5) | 0 | 0 | 0 |
>
> Da lo mismo que la regla de los signos, pero solo necesita mirar dos acarreos.
>
> **El mismo circuito resta.** Cada bit de B pasa por una XOR con una señal S: con **S = 0**, B pasa igual y el circuito suma; con **S = 1**, la XOR invierte los bits de B (el complemento a 1) y S entra también como primer acarreo (C0 = 1), que suma 1. Así calcula A + (complemento a 2 de B), que es **A − B**. Es lo que se hace a mano en las restas de arriba: el procesador nunca resta, siempre suma.

---

## 2. La XOR como inversor controlado

La XOR (O exclusivo) da 1 si sus dos entradas son **distintas** y 0 si son iguales:

| A | B | A XOR B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

**XOR como inversor a voluntad.** Mirando su tabla de verdad: **A XOR 1 = NOT A** y **A XOR 0 = A**. Es decir, una XOR con una entrada de control invierte el otro bit cuando el control vale 1 y lo deja pasar igual cuando vale 0. Con 4 bits: 1011 XOR 1111 = 0100 (invertido) y 1011 XOR 0000 = 1011 (igual). Así resta el sumador-restador: con S = 1, cada bit de B pasa por una XOR con S y sale invertido.

---

## 3. Cuánta memoria se direcciona con n bits

**Cuánta memoria se direcciona con n bits.** Cada posición de memoria tiene una **dirección**, un número binario que el procesador pone en el **bus de direcciones**. Con **n bits** de dirección hay **2ⁿ direcciones** distintas. Si en cada dirección cabe un byte, se direccionan 2ⁿ bytes. Para pasarlo a KiB, MiB o GiB, se separa la potencia en un trozo de 2¹⁰, 2²⁰ o 2³⁰:

- **2¹⁰ = 1 Ki** (1024), **2²⁰ = 1 Mi**, **2³⁰ = 1 Gi**, **2⁴⁰ = 1 Ti**.
- **12 bits:** 2¹² = 2² × 2¹⁰ = 4 × 1 Ki = **4 KiB**.
- **16 bits:** 2¹⁶ = 2⁶ × 2¹⁰ = 64 × 1 Ki = **64 KiB**.
- **22 bits:** 2²² = 2² × 2²⁰ = 4 × 1 Mi = **4 MiB**.
- **32 bits:** 2³² = 2² × 2³⁰ = 4 × 1 Gi = **4 GiB**. Por eso un sistema de 32 bits no puede usar más de 4 GiB de RAM.

Al revés, **cuántos bits hacen falta** para una memoria: se escribe su tamaño como potencia de 2 y se suman los exponentes. 512 MiB = 2⁹ × 2²⁰ = 2²⁹ bytes: **29 bits**. 8 GiB = 2³ × 2³⁰ = 2³³: **33 bits**.

Si en cada dirección cabe más de un byte (una palabra de 2 o 4 bytes), la memoria es el nº de direcciones por lo que ocupa cada una: 2¹⁶ direcciones de 2 bytes son 64 Ki × 2 = **128 KiB**.
