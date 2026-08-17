# Testing

**6.241 tests automatizados** sobre 745 ficheros y 100.057 líneas de código de prueba — casi tanto
como la aplicación (107.404 líneas).

La cifra sale de `pytest --collect-only`, y se confirma por una segunda vía: la última ejecución
selectiva reportó 977 ejecutados y 5.264 descartados por el filtro, que suman lo mismo.

**No hay dato de cobertura**, así que no se publica ninguno. Un porcentaje inventado es peor que no
tenerlo.

---

## Qué se prueba

| | |
|---|---|
| **Lógica de negocio** | cálculos, plazos legales, importes, puntuaciones |
| **Aislamiento entre agencias** | que una no vea datos de otra |
| **Permisos** | que cada perfil solo abra lo suyo |
| **Integridad** | modificar un importe firmado **tiene que** hacer saltar la verificación |
| **Interfaz** | que lo que devuelve el servidor lo pinte alguien, y que los textos estén en español |
| **Consistencia** | que dos partes del sistema que calculan lo mismo no den números distintos |

---

## Los tests que más han servido no comprueban funciones

Son los **transversales**: recorren el código entero buscando incumplimientos de una regla. Ejemplos
reales, todos escritos después de que el fallo ocurriera:

- Toda tabla con datos de agencia tiene su política de aislamiento declarada.
- Toda pantalla declarada tiene un enlace que lleva a ella. *(Nació de descubrir pantallas construidas
  y funcionando a las que no se podía llegar — incluida una que un cliente necesitaba para ejercer un
  derecho.)*
- Toda clave devuelta por el servidor aparece en el código de la interfaz. *(Un contador se calculaba
  correctamente y nadie lo pintaba.)*
- Toda llamada a la IA pasa por el punto único donde están el control de gasto y los límites.
- La cifra que promete una pantalla coincide con la que aplica el servidor.

> Un test que comprueba una función protege esa función. Un test que comprueba **una regla** protege
> todas las que aún no existen.

---

## Tres cosas que aprendí, y que cambiaron cómo escribo tests

### Un test que codifica lo equivocado se vuelve su defensor

Un test comparaba la salida de un panel contra **el mismo valor torcido que producía el error**.
Estaba verde, y lo estuvo durante meses. Comparar un resultado con su propia causa no comprueba nada.

Cuando un test impide un arreglo, la pregunta correcta no es *«¿qué rompo?»* sino *«¿qué estaba
defendiendo esto exactamente?»*.

### Un control que no has visto fallar no es un control

Cada vez que escribo una comprobación importante, **rompo el código a propósito y exijo verla en
rojo** antes de darla por buena. Más de una vez el resultado ha sido que seguía verde: comprobaba una
frase del código, no su efecto.

### «Compila» no es «funciona», y «los tests pasan» tampoco

Los tests que leen la interfaz la leen **como texto**. Un fichero puede quedar sintácticamente roto
—y la pantalla entera con él— mientras todos los tests que lo examinan siguen en verde, porque un
fichero roto sigue siendo un texto que contiene lo que buscan. Por eso la integración continua valida
también la sintaxis, y no solo la suite.

---

## Cómo se ejecuta

La suite completa corre en la **integración continua**, sobre un runner propio, en cada push. Ese es
el veredicto: nunca un subconjunto elegido a mano.

**Por qué esa regla existe.** Elegir «los tests que afecta mi cambio» falla de forma sistemática — el
código se llama entre sí por caminos que no aparecen en una búsqueda de texto. Varias veces un cambio
verificado con un subconjunto de cientos de tests en verde dejó la integración en rojo por dos
comprobaciones transversales que el filtro no incluía.

Durante el desarrollo se ejecutan tests dirigidos para iterar rápido. Para decidir si algo está bien,
la suite entera.
