# Práctica 3: Creación de una base de datos en una instancia Amazon RDS

- **Módulo:** Administración de Bases de Datos y Almacenamiento en la Nube (ABDAN)
- **Unidad de Trabajo:** UT3. Servicios administrados de bases de datos relacionales

---

## Introducción

En las prácticas anteriores éramos nosotros quienes instalábamos y administrábamos el servidor de bases de datos dentro de una instancia EC2. En esta práctica daremos el salto a un servicio **administrado**: **Amazon RDS**. AWS se encarga de instalar el motor, aplicar parches, hacer copias de seguridad y mantener el servidor; nosotros solo elegimos la configuración y trabajamos con la base de datos.

La práctica tiene dos partes:

1. **Parte 1:** Crearemos desde la consola una instancia RDS MySQL con **acceso público** y nos conectaremos desde el ordenador del aula, con el cliente `mysql` y con **DBeaver** mediante una conexión **SSL**. También haremos **instantáneas** manuales desde la consola y desde la AWS CLI. La infraestructura es deliberadamente sencilla (usamos la VPC por defecto) para centrarnos en los conceptos de RDS.
2. **Parte 2:** Desplegaremos con **Terraform** otra instancia RDS, esta vez **sin acceso público**, junto con la instancia EC2 desde la que nos conectaremos a ella.

### Objetivos

- Crear una instancia **Amazon RDS for MySQL** desde la consola de AWS y conocer sus principales opciones de configuración.
- Conectarse a RDS mediante **SSL/TLS** verificando el certificado del servidor.
- Configurar las **copias de seguridad automáticas** y crear **instantáneas manuales** desde la consola y la AWS CLI.
- Conectar una instancia RDS privada con una instancia EC2 mediante **grupos de seguridad** que se referencian entre sí.
- Desplegar con **Terraform** una instancia RDS privada y la instancia EC2 que accede a ella.

---

## Parte 1: Instancia RDS de acceso público

### Arquitectura

```mermaid
flowchart LR
    PC["Ordenador del aula\n(cliente mysql · DBeaver)"]

    subgraph VPC["VPC por defecto"]
        subgraph AZ["Zona de disponibilidad"]
            RDS[("database-1\nRDS MySQL · db.t4g.micro\nAcceso público")]
        end
    end

    PC -- "MySQL + SSL (3306)\nSecurity Group mysql" --> RDS
```

### Creación de la instancia

1. Desde la consola de AWS, abre el servicio **RDS** y haz clic en **Databases** en el panel de la izquierda.

2. Comprueba que no hay ninguna base de datos creada y pulsa el botón naranja **Create database**.

3. Elige el método **Full configuration** (creación estándar) y configura las siguientes opciones:

    | Sección | Opción | Valor |
    | :--- | :--- | :--- |
    | **Engine options** | Engine type | **MySQL** |
    | | Engine version | La que se ofrece por defecto |
    | **Templates** | | **Free tier** |
    | **Availability and durability** | Deployment options | **Single DB instance** (sin instancias en espera) |
    | **Settings** | DB instance identifier | `database-1` |
    | | Master username | `admin` |
    | | Credentials management | **Self managed** |
    | | Master password | Una contraseña robusta elegida por ti |
    | **Instance configuration** | DB instance class | **Burstable classes** → `db.t4g.micro` |
    | **Storage** | Storage type / Allocated storage | `gp3` / `20 GiB` (valores por defecto) |
    | | Storage autoscaling | **Habilitado**, umbral máximo `1000 GiB` |

    !!! warning "Una sola instancia"
        Una instancia única, sin réplica en espera (*standby*) en otra zona de disponibilidad, **no ofrece alta disponibilidad**: si la zona falla, la base de datos deja de estar disponible. Para un laboratorio es suficiente; en producción usaríamos un despliegue **Multi-AZ**.

    !!! note "Contraseña gestionada por nosotros"
        En esta práctica escribimos la contraseña del usuario `admin` a mano. Más adelante la gestionaremos de forma más segura con **AWS Secrets Manager**, que genera la contraseña, la almacena cifrada y la rota automáticamente. Ten en cuenta que la contraseña no puede contener los caracteres `/`, `'`, `"` ni `@`.

