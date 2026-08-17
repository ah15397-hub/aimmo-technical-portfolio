# IA aplicada

Dónde se usa un modelo de lenguaje en AIMMO, dónde **no** se usa a propósito, y qué mecanismos hay
para que lo que escribe sea comprobable.

---

## El principio: la IA redacta, el código decide

Ninguna cifra que ve un cliente sale de un modelo de lenguaje.

| Lo hace código determinista | Lo hace la IA |
|---|---|
| Importes, porcentajes y comisiones | Redactar el texto que los explica |
| Plazos legales y fechas límite | Resumir en lenguaje llano qué implica un plazo |
| Puntuación de solvencia y semáforos | Justificar por escrito el resultado |
| Índices oficiales y su aplicación | Redactar la comunicación al inquilino |
| Detección de duplicados | Explicar por qué dos fichas parecen la misma |

**Por qué esta separación y no otra.** Un modelo de lenguaje produce texto plausible; eso es
exactamente lo que hace falta para redactar y exactamente lo que no se puede aceptar en una cifra que
va a un documento con efectos legales o económicos. Además, el Reglamento Europeo de IA exige poder
explicar cómo se ha llegado a un resultado: un cálculo en Python se puede auditar línea a línea; la
salida de un modelo, no.

---

## Lo que la IA sí hace

- **Extracción de documentos.** Leer un PDF y sacar los campos que importan, para que una persona los
  revise. El sistema propone; nadie firma por ti.
- **Redacción.** Comunicaciones, informes y borradores a partir de datos ya calculados.
- **Clasificación y cualificación.** Ordenar y priorizar contactos entrantes.
- **Asistencia interna.** Herramientas de análisis para el responsable de la agencia, que salen con un
  dictamen determinista por defecto y solo llaman al modelo si se pide expresamente.

---

## El problema real del que aprendí: prohibir no basta

Los prompts llevaban meses diciendo «no inventes números». Aun así aparecieron casos de cifras
inventadas. Al revisarlos uno a uno, **en ninguno el modelo inventó de la nada**. Pasaba una de dos
cosas:

1. Se le pedía hablar de algo **sin darle el dato** — el hueco lo rellenaba solo.
2. Se le ponía delante un dato **que no aplicaba** a ese caso, y lo usaba.

De ahí salieron tres preguntas que aplico a cada prompt antes de darlo por bueno:

- ¿Le pido algo cuyo dato no le doy? → dárselo ya calculado, o quitar la petición.
- ¿Hay un dato delante que no aplique? → **quitarlo**, no prohibirlo.
- ¿El «no» está pegado al dato o en una lista al final? → pegado.

> **Una prohibición abstracta pierde contra una instrucción concreta y cercana.**

## Y el mecanismo que lo comprueba, porque una regla escrita no es una regla aplicada

Hay un verificador enganchado en el punto por el que pasa toda la prosa generada: **cruza las cifras
del texto producido con las que se le pasaron en el contexto**. Si aparece un número que no estaba en
la entrada, queda registrado como sospechoso, con un contador por herramienta.

Dos decisiones de diseño que merecen explicación:

- **Avisa, no bloquea.** Un falso positivo que corta la respuesta a un cliente es peor que un aviso en
  el registro para revisar después.
- **La extracción de documentos queda fuera a propósito.** Ahí el modelo está leyendo cifras de un PDF
  que, por definición, no están en el prompt: el verificador marcaría como inventada cada cifra
  correctamente leída. Un control que se aplica donde no corresponde acaba desactivado por ruido.

**Su límite, dicho claramente:** solo ve números. Una afirmación falsa sin cifra («listo para entrar a
vivir») sigue necesitando que una persona lea el texto.

---

## Control de consumo

Todas las llamadas pasan por un punto único, lo que permite tener en un solo sitio el control de
acceso, el límite de frecuencia, los cortacircuitos ante errores del proveedor y el registro de coste
por llamada.

Ese registro alimenta un panel que reparte el gasto en tres niveles — **ámbito → área de negocio →
herramienta** — y permite responder a la pregunta que de verdad importa cuando vendes software con IA
dentro: *¿esto es coste de mi estructura o es coste de servir a un cliente?* Sumarlos en una sola cifra
esconde justo esa pregunta.

---

## Modelos

Se usan dos tamaños de modelo según la tarea: uno rápido y barato para lo frecuente, y otro mayor para
lo que requiere más elaboración. La asignación no está cerrada: primero se mide el coste real por
herramienta y después se decide, en vez de al revés.
