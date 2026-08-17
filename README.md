# AIMMO — Portfolio técnico

**Documentación pública de un SaaS B2B en producción, construido por una sola persona.**

Este repositorio **no contiene el código de AIMMO**, que es privado. Es la documentación técnica del
sistema: qué hace, cómo está construido, qué decisiones de arquitectura hay detrás y cómo se
verifica. Existe para que se pueda evaluar el trabajo sin acceder al producto.

**Autor:** Alejandro Hernández — IA aplicada · Automatización · CRM · Operaciones
**Producto:** <https://aimmo.es>

---

## Qué es AIMMO

Una plataforma de operaciones para agencias inmobiliarias de Madrid. El agente inmobiliario dedica
una parte grande de su jornada a tareas que no son vender: cualificar contactos que llegan por
WhatsApp, redactar documentos, comprobar plazos legales, preparar informes para el propietario,
perseguir la documentación de una operación.

AIMMO automatiza ese trabajo intermedio y deja a la persona la decisión y la firma.

**No es un chatbot ni una capa sobre un CRM ajeno.** Es un backend propio con su modelo de datos, su
motor de automatización, su capa de IA y su cumplimiento normativo.

---

## El sistema en números

Todas las cifras salen de contar sobre el código, no de una estimación.

| | | Cómo se obtiene |
|---|---|---|
| Tests automatizados | **6.241** | `pytest --collect-only` |
| Líneas de código (aplicación) | **107.404** | recuento sobre `app/` |
| Líneas de código de test | **100.057** | recuento sobre `tests/` |
| Endpoints REST | **593** | declaraciones de ruta |
| Servicios de dominio | **252** | módulos en la capa de servicios |
| Modelos de datos | **81** | modelos ORM |
| Migraciones de base de datos | **191** | revisiones de Alembic |
| Automatizaciones (playbooks) | **38** | recetas declaradas en el motor |
| Flujos con métricas de uso | **123** | tipos instrumentados |

La proporción que más dice de cómo está hecho: **hay casi tanta línea de test como de aplicación.**

---

## Qué he construido personalmente

Todo lo anterior. Soy fundador único y no hay equipo técnico: el diseño del modelo de datos, la
arquitectura multi-tenant, el motor de automatización, la integración de IA, el cumplimiento
normativo, la infraestructura y la suite de tests.

**Uso IA como herramienta de desarrollo**, y lo digo abiertamente porque es parte de la competencia
que este repositorio demuestra: saber dirigir un sistema de IA para construir software real exige
decidir la arquitectura, revisar lo que produce, detectar lo que está mal y verificarlo. La parte
difícil no es escribir el código: es saber qué hay que construir, en qué orden, y cómo comprobar que
funciona de verdad. Ese criterio es lo que documenta este repositorio.

---

## Cómo está construido

| Capa | Tecnología |
|---|---|
| API | FastAPI · Pydantic v2 |
| Datos | PostgreSQL 16 · SQLAlchemy 2 (async) · Alembic |
| IA | API de Anthropic (Claude) |
| Autenticación | JWT · bcrypt · TOTP (2FA) |
| Aislamiento | Multi-tenant con Row-Level Security de PostgreSQL |
| Pagos | Stripe (suscripciones y webhooks firmados) |
| Infraestructura | Docker Compose · Caddy 2 · VPS |
| Integración continua | GitHub Actions con runner propio |
| Documentos | ReportLab · pypdf |

Detalle en **[ARCHITECTURE.md](ARCHITECTURE.md)**.

---

## El producto

![Panel de inicio de AIMMO](screenshots/dashboard-inicio.png)

*Panel de inicio de un agente. Arriba, entrada directa por tarea en vez de por menú de herramientas.
Abajo, el día ordenado **por dinero en juego, no por categoría**: primero los contactos sin atender
—con el tiempo que llevan esperando— y después las operaciones en riesgo. Entorno de demostración con
datos ficticios.*

---

## Los cuatro temas que mejor muestran el trabajo

### [AI.md](AI.md) — Cómo se usa la IA, y dónde **no** se usa

El principio de diseño: **la IA redacta, el código decide.** Ningún número que ve un cliente sale de
un modelo de lenguaje — precios, plazos legales, porcentajes y scorings se calculan en Python
determinista, y la IA solo los pone en prosa. Incluye un mecanismo que compara las cifras del texto
generado con las del contexto para detectar cualquiera que el modelo se haya inventado.

### [AUTOMATION.md](AUTOMATION.md) — Automatización end-to-end

Motor de orquestación propio: 38 recetas de pasos encadenados con condiciones, con la comprobación de
consentimiento dentro del motor y no en cada llamada. Un ejemplo completo, de disparador a resultado.

### [CRM.md](CRM.md) — Contactos, cualificación y seguimiento

Cómo entra un contacto, cómo se cualifica, cómo se detecta un duplicado sin descifrar datos
personales, y qué se automatiza sobre él.

### [SECURITY.md](SECURITY.md) — Aislamiento, trazabilidad y cumplimiento

Multi-tenant con RLS, 2FA, firma de asientos con HMAC, trazabilidad con SHA-256, y cómo el RGPD y el
Reglamento Europeo de IA están implementados como código y no como una política escrita.

Y el que explica cómo trabajo: **[ENGINEERING.md](ENGINEERING.md)** y **[TESTING.md](TESTING.md)**.

---

## Estado

En producción y desplegado. Actualmente en fase de búsqueda de agencias piloto en Madrid.
Desarrollo activo.

---

## Sobre este repositorio

Es documentación, no código. No incluye el código fuente de AIMMO, credenciales, configuración de
infraestructura, datos de clientes ni información comercial. Los ejemplos son sintéticos.

**Contacto:** ah15397@gmail.com · <https://aimmo.es>