4. En la sección **Connectivity**:

    | Opción | Valor |
    | :--- | :--- |
    | Compute resource | **Don't connect to an EC2 compute resource** |
    | Network type | **IPv4** |
    | Virtual private cloud (VPC) | **Default VPC** |
    | DB subnet group | `default` |
    | Public access | **Yes** |
    | VPC security group | **Choose existing** → `mysql` (elimina el grupo `default`) |

    !!! important "Grupo de seguridad `mysql`"
        Necesitas un grupo de seguridad que permita el tráfico entrante al puerto **3306**. Si no lo tienes de prácticas anteriores, créalo en **EC2 → Security Groups** dentro de la VPC por defecto, con el nombre `mysql` y una regla de entrada **MYSQL/Aurora (TCP 3306)** con origen **Anywhere-IPv4** (`0.0.0.0/0`).

        Ya sabemos que abrir la base de datos a todo Internet no es una buena práctica. Lo correcto sería limitar el origen a la IP pública del aula (`X.X.X.X/32`) o a una subred concreta.

5. En **Database authentication** elige **Password authentication**. Probaremos otros métodos (autenticación IAM) más adelante.

6. Despliega **Additional configuration** y, en **Initial database name**, escribe `practica3`. Así RDS creará una base de datos vacía con ese nombre al crear la instancia.

7. Revisa la sección **Backup**. Por defecto, RDS realiza **copias de seguridad automáticas diarias** que se conservan durante **7 días**. Desde aquí (o editando la instancia más adelante con **Modify**) puedes cambiar:

    - **Backup retention period:** número de días (1–35) que se conservan las copias automáticas.
    - **Backup window:** franja horaria (en UTC) en la que se hace la copia diaria. Elige, por ejemplo, **Choose a window** con inicio a las `02:00` y duración `0.5` horas.
    - **Backup replication:** permite replicar las copias en **otra región** de AWS para aumentar la tolerancia a fallos ante un desastre regional.

    !!! note "¿Por qué de madrugada?"
        Para crear una instantánea, RDS tiene que congelar brevemente la actividad de E/S del disco (en instancias Single-AZ), lo que puede hacer que algunas peticiones se retrasen o incluso fallen. Por eso conviene programar las copias en las horas de menor uso de la aplicación, normalmente por la noche.

8. Deja el resto de opciones (cifrado, monitorización, mantenimiento...) con sus valores por defecto, no actives ninguna opción adicional (ElastiCache, RDS Proxy) y pulsa **Create database**.

    La creación tarda varios minutos. Espera a que el estado de la instancia pase a **Available**.

9. Haz clic en la instancia `database-1` y, en la pestaña **Connectivity & security**, anota:

    - **Endpoint** (punto de acceso), con el formato `database-1.xxxxxxxxxxxx.us-east-1.rds.amazonaws.com`.
    - **Port** (`3306`).
    - **Availability Zone**.
    - **VPC**.

### Conexión SSL desde el cliente `mysql` y carga de datos

Las conexiones a RDS se pueden cifrar con SSL/TLS. Para que el cliente pueda **verificar** que realmente se conecta al servidor de RDS (y no a un impostor), necesita el **certificado raíz** de la autoridad de certificación de RDS para la región.

1. En el ordenador del aula, descarga el paquete de certificados de la región `us-east-1`:

    ```bash
    wget https://truststore.pki.rds.amazonaws.com/us-east-1/us-east-1-bundle.pem
    ```

    !!! tip "Otras regiones"
        Si tu instancia está en otra región, sustituye `us-east-1` en la URL. También existe un paquete global válido para todas las regiones: `https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem`.

2. Descarga y descomprime la base de datos de ejemplo **world**, que contiene países, ciudades e idiomas:

    ```bash
    wget https://downloads.mysql.com/docs/world-db.tar.gz
    tar -xzf world-db.tar.gz
    ```

3. Guarda el endpoint en una variable para no tener que escribirlo cada vez:

    ```bash
    RDS1=database-1.xxxxxxxxxxxx.us-east-1.rds.amazonaws.com
    ```

