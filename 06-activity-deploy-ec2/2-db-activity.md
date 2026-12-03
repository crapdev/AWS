# Actividad: conectar el backend a una base de datos PostgreSQL en RDS

## Objetivo

Crear una base de datos PostgreSQL administrada en Amazon RDS, accesible solo desde tu instancia EC2 con Ubuntu, y conectar a ella el backend que desplegaste.

## Antes de empezar

- Tener funcionando la actividad anterior: el backend corriendo en EC2 (Ubuntu) con Docker.
- Saber cómo lee tu proyecto la conexión: variables del `.env` o `application.properties`.
- Saber el nombre de la base de datos que espera tu proyecto. En esta guía usamos `appdb`.
- En la consola, verificar que estás en la región de tu proyecto, la misma de tu EC2.

> RDS consume créditos por cada hora que está encendida. Al terminar la clase, haz la Parte 7.

## Parte 1: Crear la base de datos (consola)

1. Busca **RDS** en la barra superior y entra al servicio.
2. Haz clic en **Crear base de datos**.
3. Llena el formulario así:

| Sección | Qué elegir |
|---|---|
| Método de creación | **Creación estándar** |
| Opciones del motor | **PostgreSQL** (no Aurora) |
| Plantillas | **Capa gratuita** (Free tier) |
| Identificador de la instancia | `db-<tu-nombre>` |
| Nombre de usuario maestro | `postgres` |
| Administración de credenciales | **Autoadministrado**, y escribe una contraseña. Anótala: no se vuelve a mostrar |
| Clase de instancia | `db.t3.micro` o `db.t4g.micro` |
| Almacenamiento | 20 GiB. Desmarca **Habilitar el escalado automático del almacenamiento** |
| Conectividad | **Conectarse a un recurso informático de EC2** → elige tu instancia `backend-<tu-nombre>` |
| Acceso público | **No** |
| Configuración adicional → Nombre de base de datos inicial | `appdb` (o el nombre que usa tu proyecto) |
| Configuración adicional → Copias de seguridad | Retención: **1 día** |

4. Haz clic en **Crear base de datos**. Si aparece una ventana para conectar con complementos, ciérrala.
5. Espera a que el estado diga **Disponible**. Tarda entre 5 y 15 minutos.
6. Entra a tu base de datos → pestaña **Conectividad y seguridad** y anota el **Punto de enlace** (endpoint). El puerto es `5432`.

> La opción "Conectarse a un recurso informático de EC2" crea sola los grupos de seguridad necesarios: la base de datos solo acepta conexiones desde tu instancia. Por eso no necesita acceso público.

> Si no pones un nombre de base de datos inicial, RDS no crea ninguna: solo existe la base `postgres`, que es la del sistema.

## Parte 2: Revisar la seguridad

1. En tu base de datos → **Conectividad y seguridad** → haz clic en el grupo de seguridad que termina en `rds-ec2-...`.
2. Revisa las **reglas de entrada**.

**Resultado esperado:** una sola regla, en el puerto `5432`. Su origen es otro grupo de seguridad, no una IP.

Esto significa que la base de datos no acepta conexiones desde internet ni desde tu computador: solo desde instancias que tengan ese otro grupo, es decir, tu EC2.

## Parte 3: Probar la conexión desde la EC2

Conéctate a tu instancia con el usuario `ubuntu`, como en la actividad anterior. Luego instala el cliente de PostgreSQL y conéctate:

```bash
sudo apt update -y
sudo apt install -y postgresql-client
psql -h <endpoint> -p 5432 -U postgres -d appdb
```

Escribe la contraseña cuando la pida. Si entras, prueba:

```sql
-- Ver las bases de datos
\l

-- Ver con qué usuario y base estás conectado
\conninfo

-- Ver las tablas (todavía no hay)
\dt

-- Crear una tabla de prueba
CREATE TABLE prueba (id SERIAL PRIMARY KEY, mensaje TEXT);
INSERT INTO prueba (mensaje) VALUES ('hola desde RDS');
SELECT * FROM prueba;

-- Borrar la tabla de prueba
DROP TABLE prueba;

-- Salir
\q
```

**Resultado esperado:** `\conninfo` muestra que estás conectado a `appdb` con SSL, y la tabla de prueba funciona.

## Parte 4: Conectar el backend

1. Dentro de la instancia, entra a la carpeta del proyecto y edita el `.env`:

```bash
cd <repositorio>
nano .env
```

2. Cambia los datos de conexión para que apunten a RDS. Los nombres de las variables dependen de tu proyecto; estos son ejemplos:

**Node:**

```
DB_HOST=<endpoint>
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=<tu-contraseña>
DB_NAME=appdb
```

**Spring Boot:**

```
SPRING_DATASOURCE_URL=jdbc:postgresql://<endpoint>:5432/appdb?sslmode=require
SPRING_DATASOURCE_USERNAME=postgres
SPRING_DATASOURCE_PASSWORD=<tu-contraseña>
```

3. **Activa SSL en la conexión.** RDS con PostgreSQL rechaza conexiones sin cifrar.

- **Spring Boot:** ya queda con el `?sslmode=require` al final de la URL.
- **Node con `pg`:** en la configuración del cliente o del pool, agrega la opción `ssl`:

```js
const pool = new Pool({
  host: process.env.DB_HOST,
  port: process.env.DB_PORT,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME,
  ssl: { rejectUnauthorized: false },
});
```

- **Node con un ORM** (Sequelize, Prisma, TypeORM): busca la opción `ssl` o `sslmode` en su documentación.

