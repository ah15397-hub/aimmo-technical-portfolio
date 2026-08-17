# CRM y operaciones

El CRM de AIMMO no es una agenda de contactos: es el sitio donde vive el estado de cada operación y
desde donde se disparan las automatizaciones.

---

## El ciclo

```mermaid
flowchart LR
    E["Entrada<br/>web · mensajería · importación"] --> D{"¿Ya existe?"}
    D -->|Sí| M["Avisa del duplicado<br/>y propone unificar"]
    D -->|No| Q["Cualificación"]
    Q --> S["Puntuación<br/>(determinista)"]
    S --> P["Estado en el proceso"]
    P --> A["Automatizaciones<br/>según estado y tiempo"]
    A --> P
    P --> C["Cierre declarado<br/>por una persona"]
```

---

## Cualificación y puntuación

La puntuación se calcula **en código, con reglas explícitas**. La IA interviene para leer un mensaje
en lenguaje natural y extraer de él los campos que alimentan ese cálculo, no para decidir la nota.

**Por qué importa la distinción:** una puntuación que sale de un modelo no se puede explicar ni
defender ante quien la recibe. Una que sale de reglas se puede enseñar entera: por qué sube, por qué
baja y qué hay que cambiar para que mejore.

Un caso que lo dejó claro: una herramienta obedecía tan literalmente la instrucción de ser útil que
acababa convirtiendo un resultado negativo en uno positivo. El diagnóstico correcto tiene que poder
decir que no.

---

## Detección de duplicados sin descifrar datos personales

Teléfonos y correos se guardan cifrados. Eso protege el dato pero crea un problema real: **si están
cifrados, no se puede hacer una consulta de «¿existe ya este teléfono?»**, porque cada cifrado da un
resultado distinto.

La solución es un **índice ciego**: junto al dato cifrado se guarda una huella determinista derivada
del valor normalizado. Sirve para comparar y agrupar, no permite recuperar el original.

Con eso, al dar de alta o importar un contacto el sistema puede avisar de que esa persona ya está en
la base — sin descifrar nada y sin enseñar el dato de nadie.

**El detalle que costó encontrar:** el índice existía solo para el teléfono. Quien llegaba por correo
electrónico no se cruzaba con nadie, y el sistema creaba una ficha nueva en silencio. Que un mecanismo
exista no significa que cubra todas sus puertas.

---

## Estado de una operación

El estado avanza solo cuando hay algo que lo justifica. Un cierre no se deduce: lo declara una
persona, porque es la única que sabe si se firmó.

Esta es una decisión de producto deliberada. Un sistema que adivina el estado acaba con datos que
nadie se cree, y en el momento en que un agente deja de fiarse del panel, deja de usarlo.

---

## Portabilidad: entrar y salir

Una agencia puede **importar** su cartera y sus contactos desde su CRM anterior, y **exportar todo**
lo suyo en un archivo comprensible en cualquier momento, sin pedirlo por escrito ni esperar.

Esto no es solo el derecho de portabilidad del RGPD. Es una decisión de producto: *entrar fácil y no
poder salir* es exactamente el patrón que hace que las agencias desconfíen del software de su sector.

Al construir la exportación aparecieron dos cosas que merecen mención, porque son el tipo de error que
solo se ve abriendo el resultado: el archivo incluía **credenciales** que no debía llevar, y el
documento que lo describía prometía contenidos que no estaban dentro. Se corrigieron las dos, y desde
entonces la comprobación es abrir el archivo entregado, no revisar el código que lo genera.