4. Ejecuta el script `world.sql` contra la instancia RDS mediante una conexión SSL con verificación del certificado y del nombre del servidor:

    ```bash
    mysql -h $RDS1 -u admin -p \
          --ssl-mode=VERIFY_IDENTITY --ssl-ca=us-east-1-bundle.pem \
          < world-db/world.sql
    ```

5. Conéctate de forma interactiva y comprueba el resultado:

    ```bash
    mysql -h $RDS1 -u admin -p --ssl-mode=VERIFY_IDENTITY --ssl-ca=us-east-1-bundle.pem world
    ```

    ```sql
    SHOW DATABASES;
    SHOW TABLES;

    SELECT COUNT(*) FROM country;          -- 239
    SELECT COUNT(*) FROM city;             -- 4079
    SELECT COUNT(*) FROM countrylanguage;  -- 984

    -- Comprobamos que la conexión está cifrada
    SHOW SESSION STATUS LIKE 'Ssl_cipher';
    ```

6. Escribe y ejecuta **una consulta SQL inventada por ti** sobre el esquema `world` (por ejemplo, las ciudades más pobladas de un país, o los países en los que se habla un idioma).

    !!! note "Los modos SSL del cliente `mysql`"
        | `--ssl-mode` | Cifra | Verifica la CA | Verifica el nombre del servidor |
        | :--- | :---: | :---: | :---: |
        | `PREFERRED` (por defecto) | Si el servidor lo admite | ❌ | ❌ |
        | `REQUIRED` | ✅ | ❌ | ❌ |
        | `VERIFY_CA` | ✅ | ✅ | ❌ |
        | `VERIFY_IDENTITY` | ✅ | ✅ | ✅ |

        Solo los dos últimos modos nos protegen frente a un ataque de intermediario (*man-in-the-middle*).

### Conexión SSL desde DBeaver

1. Abre **DBeaver** y crea una nueva conexión: **Database → New Database Connection → MySQL**.

2. En la pestaña **Main** indica:

    - **Server Host:** el endpoint de `database-1`.
    - **Port:** `3306`.
    - **Database:** `world`.
    - **Username / Password:** `admin` y su contraseña.

3. En la pestaña **SSL**:

    - Marca **Use SSL**.
    - **CA Certificate:** selecciona el fichero `us-east-1-bundle.pem` que descargaste.
    - Deja vacíos **Client Certificate** y **Client Private Key** (RDS no usa certificados de cliente).
    - En **Advanced**, marca **Require SSL** (fuerza la conexión SSL) y **Verify server certificate**.

4. Pulsa **Test Connection...** (DBeaver descargará el driver de MySQL si es la primera vez) y, si todo es correcto, **Finish**.

5. Abre un editor SQL sobre la conexión y ejecuta **otra consulta SQL distinta** sobre el esquema `world`.

### Instantáneas manuales

Además de las copias automáticas, podemos crear **instantáneas manuales** (*snapshots*). Es recomendable hacer una siempre antes de un cambio estructural en la base de datos. A diferencia de las automáticas, las instantáneas manuales **no caducan**: se conservan hasta que las borramos (y mientras tanto, se paga su almacenamiento).

#### Desde la consola

1. Selecciona la instancia `database-1`, pulsa **Actions → Take snapshot**.
2. Deja el tipo **DB instance**, escribe el nombre `snapshot-manual` y pulsa **Take snapshot**.
3. Comprueba en **Snapshots → Manual** que la instantánea pasa a estado **Available**.

#### Desde la AWS CLI

1. En la página del Learner Lab, pulsa **AWS Details** y, junto a **AWS CLI**, pulsa **Show**. Copia el contenido que aparece en el fichero `~/.aws/credentials` del ordenador del aula:

    ```ini
    [default]
    aws_access_key_id=...
    aws_secret_access_key=...
    aws_session_token=...
    ```

    !!! warning "Credenciales temporales"
        Las credenciales del Learner Lab cambian **cada vez que se inicia el laboratorio**. Si la CLI devuelve un error de credenciales caducadas, vuelve a copiarlas. Nunca las compartas ni las subas a un repositorio.

