# Evidencia: tu primer servidor en EC2

- **Estudiante:** Cristian
- **Fecha:** 2026-11-30
- **Región:** `us-east-2`
- **AMI:** `ami-07c7e8b60dec8165c` (Amazon Linux 2023)
- **Par de llaves:** `clave-cristian`
- **Security group:** `seb-cristian` (`sg-0fd9e59e1a2a2acbb`)
- **Instancia:** `web-cristian` (`i-0d31ff5a7bb7a0800`), tipo `t3.micro`
- **Perfil de instancia:** `ec2-lector-s3`
- **Bucket:** `reportes-cristian-05` (con `reporte.txt`)

---

## Script de arranque: `inicio.sh`

Se ejecuta una sola vez, cuando la instancia arranca por primera vez. Instala Apache, lo deja encendido y publica la página.

```bash
#!/bin/bash
dnf install -y httpd
systemctl enable --now httpd
echo "<h1>Hola desde mi instancia EC2, soy cristian</h1>" > /var/www/html/index.html
```

---

## Paso 12: Reglas del security group

Quedaron dos reglas: el puerto 80 (HTTP) abierto a todo internet con `0.0.0.0/0`, y el puerto 22 (SSH) solo para mi IP, `161.10.131.246/32`.

![Paso 12](public/12.png)

---

## Paso 16: IP pública de la instancia

La instancia quedó en `running` y AWS le asignó la IP pública `3.139.76.14`.

![Paso 16](public/16.png)

---

## Paso 17: Página web en el navegador

Al abrir `http://3.139.76.14` aparece la página que publicó el script de arranque. Se usa `http` y no `https` porque solo se abrió el puerto 80, por eso el navegador marca "No es seguro".

![Paso 17](public/17.png)

---

## Paso 20: Identidad dentro de la instancia

Dentro de la instancia, `aws sts get-caller-identity` responde con `assumed-role/ec2-lector-s3/i-0d31ff5a7bb7a0800`. La instancia trabaja con el rol, no con mi usuario, y nunca se corrió `aws configure` adentro.

![Paso 20](public/20.png)

---

## Pasos 21 y 22: Leer el archivo sí, listar el bucket no

- **Paso 21:** `aws s3 cp s3://reportes-cristian-05/reporte.txt -` funciona y muestra el contenido del archivo.
- **Paso 22:** `aws s3 ls s3://reportes-cristian-05` falla con `AccessDenied`, porque el rol no tiene `s3:ListBucket`.

![Pasos 21 y 22](public/21-22.png)

---

## Paso 23: Listar usuarios de IAM

`aws iam list-users` falla con `AccessDenied`, porque el rol no tiene ningún permiso sobre IAM.

![Paso 23](public/23.png)

---

## Paso 27: La IP cambió al apagar y encender

| Momento | IP pública |
|---|---|
| Paso 16 (primer encendido) | `3.139.76.14` |
| Paso 26 (después de apagar y encender) | `3.129.12.160` |

![Paso 27](public/27.png)

---

## Reto: borrar el security group antes de tiempo

Con la instancia todavía en `shutting-down`, borrar el security group falló con:

```
An error occurred (DependencyViolation) when calling the DeleteSecurityGroup operation: resource sg-0fd9e59e1a2a2acbb has a dependent object
```

AWS no deja borrar el grupo mientras una instancia lo use. Después de `aws ec2 wait instance-terminated` sí se pudo borrar.

---

## Paso 31: No quedan instancias

Después de borrar la llave `.pem` local, la lista de instancias sale vacía: no queda ninguna en `running` ni en `stopped`.

![Paso 31](public/31.png)

---

## Preguntas de reflexión

**1. En el paso 20, la instancia responde con un rol y no con un usuario. ¿De dónde sacó esas credenciales si nunca corriste `aws configure`?**

Del perfil de instancia `ec2-lector-s3` que se le puso al lanzarla. AWS le entrega a la instancia credenciales temporales del rol a través de un servicio interno de metadatos, y el AWS CLI las busca ahí solo. Esas credenciales vencen y se renuevan automáticamente, así que no hay ninguna llave guardada en la máquina.

**2. ¿Por qué el puerto 80 puede estar abierto a todo internet y el 22 no?**

Por el 80 se sirve la página web, que es pública: cualquiera la tiene que poder ver. El 22 es SSH, la puerta para administrar el servidor desde adentro. Si quedara abierto para todos, cualquiera podría intentar entrar probando llaves o aprovechando una falla. Por eso solo se deja abierto para mi IP con `/32`.

**3. La instancia pudo leer `reporte.txt` pero no listar el bucket. ¿Dónde se decidió eso?**

En la política de permisos del rol, `leer-reportes`. Solo permite `s3:GetObject` sobre `reportes-cristian-05/*`, que sirve para leer un archivo si ya sabes cómo se llama. Para listar hace falta `s3:ListBucket`, y como no está en la política, AWS lo niega.

**4. ¿Por qué cambió la IP pública al apagar y encender? ¿Qué problema traería eso en un sitio web real?**

La IP pública no es de la instancia, AWS la presta mientras está encendida. Al apagarla la devuelve, y al encender le asigna otra. En un sitio real, el dominio apuntaría a la IP vieja y la página dejaría de cargar hasta que alguien actualice el DNS. Para eso existen las IP elásticas (fijas) o poner el sitio detrás de un balanceador de carga.

**5. EC2 es infraestructura como servicio (IaaS). En esta práctica, ¿qué fue responsabilidad tuya y qué fue responsabilidad de AWS?**

**Mía:** elegir el sistema operativo (AMI) y el tamaño, configurar el firewall (security group), cuidar la llave `.pem`, instalar y configurar Apache, la página, los permisos del rol, y apagar y borrar todo al terminar.
**De AWS:** el centro de datos, el hardware físico, la electricidad, la red, la virtualización, y que la máquina esté disponible cuando la pido.

**6. Para tener este mismo servidor en una oficina, sin la nube, ¿qué habrías tenido que comprar y configurar?**

Un servidor físico, un router y un firewall, una IP pública fija contratada con el proveedor de internet, una UPS para los cortes de luz, y un lugar con buena ventilación. Además habría que instalar el sistema operativo a mano, configurar la red y el reenvío de puertos, y hacerse cargo del mantenimiento y los repuestos. Con EC2 todo eso lo resolví en unos minutos con comandos.

---

## Criterios de evaluación

| Criterio | Cumple |
|---|---|
| La instancia responde por HTTP con la página propia | ✅ |
| El puerto 22 solo está abierto para su IP | ✅ |
| La instancia usa el rol y no tiene llaves configuradas | ✅ |
| Se evidencia una acción permitida y dos denegadas desde la instancia | ✅ |
| Se evidencia el cambio de IP al apagar y encender | ✅ |
| La evidencia no expone el `.pem` ni ninguna clave | ✅ |
| No quedaron instancias, security groups, llaves, roles ni buckets de la actividad | ✅ |
| Las preguntas están respondidas con sus propias palabras | ✅ |
