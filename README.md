# Core de mensajería

Servicio central de mensajería sobre RabbitMQ que comunicaba los módulos de un sistema construido por varios equipos: e-commerce, gestión financiera, gestión interna, usuarios y autenticación. Cada módulo publicaba en una única cola y el Core validaba el mensaje, verificaba el token del emisor, lo entregaba al destino y se ocupaba de los reintentos.

Los equipos no tenían que hablar con RabbitMQ directamente: se integraban con paquetes propios, publicados en Maven Central y PyPI.

> **In English:** Central messaging service built on RabbitMQ and Flask that connected the modules developed by several teams in a university project (UADE, Argentina, 2024). It validates and authenticates every message through RPC, routes it to the target module, and handles retries with increasing delays and dead-letter queues. Teams integrated through client packages published on Maven Central and PyPI.

## Repositorios

| Repositorio | Qué es | Publicado en |
|---|---|---|
| **core-mensajeria** (este) | El servicio: ruteo, autenticación, reintentos y administración | |
| [core-mensajeria-java](https://github.com/matiasfelau/core-mensajeria-java) | Paquete para publicar y consumir mensajes desde Java | [Maven Central](https://central.sonatype.com/artifact/io.github.matiasfelau/sender-java) |
| [core-mensajeria-python](https://github.com/matiasfelau/core-mensajeria-python) | Lo mismo, para Python | [PyPI](https://pypi.org/project/Squad1CoreSender/) |
| [core-mensajeria-auth](https://github.com/matiasfelau/core-mensajeria-auth) | Paquete para el módulo de autenticación: responde las verificaciones del Core por RPC | [PyPI](https://pypi.org/project/Squad1CoreAuthenticator/) |

## Arquitectura

```mermaid
flowchart LR
    subgraph modulos["Módulos emisores"]
        java["Java<br/>sender-java"]
        py["Python<br/>Squad1CoreSender"]
    end
    qcore[["core"]]
    core["Core<br/>Flask + pika"]
    auth["Módulo de autenticación<br/>Squad1CoreAuthenticator"]
    qdest[["destino"]]
    dest["Módulo destino"]
    qtrap[["destino.trapping"]]
    qretry[["destino.retry1 a retryN"]]
    qdlq[["destino.dead-letter"]]

    java --> qcore
    py --> qcore
    qcore --> core
    core <-- "RPC: ¿token válido?" --> auth
    core --> qdest
    qdest --> dest
    dest -- "rechaza" --> qtrap
    qtrap --> core
    core -- "reintento" --> qretry
    qretry -- "vence el TTL" --> qdest
    core -- "sin más reintentos" --> qdlq
```

### Recorrido de un mensaje

1. El emisor publica en el exchange `core` un JSON con `origin`, `destination`, `useCase`, `payload`, `type`, `target`, `status`, `token` y `user`.
2. El Core comprueba que origen y destino sean módulos válidos y que no haya campos vacíos.
3. Le pregunta por RPC al módulo de autenticación si el token es válido. Los casos `login` y `register` no lo necesitan.
4. Si es válido, publica el mensaje en la cola del destino. Si no, lo descarta.

### Reintentos

Cuando un destino rechaza un mensaje, RabbitMQ lo deriva a la cola *trapping* del módulo. El Core registra el error, suma uno al contador de rechazos y lo envía a la cola de reintento que corresponde a ese número. Cada una tiene un TTL mayor que la anterior y, al vencer, devuelve el mensaje a la cola original. Con la configuración por defecto:

| Rechazo | Vuelve a entregarse después de |
|---|---|
| 1.º | 3 s |
| 2.º | 12 s |
| 3.º | 24 s |
| 4.º | No se reintenta: queda en `<módulo>.dead-letter` hasta que alguien lo libere |

La cantidad de reintentos y el TTL inicial son propios de cada módulo y se pueden cambiar con el servicio andando: el Core pasa los mensajes a colas auxiliares, recrea las colas con los valores nuevos y los devuelve.

## API de administración

La usaba el panel web del equipo.

| Endpoint | Parámetros | Qué hace |
|---|---|---|
| `GET /retry_queues` | `module`, `attribute` (`ttl` o `qty`), `value` | Cambia el TTL inicial o la cantidad de reintentos |
| `GET /dead-letter/release` | `module` | Devuelve a la cola del módulo los mensajes de su dead-letter |
| `GET /logs` | `filtro`, `campo`, `offset`, `date` | Lista los mensajes rechazados, de a 10 |
| `GET /authlogin` | `username`, `password` | Inicio de sesión contra el módulo de autenticación |

## Cómo levantarlo

```bash
cp .env.example .env
docker volume create core_data
docker volume create grafana_data
docker volume create prometheus_data
docker volume create rabbitmq_data
docker compose up --build
```

| Servicio | Dirección |
|---|---|
| Core | http://localhost:8000 |
| Panel web | http://localhost:3002 |
| RabbitMQ (administración) | http://localhost:15672 |
| Grafana | http://localhost:3000 |
| Prometheus | http://localhost:9090 |

`rabbitmq/definitions.json` crea la topología y un usuario por módulo, con contraseñas que solo sirven para desarrollo: `<usuario>-dev` (por ejemplo, `admin` / `admin-dev`).

Para probar una entrega completa hace falta algo que responda las verificaciones de token: el ejemplo de [core-mensajeria-auth](https://github.com/matiasfelau/core-mensajeria-auth) alcanza.

## Estructura

```
ar.edu.uade.core/
  app.py               arranque: conexiones, colas y un hilo por consumidor
  brokers/             conexión con RabbitMQ
  queues/              topología, reintentos y consumidor principal
  routes/              API de administración
  utilities/           configuración, logs, cliente RPC y API de gestión de RabbitMQ
rabbitmq/              usuarios, permisos y topología
compose.yaml           Core, panel, proxy, RabbitMQ, Grafana y Prometheus
```

## Limitaciones conocidas

- El Core y los paquetes consumen con confirmación automática: si se caen mientras procesan un mensaje, ese mensaje se pierde. Para usar los reintentos, el módulo destino tiene que consumir su cola con confirmación manual y rechazar con `requeue=false`.
- La API de administración no pide autenticación y cambia estado con `GET`. Estaba pensada para la red del trabajo práctico; no conviene exponerla.
- Agregar un módulo requiere cambiar el código: la lista está en `utilities/Enumerations.py` y en los paquetes.

## Equipo

[@matiasfelau](https://github.com/matiasfelau), [@Maxmart27](https://github.com/Maxmart27), [@Arifb00](https://github.com/Arifb00), [@MolinaTomas](https://github.com/MolinaTomas) y [@Nicolas-Mejia](https://github.com/Nicolas-Mejia), UADE.

Proyecto académico finalizado en noviembre de 2024; el repositorio queda archivado como referencia. Este servicio no tiene una licencia abierta: se puede leer y estudiar, pero no reutilizar sin permiso. Cada paquete tiene la suya.
