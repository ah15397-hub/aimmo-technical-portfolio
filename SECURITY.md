# Seguridad, trazabilidad y cumplimiento

Qué problema resuelve cada mecanismo. No se describen configuraciones concretas, umbrales,
credenciales ni detalles de infraestructura.

---

## Aislamiento entre agencias

**El problema:** en un sistema donde conviven varias agencias competidoras, el fallo grave no es un
error visible — es que una vea los datos de otra.

**Cómo se resuelve:** el filtro por agencia vive en **Row-Level Security de PostgreSQL**, con la
agencia deducida del token de sesión. No depende de que cada consulta se acuerde de filtrar.

**Cómo se verifica:** un test recorre el modelo de datos y exige que **toda tabla con datos de agencia
tenga su política declarada**. Una tabla nueva sin proteger no llega a producción: rompe la
integración continua.

---

## Autenticación

| Mecanismo | Qué problema resuelve |
|---|---|
| **JWT de vida corta** | Que un token robado sirva poco tiempo |
| **Refresco en cookie `HttpOnly`** | Que el código de la página no pueda leer la sesión larga, ni siquiera si hubiera una inyección de script |
| **Rotación y detección de reutilización** | Si un token de refresco se usa dos veces, algo va mal: se corta la sesión |
| **2FA (TOTP)** | Que una contraseña filtrada no baste |
| **bcrypt** | Que un volcado de base de datos no entregue las contraseñas |
| **Bloqueo por intentos fallidos** | Fuerza bruta |

**Una lección que dejó marca.** Al perfil con más privilegios se le quitó la sesión larga *para que
tuviera que volver a entrar a diario*. Pero quitar el mecanismo de un día no deja un día: deja lo que
hubiera debajo — en este caso, la vida del token corto, **quince minutos**. Y la pantalla seguía
prometiendo treinta días.

> **Al retirar un mecanismo de seguridad, comprueba qué queda vigilando la puerta. Casi nunca es lo
> que la intención decía.**

Hoy la duración se deriva del perfil, y hay un test que compara **la cifra que promete la pantalla con
la que aplica el servidor**: si dejan de coincidir, la integración continua se pone roja. Una interfaz
que promete lo que el backend no da es el mismo fallo que un «recupera tu contraseña» sin recuperación
detrás.

---

## Integridad de los registros que tocan dinero

Los asientos económicos se firman con **HMAC**. Cualquier modificación posterior de un importe hace
que la verificación falle y se genere un incidente de seguridad.

No basta con tenerlo escrito: **cada herramienta que genera un asiento tiene un test que modifica un
importe a mano y exige que la verificación falle.** Un control de integridad que nunca se ha visto
saltar no es un control, es una intención.

Además, una auditoría nocturna revisa la integridad del conjunto.

---

## Trazabilidad

Cada resultado con efectos guarda **hash SHA-256** del contenido y marca de tiempo, de forma que se
puede demostrar que un documento no se ha alterado desde que se emitió. Es el requisito de registro
del Reglamento Europeo de IA, implementado como dato y no como promesa.

---

## Protección de datos como código

El RGPD aquí no es un documento: son comprobaciones dentro del sistema.

- **Consentimiento previo verificado antes de procesar** datos de una persona con IA, y ese
  consentimiento solo se activa por un acto explícito del interesado. Nunca por inferencia.
- **Derecho de oposición y limitación del tratamiento** aplicados en el motor: si alguien ejerce su
  derecho, las automatizaciones se detienen **antes** de tocar sus datos.
- **Minimización**: los datos que no hacen falta persistir no se persisten.
- **Validación humana obligatoria** antes de que un resultado se considere definitivo, y aviso de
  transparencia en lo generado con IA.
- **Portabilidad y supresión** en autoservicio.

**Lo que más me enseñó de todo esto:** el derecho de limitación del tratamiento no consiste en dejar
de *tener* el dato, sino en **dejar de actuar** sobre él. Y comprobarlo obligó a recorrer todos los
módulos que leen una ficha de contacto y decidir, uno por uno, si se detienen o por qué no — con un
test que exige que cada uno esté **enganchado o declarado con su motivo**. Vigilar una puerta de tres
no vigila nada.

---

## Qué no vas a encontrar en este repositorio

Configuración de infraestructura, nombres de servidores, variables de entorno, umbrales de los
controles, rutas internas ni nada que facilite atacar el sistema. Este documento explica **qué problema
resuelve cada pieza**, no cómo está montada.