2. Comprueba que la CLI funciona y crea la instantánea:

    ```bash
    aws rds describe-db-instances \
        --query "DBInstances[].[DBInstanceIdentifier,DBInstanceStatus,Endpoint.Address]" \
        --output table --region us-east-1

    aws rds create-db-snapshot \
        --db-snapshot-identifier snapshot-manual-cli \
        --db-instance-identifier database-1 \
        --region us-east-1
    ```

3. Lista las instantáneas manuales de la instancia:

    ```bash
    aws rds describe-db-snapshots \
        --db-instance-identifier database-1 --snapshot-type manual \
        --query "DBSnapshots[].[DBSnapshotIdentifier,Status,SnapshotCreateTime]" \
        --output table --region us-east-1
    ```

### Entregables de la parte 1

| Elemento | Contenido |
| :--- | :--- |
| **Punto de acceso** | Endpoint de `database-1` |
| **Zona de disponibilidad** | AZ de la instancia |
| **VPC** | Identificador de la VPC |
| **Captura 1** | Regla de entrada del grupo de seguridad `mysql` |
| **Captura 2** | Resultado de la ejecución del script `world.sql` y de los `SELECT COUNT(*)` |
| **Captura 3** | Ejecución de una consulta SQL inventada por ti sobre `world`, desde el cliente `mysql` |
| **Captura 4** | Configuración SSL de la conexión en DBeaver y ejecución de otra consulta SQL sobre `world` |
| **Captura 5** | Instantáneas `snapshot-manual` y `snapshot-manual-cli` en estado **Available** |

---

## Parte 2: Instancia RDS privada accesible desde EC2, desplegada con Terraform

En esta segunda parte la base de datos **no será accesible desde Internet**. Solo podrá conectarse a ella una instancia EC2 situada en la misma VPC: nosotros entraremos por SSH a la instancia EC2 y, desde ella, nos conectaremos a la base de datos.

Esta vez no usaremos la consola: desplegaremos **toda la infraestructura con Terraform**, en nuestra propia VPC, con la instancia EC2 en una subred **pública** y la instancia RDS en subredes **privadas**.

### ¿Qué haría la consola por nosotros?

Al crear una base de datos en la consola de RDS, en el apartado **Connectivity** podemos elegir **Connect to an EC2 compute resource** y seleccionar una instancia EC2. En ese caso, la consola desactiva el acceso público y crea automáticamente dos grupos de seguridad:

| Grupo de seguridad | Asociado a | Regla |
| :--- | :--- | :--- |
| `ec2-rds-x` | Instancia EC2 | **Salida** al puerto 3306 con destino el grupo `rds-ec2-x` |
| `rds-ec2-x` | Instancia RDS | **Entrada** al puerto 3306 con origen el grupo `ec2-rds-x` |

En lugar de usar direcciones IP, las reglas indican **otro grupo de seguridad** como origen o destino. Así, cualquier instancia que pertenezca a `ec2-rds-x` podrá acceder a la base de datos, aunque cambie su IP, y ninguna otra podrá hacerlo.

En Terraform no hay ninguna opción que haga esto por nosotros: tendremos que definir esos dos grupos de seguridad y sus reglas explícitamente.

### Arquitectura

```mermaid
flowchart LR
    PC["Ordenador del aula"]

    subgraph VPC["TerraformVPC (10.0.0.0/16)"]
        IGW["Internet Gateway\nTerraformIGW"]
        subgraph AZ1["us-east-1a"]
            subgraph PubSub1["Public-Subnet1\n10.0.1.0/24"]
                EC2["ClienteRDS\nUbuntu 24.04 · t3.micro\nSG: ec2-rds-terraform"]
            end
            subgraph PrivSub1["Private-Subnet1\n10.0.3.0/24"]
                RDS[("database-2\nRDS MySQL · db.t4g.micro\nSG: rds-ec2-terraform")]
            end
        end
        subgraph AZ2["us-east-1b"]
            PubSub2["Public-Subnet2\n10.0.2.0/24"]
            PrivSub2["Private-Subnet2\n10.0.4.0/24"]
        end
    end

    PC -- "SSH (22)" --> IGW --> EC2
    EC2 -- "MySQL (3306)" --> RDS
```