> `rejectUnauthorized: false` cifra la conexión, pero no verifica el certificado del servidor. Sirve para clase. En producción se descarga el certificado de AWS y se verifica.

4. **Si tu `docker-compose.yml` tiene un servicio `postgres`**: quítalo o coméntalo, y quita también el `depends_on` que apunta a él. Ahora la base de datos es RDS.

5. Reconstruye y arranca:

```bash
docker compose down
docker compose up -d --build
docker compose logs -f
```

**Resultado esperado:** los logs muestran que el backend se conectó a la base de datos sin errores. En Spring Boot, si usas `spring.jpa.hibernate.ddl-auto=update`, las tablas se crean solas.

## Parte 5: Probar de punta a punta

1. Desde Postman o el navegador, usa un endpoint de tu API que **cree** datos y otro que los **liste**.
2. En la instancia, conéctate otra vez con `psql` (Parte 3) y consulta la tabla:

```sql
\dt
SELECT * FROM <tu_tabla>;
```

**Resultado esperado:** los datos que creaste desde la API aparecen en RDS.

3. Prueba la persistencia: corre `docker compose down` y `docker compose up -d`, y vuelve a listar desde la API.

**Resultado esperado:** los datos siguen ahí, porque ya no viven en un contenedor.

## Parte 6: Administrar desde la consola

En **RDS → Bases de datos**, con la tuya seleccionada:

| Qué quieres hacer | Dónde |
|---|---|
| Ver endpoint y puerto | Pestaña **Conectividad y seguridad** |
| Ver uso de CPU, memoria y conexiones | Pestaña **Monitoreo** |
| Ver los respaldos automáticos | Pestaña **Mantenimiento y copias de seguridad** |
| Cambiar la contraseña | **Modificar** → **Configuración** |
| Apagar temporalmente | **Acciones** → **Detener temporalmente** |
| Encender | **Acciones** → **Iniciar** |
| Eliminar | **Acciones** → **Eliminar** |

> Una base de datos detenida **se vuelve a encender sola a los 7 días** y sigue cobrando. Si no la vas a usar en una semana, elimínala.

## Parte 7: Limpiar

1. **RDS → Bases de datos** → selecciona la tuya → **Acciones** → **Eliminar**.
2. Desmarca **Crear instantánea final**, marca la casilla de confirmación, escribe `delete me` y confirma.
3. Espera a que desaparezca de la lista.
4. Haz la Parte 7 de la actividad de EC2: terminar la instancia y borrar sus recursos.
5. Los grupos de seguridad `rds-ec2-...` y `ec2-rds-...` se pueden borrar cuando la base de datos y la instancia ya no existan.

## Entregable

- Captura de tu base de datos en estado **Disponible**, sin mostrar la contraseña.
- Captura de la regla de entrada del grupo de seguridad de RDS.
- Captura de `\conninfo` desde la EC2.
- Captura de un registro creado desde la API y consultado con `psql`.
- Respuesta a las preguntas de reflexión.

**No incluyas tu contraseña ni tu `.env` en las capturas.**

## Preguntas de reflexión

1. ¿Por qué la base de datos no tiene acceso público? ¿Quién puede conectarse a ella?
2. ¿Qué diferencia hay entre tener PostgreSQL en un contenedor y tenerlo en RDS?
3. Según el modelo de responsabilidad compartida, ¿qué hace AWS por ti en RDS que en EC2 tendrías que hacer tú?
4. ¿Por qué la contraseña va en el `.env` del servidor y no en el código?
5. ¿Por qué RDS exige SSL aunque la base de datos no sea pública?

## Comandos de psql

| Comando | Qué hace |
|---|---|
| `\l` | Lista las bases de datos |
| `\c <base>` | Cambia de base de datos |
| `\conninfo` | Muestra la conexión actual y si usa SSL |
| `\dt` | Lista las tablas |
| `\d <tabla>` | Muestra la estructura de una tabla |
| `\du` | Lista los usuarios |
| `\q` | Sale de psql |

## Errores frecuentes

| Problema | Causa | Solución |
|---|---|---|
| La conexión se queda esperando y falla por tiempo | El grupo de seguridad no deja pasar a tu EC2 | Revisar que creaste la base con "Conectarse a un recurso informático de EC2" y elegiste tu instancia |
| `no pg_hba.conf entry ... no encryption` | El backend se conecta sin SSL | Agregar `?sslmode=require` (Spring) o `ssl: { rejectUnauthorized: false }` (Node) |
| `password authentication failed for user` | Usuario o contraseña incorrectos | Revisar el usuario `postgres`; la contraseña se cambia en **Modificar** |
| `database "appdb" does not exist` | No pusiste un nombre de base de datos inicial | Conectarte con `-d postgres` y crearla: `CREATE DATABASE appdb;` |
| `could not translate host name` | Endpoint mal copiado | Copiarlo otra vez desde **Conectividad y seguridad** |
| `psql: command not found` | Falta el cliente | `sudo apt install -y postgresql-client` |
| `self-signed certificate in certificate chain` (Node) | El cliente verifica el certificado de AWS | Usar `ssl: { rejectUnauthorized: false }` para clase |
| El backend sigue usando el contenedor `postgres` | No se quitó del `docker-compose.yml` | Quitar el servicio y su `depends_on`, y reconstruir |
| No te deja conectarte desde tu computador | La base de datos no es pública, a propósito | Conectarte desde la EC2 |
| La opción "Capa gratuita" no aparece | Elegiste Aurora PostgreSQL | Elegir **PostgreSQL** a secas |