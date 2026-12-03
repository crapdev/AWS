# Actividad 06: TaskFlowSPA en AWS (EC2 + RDS)

Aplicación de gestión de tareas (SPA) desplegada en **Amazon EC2** con Docker y conectada a una base de datos **Amazon RDS for PostgreSQL**.

- **Front:** JavaScript + Vite + Tailwind, servido con nginx.
- **Back:** Java 21 + Spring Boot, con autenticación **JWT**.
- **Base de datos:** PostgreSQL (en Docker para desarrollo, RDS en AWS).
- **Código del proyecto:** [crapdev/aws-workshop](https://github.com/crapdev/aws-workshop) (ahí están el `docker-compose.yml`, el `.env.example` y el `DEPLOY.md` con los endpoints de la API).

Esta carpeta contiene las guías de los dos talleres y las evidencias:

| Archivo | Contenido |
|---|---|
| [activity.md](activity.md) | Taller 1: desplegar el backend dockerizado en EC2 |
| [2-db-activity.md](2-db-activity.md) | Taller 2: conectar el backend a PostgreSQL en RDS |
| [public/](public/) | Capturas de evidencia |

## Arquitectura

```mermaid
flowchart LR
    U[Navegador] -->|HTTP :80| F[front<br/>nginx]
    U -->|HTTP :8080| B[back<br/>Spring Boot]
    F -->|/api/*| B
    B -->|5432 + SSL| R[(RDS PostgreSQL<br/>appdb)]

    subgraph EC2 [EC2 Ubuntu · Docker Compose]
        F
        B
    end
```

- El front y el back corren como contenedores (`taskflow-front` y `taskflow-back`) en la misma EC2.
- nginx reenvía `/api/...` al back, así el front no necesita conocer la IP del servidor.
- La RDS **no es pública**: solo acepta conexiones en el puerto 5432 desde el grupo de seguridad de la EC2.

---

# Taller 1: Desplegar un backend dockerizado en EC2

Guía: [activity.md](activity.md)

## Configuración usada

| Parámetro | Valor |
|---|---|
| Región | `us-east-2` (Ohio) |
| AMI | Ubuntu (la guía usa Amazon Linux 2023; ver diferencias abajo) |
| Tipo de instancia | `t3.small` (Java necesita más memoria que `t3.micro`) |
| Almacenamiento | 20 GiB |
| Puertos abiertos | 22 (solo mi IP), 80 y 8080 (`0.0.0.0/0`) |
| Despliegue | `git clone` de `aws-workshop` + `.env` creado a mano + `docker compose up -d --build` |

### Diferencias con la guía por usar Ubuntu

| Guía (Amazon Linux 2023) | Lo que se usó (Ubuntu) |
|---|---|
| Usuario `ec2-user` | Usuario `ubuntu` |
| `sudo dnf install ...` | `sudo apt install ...` |
| `sudo usermod -aG docker ec2-user` | `sudo usermod -aG docker ubuntu` |
| Solo se abre el puerto de la API | Además del 8080 se abrió el 80, porque el front (nginx) también corre en la instancia |

## Evidencias

### URL de la API funcionando

`http://18.225.175.190:8080/api/health` → `{"status":"UP"}`

> La instancia ya fue terminada al finalizar el taller, por lo que la URL no responde actualmente.

### Respuesta de la API en el navegador

![Respuesta de la API](public/API.png)

### Front funcionando

`http://18.225.175.190` (puerto 80, servido por nginx).

![Front en EC2](public/front.png)

### `docker compose ps` dentro de la instancia

Los dos contenedores en estado `Up`: `taskflow-back` en el puerto 8080 y `taskflow-front` en el 80.

![docker compose ps](public/running.png)

### Reglas de entrada del grupo de seguridad

> **Captura pendiente:** guardar como `public/ec2-security-group.png` y agregarla aquí.

## Pregunta de la Parte 6

**1. Detén la instancia, enciéndela de nuevo y compara la IP pública. ¿Cambió?**

Sí. La IP pública que AWS asigna automáticamente no es fija: se libera cuando la instancia se detiene y se asigna una nueva cuando vuelve a iniciar. Para tener una IP que no cambie se debe usar una **IP elástica** (Elastic IP).

> **Capturas pendientes:** IP antes de detener (`public/ip-antes.png`) e IP después de iniciar (`public/ip-despues.png`).

**2. Vuelve a probar tu API con la IP nueva. ¿Responde sola?**

Sí, responde usando la IP nueva sin tener que entrar a la instancia. Docker quedó habilitado para arrancar con el sistema, y cada servicio del `docker-compose.yml` tiene `restart: unless-stopped`, así que los contenedores se levantan solos al encender la EC2. Lo único que cambia es la dirección que hay que usar.

---

# Taller 2: Conectar el backend a PostgreSQL en RDS

Guía: [2-db-activity.md](2-db-activity.md)

## Configuración usada

| Parámetro | Valor |
|---|---|
| Motor | PostgreSQL 18 (RDS, no Aurora) |
| Identificador | `first-database` |
| Plantilla / clase | Capa gratuita · `db.t4g.micro` |
| Almacenamiento | 20 GiB |
| Acceso público | No |
| Conectividad | Conectada a la EC2 con "Conectarse a un recurso informático de EC2" |
| Base de datos | `appdb` (usuario `postgres`) |
| Conexión del back | `jdbc:postgresql://<endpoint>:5432/appdb?sslmode=require` |

Las tablas `users` y `tasks` las creó Spring Boot automáticamente al arrancar (`spring.jpa.hibernate.ddl-auto=update`), y el usuario administrador se crea solo a partir de las variables del `.env`.

## Evidencias

### Base de datos en estado Disponible

> **Captura pendiente:** guardar como `public/rds-disponible.png` y agregarla aquí.

### Regla de entrada del grupo de seguridad de RDS

Una sola regla en el puerto `5432` cuyo origen es el grupo de seguridad de la EC2, no una IP.

> **Captura pendiente:** guardar como `public/rds-security-group.png` y agregarla aquí.

### `\conninfo` desde la EC2

Conectado a `appdb` con SSL (TLSv1.3), a través de la IP privada de la base de datos (`172.31.13.108`).

El aviso `psql major version 16, server major version 18` aparece porque Ubuntu 24.04 instala el cliente 16; para estas consultas no afecta.

![conninfo](public/conninfo.png)

### Registro creado desde la API y consultado con `psql`

Desde la app se registró el usuario `despliege@gmail.com` y se creó la tarea "primera tareaa en despliege". Al consultar con `psql` aparecen en las tablas `users` y `tasks` de RDS.

> **Captura pendiente:** registro creado desde la app (`public/rds-registro-app.png`).

![Consulta con psql](public/parte5.png)

## Preguntas de reflexión

**1. ¿Por qué la base de datos no tiene acceso público? ¿Quién puede conectarse a ella?**

Porque la base de datos guarda la información más sensible de la aplicación (usuarios y contraseñas cifradas) y no tiene por qué ser alcanzable desde internet: si fuera pública, cualquiera podría intentar conectarse o adivinar la contraseña. Solo el backend necesita hablar con ella.

Puede conectarse únicamente lo que tenga el grupo de seguridad de la EC2: la regla del grupo de RDS permite el puerto 5432 solo desde ese grupo. Por eso no me pude conectar desde mi computador y tuve que usar `psql` dentro de la EC2. En `\conninfo` se ve que la conexión usa una IP privada de la VPC.

**2. ¿Qué diferencia hay entre tener PostgreSQL en un contenedor y tenerlo en RDS?**

| PostgreSQL en contenedor | RDS |
|---|---|
| Los datos viven en un volumen de Docker dentro del servidor; si se borra el volumen o el servidor, se pierden | Los datos viven fuera de la EC2; puedo hacer `docker compose down` o incluso terminar la instancia y los datos siguen ahí |
| Yo me encargo de las copias de seguridad, actualizaciones y monitoreo | AWS hace copias automáticas, aplica parches y ofrece métricas en la consola |
| Comparte CPU y memoria con la aplicación | Tiene sus propios recursos dedicados |
| Útil para desarrollo local | Pensado para producción |

En este proyecto usamos los dos: el contenedor para desarrollar en local (perfil `local`) y RDS en AWS.

**3. Según el modelo de responsabilidad compartida, ¿qué hace AWS por ti en RDS que en EC2 tendrías que hacer tú?**

En RDS, AWS se encarga de:
- El hardware y el sistema operativo del servidor de base de datos.
- Instalar PostgreSQL y aplicar los parches y actualizaciones.
- Las copias de seguridad automáticas y la restauración.
- El cifrado del almacenamiento (en la configuración aparecía "Cifrado: Habilitado").
- El monitoreo (CPU, memoria, conexiones) y la opción de alta disponibilidad (Multi-AZ).

Si instalara PostgreSQL directamente en una EC2, todo eso sería mi responsabilidad. Aun usando RDS, yo sigo siendo responsable de mis datos, de las contraseñas, de las reglas del grupo de seguridad, de usar SSL en la conexión y de quién tiene acceso.

**4. ¿Por qué la contraseña va en el `.env` del servidor y no en el código?**

- El repositorio es **público** en GitHub: si la contraseña estuviera en el código, cualquiera podría leerla, y quedaría guardada en el historial de git aunque luego se borrara.
- El `.env` está en el `.gitignore`, así que nunca se sube. Se crea a mano en cada servidor.
- Cada entorno usa sus propios valores sin cambiar el código: en local apunta al PostgreSQL de Docker y en la EC2 apunta a RDS.
- Si la contraseña se filtra, se cambia en el `.env` y se reinicia, sin tocar el código ni volver a publicar.

Por la misma razón, el secreto del JWT y las credenciales del administrador también están en el `.env`.

**5. ¿Por qué RDS exige SSL aunque la base de datos no sea pública?**

Porque "no ser pública" solo controla **quién puede conectarse**, pero no protege **lo que viaja** por la red. Sin SSL, el usuario, la contraseña y los datos de las consultas irían en texto plano dentro de la red de AWS, y cualquiera con acceso a esa red podría leerlos o modificarlos. SSL cifra la conexión (en `\conninfo` se veía TLSv1.3).

Es una capa más de seguridad (defensa en profundidad): el grupo de seguridad limita el acceso y SSL protege la información en tránsito. Por eso la URL de conexión del back termina en `?sslmode=require`.

---

## Limpieza

Al terminar los talleres se eliminaron todos los recursos para no generar costos:

- Base de datos RDS `first-database` eliminada (sin instantánea final ni copias retenidas).
- Instancia EC2 terminada (junto con su volumen).
- Grupos de seguridad `launch-wizard-1`, `ec2-rds-...` y `rds-ec2-...` borrados.
- Par de claves eliminado.

---

## Capturas pendientes

Las guías piden estas evidencias y todavía no están en `public/`:

- [ ] Reglas de entrada del grupo de seguridad de la EC2 → `public/ec2-security-group.png`
- [ ] IP pública antes de detener y después de iniciar → `public/ip-antes.png`, `public/ip-despues.png`
- [ ] RDS en estado Disponible → `public/rds-disponible.png`
- [ ] Regla de entrada del grupo de seguridad de RDS → `public/rds-security-group.png`
- [ ] Registro creado desde la app → `public/rds-registro-app.png`