| Recurso | Descripción |
| :--- | :--- |
| **Red** | La misma VPC, subredes, Internet Gateway y tabla de rutas de la Práctica 3.1 |
| **Grupos de seguridad** | `SSH_Terraform` (22) y `Outbound_Terraform` (salida), ya existentes, y los nuevos `ec2-rds-terraform` y `rds-ec2-terraform` |
| **Grupo de subredes de BD** | `rds-subnets-terraform`, formado por `Private-Subnet1` y `Private-Subnet2` |
| **database-2** | Instancia RDS MySQL `db.t4g.micro` en `us-east-1a`, sin acceso público, con la misma configuración de almacenamiento y copias de seguridad que `database-1` |
| **ClienteRDS** | Instancia `t3.micro` con Ubuntu 24.04 en `Public-Subnet1`. Su `user_data` instala el cliente de MySQL y `git` |
| **Salidas** | IP pública de `ClienteRDS` y endpoint de `database-2` |

!!! important "Trabaja con la documentación oficial"
    Igual que en la [Práctica 2.5](../../UT2/practicas/practica-5-terraform-ebs-efs.md), los bloques de recursos se proporcionan **vacíos**, con los requisitos en comentarios. Escribe los argumentos consultando la [documentación del proveedor AWS de Terraform](https://registry.terraform.io/providers/hashicorp/aws/latest/docs) y comprueba tu código con `terraform validate` y `terraform plan` antes de aplicarlo.

### Fase 1: Preparación del proyecto

Partiremos del proyecto de la [Práctica 3.1](practica-1-mysql-ec2-terraform.md), que ya contiene la red completa (incluidas las dos subredes privadas) y una instancia Ubuntu.

1. Copia el directorio del proyecto con un nuevo nombre y elimina el estado:

    ```bash
    cp -r terraform-mysql terraform-rds
    cd terraform-rds
    rm -rf .terraform terraform.tfstate terraform.tfstate.backup .terraform.lock.hcl
    ```

2. En `security.tf`, **elimina** el grupo de seguridad `allow_mysql` y su regla: la base de datos ya no estará expuesta a Internet. Deja `allow_ssh` y `allow_outbound`.

3. `terraform.tf` y `networking.tf` se quedan como están.

### Fase 2: Grupos de seguridad EC2 ↔ RDS — `security.tf`

Añade al final de `security.tf` los grupos de seguridad que en la consola se crearían automáticamente:

- [`aws_security_group`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group)
- [`aws_vpc_security_group_ingress_rule`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc_security_group_ingress_rule)
- [`aws_vpc_security_group_egress_rule`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc_security_group_egress_rule)

```hcl
resource "aws_security_group" "ec2_rds" {
  # Nombre: "ec2-rds-terraform"
  # VPC: vpc_terraform
}

resource "aws_security_group" "rds_ec2" {
  # Nombre: "rds-ec2-terraform"
  # VPC: vpc_terraform
}

resource "aws_vpc_security_group_egress_rule" "ec2_to_rds" {
  # Grupo de seguridad: ec2_rds
  # Salida TCP al puerto 3306
  # Destino: el grupo de seguridad rds_ec2 (no un rango de IP)
}

resource "aws_vpc_security_group_ingress_rule" "rds_from_ec2" {
  # Grupo de seguridad: rds_ec2
  # Entrada TCP al puerto 3306
  # Origen: el grupo de seguridad ec2_rds (no un rango de IP)
}
```

!!! tip "Origen y destino que no son direcciones IP"
    Hasta ahora las reglas usaban `cidr_ipv4` para indicar un rango de direcciones. Busca en la documentación de las reglas qué argumento permite indicar **otro grupo de seguridad** en su lugar.

### Fase 3: Variables — `variables.tf`

La contraseña del usuario maestro **no debe escribirse en el código**, porque acabaría en el repositorio. Crea el fichero `variables.tf` con dos variables:

```hcl
variable "db_username" {
  # Tipo: string
  # Valor por defecto: "admin"
}

variable "db_password" {
  # Tipo: string
  # Sin valor por defecto
  # Marcada como sensible, para que Terraform no muestre su valor en la salida
}
```

!!! warning "Las variables sensibles no están cifradas en el estado"
    Una variable sensible no aparece en la salida de `plan` ni de `apply`, pero **sí se guarda en texto plano en `terraform.tfstate`**. Por eso el fichero de estado nunca debe compartirse. En producción se delegaría la contraseña en **AWS Secrets Manager**; investiga qué argumento de `aws_db_instance` lo permite.

### Fase 4: Base de datos RDS — `rds.tf`

Una instancia RDS se despliega dentro de un **grupo de subredes de base de datos** (*DB subnet group*). Crea el fichero `rds.tf`:

- [`aws_db_subnet_group`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/db_subnet_group)
- [`aws_db_instance`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/db_instance)

```hcl
resource "aws_db_subnet_group" "rds_subnets" {
  # Nombre: "rds-subnets-terraform"
  # Subredes: private_subnet1 y private_subnet2
}

resource "aws_db_instance" "mysql" {
  # Identificador: "database-2"
  # Motor: MySQL, versión por defecto
  # Clase de instancia: db.t4g.micro
  # Almacenamiento: 20 GiB gp3, cifrado, con autoescalado hasta 1000 GiB
  # Usuario y contraseña maestros: las variables db_username y db_password
  # Grupo de subredes: rds_subnets
  # Grupo de seguridad: rds_ec2
  # Zona de disponibilidad: us-east-1a, sin Multi-AZ
  # Sin acceso público
  # Copias automáticas: 7 días, ventana de 02:00 a 02:30 UTC
  # Que terraform destroy pueda borrar la instancia sin crear una instantánea final
}
```

!!! note "Pistas"
    - El grupo de subredes de una base de datos debe contener subredes de **al menos dos zonas de disponibilidad**, aunque la instancia sea Single-AZ. Por eso incluimos las dos subredes privadas.
    - Cada opción que configuraste en la consola en la parte 1 tiene su argumento equivalente en `aws_db_instance`. Ten la parte 1 delante mientras consultas la documentación.
    - Si no indicas cómo tratar la **instantánea final**, `terraform destroy` fallará al intentar borrar la instancia.

### Fase 5: Instancia EC2 cliente — `compute.tf`

Modifica la instancia y la salida de `compute.tf` (el bloque `data "aws_ami"` y el par de claves se quedan como en la Práctica 3.1):

```hcl
resource "aws_instance" "cliente_rds" {
  # AMI: ubuntu_2404
  # Tipo: t3.micro
  # Subred: public_subnet1
  # Par de claves: my_key_pair
  # Grupos de seguridad: allow_ssh, allow_outbound y ec2_rds
  # user_data: script que instale los paquetes mysql-client y git
  #            (sin ninguna pregunta interactiva)
  # Tag Name: "ClienteRDS"
}

output "ec2_public_ip" {
  # IP pública de la instancia cliente_rds
}

output "rds_endpoint" {
  # Endpoint de la instancia RDS, sin el puerto
}
```

!!! tip "El endpoint sin el puerto"
    `aws_db_instance` exporta varios atributos relacionados con la dirección de la instancia. Revisa la sección **Attribute Reference** de la documentación para elegir el que devuelve solo el nombre DNS, que es lo que espera el parámetro `-h` del cliente `mysql`.

### Fase 6: Despliegue

1. Define la contraseña de la base de datos en una **variable de entorno**. Terraform asigna automáticamente a la variable `db_password` el valor de `TF_VAR_db_password`:

    ```bash
    export TF_VAR_db_password='Contraseña_Robusta_123'
    ```

    Si no la defines, como la variable no tiene valor por defecto, Terraform te la pedirá de forma interactiva.

2. Inicializa, valida y revisa el plan:

    ```bash
    terraform init
    terraform validate
    terraform plan
    ```

3. Aplica la configuración:

    ```bash
    terraform apply
    ```

    La creación de la instancia RDS tarda entre 5 y 10 minutos; Terraform espera a que esté disponible antes de mostrar las salidas.

### Fase 7: Comprobación

1. Comprueba en la consola de RDS que `database-2` tiene **Publicly accessible: No**, está en la VPC `TerraformVPC` y tiene asociado el grupo de seguridad `rds-ec2-terraform`. Anota su **endpoint**, su **zona de disponibilidad** y su **VPC**.

2. Desde el ordenador del aula, comprueba que el endpoint se resuelve a una IP **privada** de `Private-Subnet1` (`10.0.3.x`), inalcanzable desde fuera de la VPC:

    ```bash
    nslookup $(terraform output -raw rds_endpoint)
    ```

3. Conéctate por SSH a la instancia `ClienteRDS`. En las AMI de Ubuntu el usuario es **`ubuntu`**:

    ```bash
    ssh -i clave ubuntu@$(terraform output -raw ec2_public_ip)
    ```

4. En la instancia, espera a que termine el `user_data` y comprueba que el cliente de MySQL está instalado. Si algo ha fallado, revisa `/var/log/cloud-init-output.log`:

    ```bash
    cloud-init status --wait
    mysql --version
    ```

5. Guarda el endpoint de la base de datos (cópialo de la salida de Terraform) y comprueba el acceso:

    ```bash
    RDS2=database-2.xxxxxxxxxxxx.us-east-1.rds.amazonaws.com
    mysql -h $RDS2 -u admin -p -e "SELECT VERSION(), @@hostname;"
    ```

### Fase 8: Carga de datos

1. Esta vez cargaremos la base de datos de ejemplo **employees**, con unos 300 000 empleados y casi 3 millones de registros de salarios. Descárgala y ejecuta su script desde el directorio del repositorio (el script carga otros ficheros con rutas relativas):

    ```bash
    git clone --depth 1 https://github.com/datacharmer/test_db.git
    cd test_db
    mysql -h $RDS2 -u admin -p < employees.sql
    ```

    La carga tarda uno o dos minutos.

2. Comprueba la integridad de los datos con el script de verificación incluido en el repositorio. Todas las filas deben mostrar `OK`:

    ```bash
    mysql -h $RDS2 -u admin -p -t < test_employees_md5.sql
    ```

3. Conéctate a la base de datos `employees` y ejecuta **una consulta SQL inventada por ti** (por ejemplo, el salario medio actual por departamento):

    ```bash
    mysql -h $RDS2 -u admin -p employees
    ```

### Entregables de la parte 2

| Elemento | Contenido |
| :--- | :--- |
| **Punto de acceso de la BD** | Endpoint de `database-2` |
| **Zona de disponibilidad (RDS)** | AZ de la instancia RDS |
| **VPC** | Identificador de `TerraformVPC` |
| **Captura 1** | Salida final de `terraform apply` con `Apply complete!` y las salidas `ec2_public_ip` y `rds_endpoint` |
| **Captura 2** | Regla de entrada del grupo de seguridad de RDS (`rds-ec2-terraform`) |
| **Captura 3** | Regla de salida del grupo de seguridad de la EC2 (`ec2-rds-terraform`) |
| **Captura 4** | `nslookup` del endpoint desde el aula mostrando la IP privada |
| **Captura 5** | Resultado de la ejecución de `employees.sql` y de `test_employees_md5.sql` desde `ClienteRDS` |
| **Captura 6** | Ejecución de una consulta SQL inventada por ti sobre `employees` |
| **Captura 7** | Salida final de `terraform destroy` |
| **Código** | Directorio del proyecto comprimido, **excluyendo** `terraform.tfstate`, `terraform.tfstate.backup`, el directorio `.terraform/` y la clave privada `clave` |

---

## Limpieza del laboratorio

Las instancias RDS y las instantáneas manuales consumen créditos del Learner Lab aunque no las uses. Cuando termines:

1. Destruye la infraestructura de la parte 2:

    ```bash
    terraform destroy
    ```

2. Elimina desde la consola la instancia `database-1` (**Actions → Delete**). Desmarca **Create final snapshot**, marca la casilla de confirmación y escribe `delete me`.

3. Elimina las instantáneas manuales `snapshot-manual` y `snapshot-manual-cli` en **RDS → Snapshots → Manual**. Las copias automáticas se borran junto con la instancia.
