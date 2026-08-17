# Automatización

AIMMO tiene un **motor de orquestación propio**: 38 recetas de pasos encadenados que se ejecutan
sobre los datos de una agencia.

No usa n8n ni Make. Se construyó nativo por una razón concreta: las comprobaciones de consentimiento
y de derechos del interesado tenían que vivir **dentro del motor**, no en cada automatización. Con una
herramienta externa, cada flujo tendría que acordarse de comprobar si esa persona se ha opuesto al
tratamiento — y basta con que uno se olvide.

---

## Cómo es una automatización

Cada receta es una lista ordenada de pasos. Cada paso declara:

| | |
|---|---|
| **Disparador** | qué la pone en marcha: un evento, una condición temporal o una acción del agente |
| **Condición** | si se cumple, sigue; si no, se detiene sin efecto |
| **Acción** | llamar a una herramienta interna, generar un documento, preparar una comunicación |
| **Modo** | ejecutar, o **solo sugerir** y esperar a que una persona lo apruebe |
| **Traza** | qué se hizo, cuándo y con qué datos |

El **modo sugerencia** es la pieza que hace que esto sea usable en un sector regulado: la
automatización prepara el trabajo y lo deja listo, pero la acción con efectos hacia fuera la confirma
una persona.

---

## Ejemplo completo: contacto entrante que no avanza

Sintético, pero con la forma real de un flujo del sistema.

```mermaid
flowchart LR
    T["Disparador<br/>contacto sin actividad<br/>durante N días"] --> C1{"¿Consentimiento<br/>vigente?"}
    C1 -->|No| STOP1["Se detiene<br/>y queda registrado"]
    C1 -->|Sí| C2{"¿Se ha opuesto<br/>a comunicaciones?"}
    C2 -->|Sí| STOP2["Se detiene"]
    C2 -->|No| S1["Recupera el contexto:<br/>qué buscaba, qué se le enseñó"]
    S1 --> S2["Calcula en código<br/>qué cambió desde entonces"]
    S2 --> S3["La IA redacta el mensaje<br/>con esos datos"]
    S3 --> S4["Verificador de cifras"]
    S4 --> D{"¿Modo?"}
    D -->|Sugerir| H["Cola del agente<br/>para revisar y enviar"]
    D -->|Ejecutar| E["Envío + registro"]
```

Lo que hay que mirar de este diagrama no son los pasos, sino **dónde están las dos primeras
condiciones**: antes de tocar ningún dato. La comprobación de derechos no es el último filtro, es el
primero.

---

## Qué se automatiza

Sin entrar en la implementación:

- **Entrada y cualificación** de contactos que llegan por formulario web o mensajería.
- **Recordatorios con base legal**: plazos que tienen consecuencia si se pasan.
- **Preparación de documentos** a partir de datos ya validados.
- **Seguimiento**: detectar lo que se ha quedado parado y proponer el siguiente paso.
- **Informes periódicos** para el propietario de un inmueble.
- **Vigilancia de fuentes oficiales**: un proceso diario revisa boletines oficiales e índices
  publicados por el instituto de estadística, y **propone** actualizar los parámetros legales que usan
  los cálculos. La aprobación es humana y de otra persona distinta a la que propone.

---

## Dos cosas que aprendí construyendo esto

**Una automatización que no deja rastro es indistinguible de una que no se ejecutó.** El proceso de
vigilancia de fuentes oficiales registra cada pasada aunque no encuentre cambios, y distingue «he
mirado y no había nada» de «no he podido mirar». Sin esa distinción, un proceso averiado se ve igual
que un día tranquilo. Se descubrió cuando uno llevaba días sin poder descargar y todo parecía normal.

**La idempotencia tiene que llevar la llave del dato, no la del día en que miras.** Un proceso
deduplicaba sus propuestas por el mes en que se ejecutaba en vez de por el periodo del dato: cuando
llegaba un dato nuevo dentro del mismo mes, no había hueco para él y se perdía en silencio. Un proceso
diario que solo acierta el primer día del mes parece que funciona todos los días.
