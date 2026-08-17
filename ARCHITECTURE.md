# Arquitectura

Vista conceptual del sistema. No incluye rutas internas, nombres de módulos ni configuración de
infraestructura: lo que hay aquí es el diseño y el porqué de cada decisión.

---

## Vista general

```mermaid
flowchart TB
    subgraph clientes["Quién entra"]
        A["Agencia inmobiliaria<br/>(6 perfiles de permisos)"]
        B["Cliente final<br/>(acceso acotado)"]
        C["Formularios públicos<br/>en la web de la agencia"]
    end

    P["Caddy 2<br/>TLS · cabeceras de seguridad · CSP"]

    subgraph app["Aplicación (FastAPI)"]
        AUT["Autenticación<br/>JWT · 2FA · refresco en cookie"]
        TEN["Resolución de inquilino<br/>agencia deducida del token"]
        API["593 endpoints REST"]
        ORQ["Motor de orquestación<br/>38 playbooks"]
        IA["Capa de IA<br/>punto único de paso"]
        DET["Motores deterministas<br/>cálculo, plazos, importes"]
    end

    DB[("PostgreSQL 16<br/>Row-Level Security por agencia")]

    subgraph ext["Servicios externos"]
        AN["API de Anthropic"]
        ST["Stripe"]
        MSG["Email · WhatsApp · avisos"]
    end

    A & B & C --> P --> AUT --> TEN --> API
    API --> ORQ --> IA
    API --> DET
    ORQ --> DET
    API & ORQ --> DB
    IA --> AN
    API --> ST
    ORQ --> MSG
    IA -.->|"coste y uso<br/>de cada llamada"| DB
```

---

## Las cuatro decisiones que definen el sistema

### 1. El aislamiento entre agencias vive en la base de datos, no en el código

Cada consulta pasa por Row-Level Security de PostgreSQL, con la agencia deducida del token de sesión.

**Por qué así:** en un sistema multi-inquilino, el fallo grave no es un error visible — es que una
agencia vea los datos de otra. Si el aislamiento depende de que cada consulta recuerde filtrar, basta
con que una de varios cientos se olvide. Poniéndolo en el motor de base de datos, el olvido deja de
ser posible: la fila sencillamente no existe para esa sesión.

Hay tests que verifican que cada tabla con datos de agencia tiene su política declarada, de modo que
una tabla nueva sin proteger rompe la integración continua.

### 2. La IA pasa por un único punto

Todas las llamadas al modelo atraviesan la misma función. Eso permite que el control de consumo, el
límite de frecuencia, el registro de coste, los cortacircuitos y la auditoría de cifras estén escritos
**una vez** y se apliquen a todas.

**Lo que enseñó:** tres llamadas se habían escrito fuera de ese punto. No fallaban — simplemente su
gasto no lo veía nadie, y una de ellas se saltaba también el control de si la agencia tenía acceso.
Un contador dentro de un envoltorio solo cuenta a quien pasa por el envoltorio. Hoy hay un test que
detecta cualquier llamada nueva que se salga.

### 3. Cálculo determinista y redacción por IA, separados a propósito

Ver **[AI.md](AI.md)**. Resumido: ninguna cifra que llega a un cliente sale de un modelo de lenguaje.

### 4. El esquema se cambia solo con migración

191 revisiones de Alembic. No hay creación automática de tablas: un cambio de modelo sin migración
hace fallar los tests, porque el esquema de pruebas se construye aplicando las migraciones reales.
Así el entorno de desarrollo no puede divergir de producción sin que se note.

---

## Perfiles de acceso

Seis perfiles, del propietario de la agencia al cliente externo con acceso acotado a su propio
expediente. Las pantallas y los endpoints declaran qué perfiles los pueden abrir, y hay un test que
comprueba que **toda pantalla declarada tiene una puerta para llegar a ella** — nació de encontrar
pantallas construidas y funcionando a las que no llevaba ningún enlace del menú.

---

## Infraestructura

Docker Compose con tres servicios: proxy (Caddy 2), aplicación y PostgreSQL 16. Despliegue con un
script que construye la imagen, aplica migraciones, reinicia y termina con una prueba de humo contra
la URL pública: si un endpoint crítico no responde lo que debe, el despliegue avisa.

Integración continua en un runner propio: cada push ejecuta la suite completa antes de que nada llegue
a producción.
