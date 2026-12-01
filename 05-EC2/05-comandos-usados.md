# Comandos usados en el taller de EC2

Todos los comandos en el orden en que se corrieron, con una explicación corta. Se corren **en mi computador**, salvo los de la Parte 6, que se corren **dentro de la instancia** por SSH.

---

## Parte 1: Reconocer el terreno

```bash
aws sts get-caller-identity
```
Muestra con qué usuario y cuenta estoy trabajando.

```bash
aws configure get region
```
Muestra la región configurada (`us-east-2`).

```bash
aws iam get-instance-profile --instance-profile-name ec2-lector-s3
```
Confirma que el perfil de instancia existe y que tiene adentro el rol `ec2-lector-s3`.

```bash
aws ssm get-parameters --names /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 --query "Parameters[0].Value" --output text
```
Busca el ID de la AMI más reciente de Amazon Linux 2023 en la región (`ami-07c7e8b60dec8165c`).

```bash
aws ec2 describe-vpcs --filters Name=isDefault,Values=true --query "Vpcs[].VpcId" --output text
```
Busca el ID de la VPC por defecto.

---

## Parte 2: Par de llaves

```bash
aws ec2 create-key-pair --key-name clave-cristian --query "KeyMaterial" --output text > clave-cristian.pem
```
Crea el par de llaves en AWS y guarda la llave privada en `clave-cristian.pem`. AWS la entrega una sola vez.

```bash
chmod 400 clave-cristian.pem
```
Deja el archivo para que solo yo lo pueda leer. Sin esto, SSH rechaza la llave.

```bash
aws ec2 describe-key-pairs --key-names clave-cristian
```
Confirma que el par de llaves existe en AWS.

---

## Parte 3: Security group

```bash
aws ec2 create-security-group --group-name seb-cristian --description "HTTP abierto y SSH solo desde mi IP" --query "GroupId" --output text
```
Crea el security group (el firewall de la instancia) y devuelve su ID (`sg-0fd9e59e1a2a2acbb`).

```bash
curl -s https://checkip.amazonaws.com
```
Muestra la IP pública **de mi computador** (`161.10.131.246`), no la de la instancia.

```bash
aws ec2 authorize-security-group-ingress --group-id sg-0fd9e59e1a2a2acbb --protocol tcp --port 80 --cidr 0.0.0.0/0
```
Abre el puerto 80 (HTTP) para todo internet, para que cualquiera vea la página.

```bash
aws ec2 authorize-security-group-ingress --group-id sg-0fd9e59e1a2a2acbb --protocol tcp --port 22 --cidr 161.10.131.246/32
```
Abre el puerto 22 (SSH) solo para mi IP. El `/32` significa "esta única IP".

```bash
aws ec2 describe-security-groups --group-ids sg-0fd9e59e1a2a2acbb --query "SecurityGroups[].IpPermissions[].[FromPort,IpRanges[0].CidrIp]" --output table
```
Muestra las reglas del security group en una tabla (evidencia del paso 12).

---

## Parte 4: Lanzar la instancia

```bash
cat > inicio.sh << 'EOF'
#!/bin/bash
dnf install -y httpd
systemctl enable --now httpd
echo "<h1>Hola desde mi instancia EC2, soy cristian</h1>" > /var/www/html/index.html
EOF
```
Crea el script de arranque: instala Apache, lo enciende y publica la página. Se ejecuta una sola vez, en el primer arranque.

```bash
aws ec2 run-instances --image-id ami-07c7e8b60dec8165c --instance-type t3.micro --key-name clave-cristian --security-group-ids sg-0fd9e59e1a2a2acbb --iam-instance-profile Name=ec2-lector-s3 --user-data file://inicio.sh --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=web-cristian}]" --query "Instances[0].InstanceId" --output text
```
Lanza la instancia con la AMI, el tamaño, la llave, el firewall, el rol, el script y el nombre. Devuelve su ID (`i-0d31ff5a7bb7a0800`).

```bash
aws ec2 describe-instances --instance-ids i-0d31ff5a7bb7a0800 --query "Reservations[0].Instances[0].State.Name" --output text
```
Pregunta **una vez** en qué estado está la instancia (`pending`, `running`, `stopped`...).

```bash
aws ec2 wait instance-running --instance-ids i-0d31ff5a7bb7a0800
```
Espera solo hasta que la instancia esté `running`. No muestra nada; cuando vuelve el prompt, ya está encendida.

```bash
aws ec2 describe-instances --instance-ids i-0d31ff5a7bb7a0800 --query "Reservations[0].Instances[0].PublicIpAddress" --output text
```
Muestra la IP pública **de la instancia** (`3.139.76.14`).

---

## Parte 5: Probar el servidor web

```bash
curl http://3.139.76.14
```
Pide la página a la instancia desde la terminal. También se abre en el navegador con `http://` (no `https://`).

---

## Parte 6: Entrar y probar el rol

```bash
ssh -i clave-cristian.pem ec2-user@3.139.76.14
```
Se conecta a la instancia por SSH con la llave privada. En Amazon Linux el usuario es `ec2-user`.

**Desde aquí, los comandos se corren dentro de la instancia:**

```bash
aws sts get-caller-identity
```
Muestra que la instancia trabaja como el rol `ec2-lector-s3` y no como mi usuario.

```bash
aws s3 cp s3://reportes-cristian-05/reporte.txt -
```
Lee `reporte.txt` y lo muestra en pantalla (el `-` final). **Funciona**, porque el rol tiene `s3:GetObject`.

```bash
aws s3 ls s3://reportes-cristian-05
```
Intenta listar el bucket. **Falla** con `AccessDenied`: el rol no tiene `s3:ListBucket`.

```bash
aws iam list-users
```
Intenta listar los usuarios de IAM. **Falla** con `AccessDenied`: el rol no tiene permisos de IAM.

```bash
exit
```
Sale de la instancia y vuelve a mi computador.

---

## Parte 7: Estados de la instancia

```bash
aws ec2 stop-instances --instance-ids i-0d31ff5a7bb7a0800
```
Apaga la instancia. No se borra: el disco y la configuración se mantienen.

```bash
aws ec2 wait instance-stopped --instance-ids i-0d31ff5a7bb7a0800
```
Espera hasta que la instancia quede `stopped`.

```bash
aws ec2 start-instances --instance-ids i-0d31ff5a7bb7a0800
```
Vuelve a encender la instancia.

```bash
aws ec2 wait instance-running --instance-ids i-0d31ff5a7bb7a0800
```
Espera hasta que vuelva a estar `running`.

```bash
aws ec2 describe-instances --instance-ids i-0d31ff5a7bb7a0800 --query "Reservations[0].Instances[0].PublicIpAddress" --output text
```
Muestra la IP pública nueva (`3.129.12.160`), distinta a la del primer encendido.

---

## Parte 8: Eliminar

```bash
aws ec2 terminate-instances --instance-ids i-0d31ff5a7bb7a0800
```
Elimina la instancia para siempre. A diferencia de `stop`, no se puede volver atrás.

```bash
aws ec2 delete-security-group --group-id sg-0fd9e59e1a2a2acbb
```
**Reto:** corrido antes de tiempo falla con `DependencyViolation`, porque la instancia todavía usa el grupo.

```bash
aws ec2 wait instance-terminated --instance-ids i-0d31ff5a7bb7a0800
```
Espera hasta que la instancia quede `terminated`.

```bash
aws ec2 delete-security-group --group-id sg-0fd9e59e1a2a2acbb
```
Ahora sí borra el security group, porque nadie lo usa.

```bash
aws ec2 delete-key-pair --key-name clave-cristian
```
Borra el par de llaves en AWS.

```bash
rm clave-cristian.pem
```
Borra la llave privada de mi computador.

```bash
aws ec2 describe-instances --query "Reservations[].Instances[].[InstanceId,State.Name]" --output table
```
Lista las instancias para confirmar que ninguna está en `running` ni `stopped`.

### Limpieza de la actividad de roles

```bash
aws iam remove-role-from-instance-profile --instance-profile-name ec2-lector-s3 --role-name ec2-lector-s3
```
Saca el rol del perfil de instancia.

```bash
aws iam delete-instance-profile --instance-profile-name ec2-lector-s3
```
Borra el perfil de instancia, que ya quedó vacío.

```bash
aws iam delete-role-policy --role-name ec2-lector-s3 --policy-name leer-reportes
```
Borra la política en línea del rol.

```bash
aws iam delete-role --role-name ec2-lector-s3
```
Borra el rol. AWS solo lo deja cuando no está en ningún perfil y no tiene políticas.

```bash
aws s3 rb s3://reportes-cristian-05 --force
```
Borra el bucket. `--force` primero borra los archivos adentro (`reporte.txt`).

---

## Errores que me salieron y qué los causó

| Error | Causa | Solución |
|---|---|---|
| `Found invalid choice 'authorize--security-group-ingress'` | Dos guiones después de `authorize` | `authorize-security-group-ingress` |
| `Unknown options: --protocport, 80` | Se juntaron `--protocol tcp` y `--port` | `--protocol tcp --port 80` |
| `Unknown options` con `-output` | Faltó un guion | `--output` |
| `error de sintaxis cerca del elemento inesperado 'newline'` | Copié `<id>` tal cual; bash lee `<` y `>` como redirección | Reemplazar todo lo que está entre `< >` por el valor real |
| La página no cargaba | Usé mi IP (`161.10.131.246`) en vez de la de la instancia | Usar la IP de `describe-instances` |
| `DependencyViolation` al borrar el security group | La instancia seguía en `shutting-down` | Esperar con `wait instance-terminated` |
