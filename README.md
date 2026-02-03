# Agentes Net Vigil y Sentinel Core

## Introducción

Telegraf es un agente de código abierto utilizado para recopilar, procesar y enviar métricas y eventos desde diversas
fuentes a bases de datos de series temporales como InfluxDB. Con el soporte de múltiples plugins, Telegraf puede obtener
métricas del sistema (CPU, memoria, disco, red, etc.), procesarlas y enviarlas a salidas como InfluxDB, Graphite u otras
soluciones de monitoreo.

Esta configuración permite:

- Monitoreo detallado del sistema y la red.
- Predicciones en tiempo real mediante RiverML.
- Detección de anomalías con **Half-Space Trees (HST)** y **Predictive Anomaly Detection (PAD)**.
- Detección de alertas en tiempo real.
- Envío de datos a InfluxDB y, opcionalmente, impresión en consola en formato JSON.

## Cómo usar Telegraf mediante Docker para monitorizar el sistema local (Agentes locales que se han utilizado para probar el funcionamiento del sistema desde el portátil)

1. **Pre-requisitos:**
   Asegúrate de tener [Docker](https://docs.docker.com/get-docker/)
   y [Docker Compose](https://docs.docker.com/compose/install/) instalados.

2. **Inicio de servicios:**

    * Para el agente **Sentinel Core** (métricas del sistema):

      ```bash
      cd influx_sentinel_core
      docker compose up --build
      ```

    * Para el agente **Net Vigil** (métricas de red):

      ```bash
      cd influx_net_vigil
      docker compose up --build
      ```

   Esto iniciará los contenedores de Telegraf e InfluxDB en cada caso, junto con los servicios necesarios para el
   monitoreo.

## Descripción General

### Agente Sentinel Core (Métricas del Sistema)

Recopila métricas definidas en el archivo `telegraf.conf` de **influx\_sentinel\_core**:

* **CPU:**
  Uso general y específico (`usage_active`, `usage_user`, `usage_system`).
* **Memoria:**
  Utilización de la memoria (RAM) con `used_percent`.

* **Batería:**
  Estado de la batería mediante script `battery.py`.
  *Nota: Solo habilitar en dispositivos con batería.*

* **Disco:**
  Uso y capacidad del disco (`used` y `free`). Con estos campos se calcula automáticamente `disk_used_percent` como:

  ```
  (used / (free + used)) * 100
  ```
  *Nota: Es obligatorio poner los campos used y free para crear la métrica `disk_used_percent`, la cual es la que
  utilizará el agente*

* **Temperatura de la CPU:**
  Promedio de temperatura de los núcleos mediante `cpu_temperature_average.py`.

* **Parámetros generales:**

    * `prediction_time_min: 2`  (horizonte de predicción en minutos, debe ser un número redondo: 1, 2, 5, 10...)
    * `interval_time: "10s"` (intervalo global del agente)

---

### Agente Net Vigil (Métricas de Red)

Recopila métricas definidas en el archivo `telegraf.conf` de **influx\_net\_vigil**:

* **nstat (estadísticas TCP/UDP):**

    * `TcpOutSegs`
    * `TcpInSegs`
    * `UdpOutDatagrams`
    * `UdpInDatagrams`

  Intervalo: **10s**.

* **net (interfaces de red):**

    * `bytes_sent` (bytes enviados)
    * `bytes_recv` (bytes recibidos)

  Intervalo: **10s**.

* **Parámetros generales:**

    * `prediction_time_min: 2`  (horizonte de predicción en minutos, debe ser un número redondo: 1, 2, 5, 10...)
    * `interval_time: "10s"` (intervalo global del agente)

---

- Para más información de los plugins de Telegraf, consulta el siguiente
  enlace: [Plugins Telegraf](https://docs.influxdata.com/telegraf/v1/plugins/)

### Procesadores

- **Predicción con RiverML:**  
  Se utiliza un `processor.execd` que ejecuta el script `riverml_processor.py` para generar predicciones de métricas
  clave en tiempo real.

- **Detección de Anomalías:**  
  Se emplean dos enfoques:
    - **Half-Space Trees (HST):** Algoritmo de detección de anomalías en streaming que usa árboles aleatorios para detectar valores inusuales en métricas en tiempo real.
    - **PAD (Predictive Anomaly Detection):** Algoritmo que detecta anomalías comparando el valor real con la predicción del modelo, marcando desviaciones significativas en tiempo real.
  - Se requiere un cambio mínimo para que un cambio sea detectado como anomalía.
  - El cambio está definido en los scripts 'riverml_processor.py'.
### Salidas

- **InfluxDB:**  
  Los datos se envían a InfluxDB para su almacenamiento y análisis.

- **Consola (opcional):**  
  Se puede imprimir la salida en formato JSON para fines de depuración o monitoreo en tiempo real.

- **Almacenamiento de Alertas y Anomalías:**  
  Las alertas y anomalías detectadas se almacenan en el directorio `/tmp` dentro del contenedor de Telegraf en formato
  JSON. Para acceder a estos archivos, ejecuta en otra terminal en el mismo nivel que el docker-compose.yml del agente
  que nos interese:
- En el caso del agente Sentinel Core:
  ```bash
  docker exec -it influx_sentinel_core-telegraf-1 bash
  cd ../../tmp
  ```
- En el caso del agente Net Vigil:
  ```bash
    docker exec -it influx_net_vigil-telegraf-1 bash
    cd ../../tmp
    ```

  Los archivos almacenados son:
    - `alerts_current.json`: Alertas en tiempo real (de los valores reales obtenidos, basadas en thresholds).
    - `alerts_pred.json`: Alertas generadas a partir de predicciones (basadas en thresholds).
    - `anomaly_current_alerts.json`: Anomalías basadas en HST detectadas en datos actuales.
    - `anomaly_pred_alerts.json`: Anomalías detectadas mediante PAD.
      Y varían según el agente:
    - Para el agente Sentinel Core: tendrán el prefijo `sentinel_core_`
    - Para el agente Net Vigil: tendrán el prefijo `net_vigil_`

### Visualización en Series Temporales de InfluxDB

* Para ver las predicciones y los valores recopilados como series temporales en influxDB, accede a la interfaz web de
  InfluxDB:

    * En el caso del agente **Sentinel Core**, accede a: [http://127.0.0.1:8087/](http://127.0.0.1:8087/) y ve al bucket
      correspondiente.
    * En el caso del agente **Net Vigil**, accede a: [http://127.0.0.1:8086/](http://127.0.0.1:8086/) y ve al bucket
      correspondiente.

> **Nota:** Introduce las credenciales especificadas en el archivo .env del agente correspondiente para acceder.

## Cómo Ver las Alertas en la Terminal

### Para el agente Sentinel Core

1. Busca el nombre del contenedor de Telegraf. En una terminal, ejecuta:

```bash
docker ps
```

Busca en la lista un nombre similar a `influx_sentinel_core-telegraf-1`.

2. Ejecuta el script visor dentro del contenedor:

```bash
docker exec -it influx_sentinel_core-telegraf-1 python3 /etc/telegraf/scripts/watch_alerts_sentinel_core.py
```

Aparecerá un menú interactivo para que elijas qué fichero de alertas de **sentinel_core** quieres inspeccionar.

---

### Para el agente Net Vigil

1. Busca el nombre del contenedor de Telegraf:

```bash
docker ps
```

Busca en la lista un nombre similar a `influx_net_vigil-telegraf-1`.

2. Ejecuta el script visor dentro del contenedor:

```bash
docker exec -it influx_net_vigil-telegraf-1 python3 /etc/telegraf/scripts/watch_alerts_net_vigil.py
```

Aparecerá un menú interactivo para los ficheros de alertas de **net_vigil**.

## Configuración del Archivo `.env`

Para conectar Telegraf con InfluxDB, modifica el archivo `.env` en el directorio del proyecto y configura las siguientes
variables:

```env
INFLUXDB_URL=http://influxdb:8086
INFLUXDB_TOKEN=<TOKEN>
INFLUXDB_ORG=<ORG>
INFLUXDB_BUCKET=<BUCKET>
INFLUXDB_USERNAME=<USERNAME>
INFLUXDB_PASSWORD=<PASSWORD>
```

> **Nota:** Reemplaza `<TOKEN>`, `<ORG>`, `<BUCKET>`, `<USERNAME>` y `<PASSWORD>` por las credenciales correspondientes
> de tu instancia de InfluxDB.

## Configuración de Variables a Predecir y a Monitorizar (config.yaml)

La configuración de las variables a predecir y monitorizar se gestiona mediante el archivo config.yaml. En este archivo
se especifican:

- Métricas y sus campos a monitorizar y predecir (por ejemplo, CPU (campo usage_active) y memoria RAM (campo
  used_percent)).
- El tiempo a predecir de las predicciones.
- El intervalo general para la obtención de métricas.
- El intervalo específico para cada métrica.
- Si no se quiere monitorizar una variable, quitar sus campos.
- El config.yaml se muestra a continuación, y en este caso, no se monitorizará la batería, ya que hemos eliminado su
  campo (battery_percentage).

### Ejemplo de `config.yaml`:

```yaml
prediction_time_hour: 0.1 # Horas
interval_time: "10s" # Del agente
l1:
  cpu:
    interval: "15s"
    usage_active:
    usage_user:
    usage_system:
  mem:
    interval: "5s"
    used_percent:
  battery:
    interval: "30s"
    # battery_percentage:  # No se monitoriza la batería.
  disk:
    interval: "40s"
    used:
    free:
  temperature:
    interval: "30s"
    temperature_value:  # Proviene de un script propio.
```

# Ejecución de los agentes en dispositivos Edge con Ansible

Asegúrate de
tener [Ansible](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-ansible-on-ubuntu-20-04-es)
instalado para ejecutar el despliegue de los agentes.

Actualmente, se incluyen dos agentes:

- **Sentinel Core**: Agente enfocado en métricas de sistema (CPU, memoria, batería, disco, temperatura).
- **Net Vigil**: Agente enfocado en métricas de red (estadísticas TCP/UDP e interfaces de red).

---

# Configuración SSH para Ansible

Antes de ejecutar Ansible con contraseñas, es necesario agregar los fingerprints de los hosts a `known_hosts`.
Esto asegura que el acceso `ssh` pueda funcionar correctamente y Ansible pueda conectarse a los dispositivos.

## Pasos

1. Abre una terminal en tu máquina de control.

2. Conéctate manualmente a cada host para aceptar su fingerprint:

```bash
ssh pi@hpa01pi.tri.lan
ssh pi@hpa02pi.tri.lan
ssh pi@hpa04pi.tri.lan
ssh pi@hpa05pi.tri.lan
ssh pi@hpa06pi.tri.lan
ssh hpa10jetson@hpa10jetson.tri.lan
ssh mendel@hpa05coral.tri.lan
```

3. Cuando se te solicite, escribe `yes` para aceptar cada fingerprint.

4. Una vez hecho esto, podrás usar Ansible con contraseñas, para ver que los dispositivos son accesibles, ejecuta:

```bash
ansible all -i inventory.ini -m ping
```

> ✅ Nota: Para mayor seguridad y evitar contraseñas, se recomienda configurar llaves SSH (`ssh-keygen` + `ssh-copy-id`)
> y eliminar la necesidad de contraseñas.

## Ejecución del Playbook

Para instalar y ejecutar automáticamente cualquiera de los agentes en los dispositivos edge, dirígete al directorio
correspondiente y ejecuta el siguiente comando:

### Sentinel Core

```bash
cd ansible_sentinel_core
ansible-playbook -i inventory.ini playbook_edge.yml
```

### Net Vigil

```bash
cd ansible_net_vigil
ansible-playbook -i inventory.ini playbook_edge.yml
```

### Verificación agentes edge

Para comprobar que los agentes están funcionando correctamente, puedes revisar los logs en los dispositivos edge
mediante el siguiente comando:

- Para el agente Sentinel Core:

```bash
sudo journalctl -u sentinel_core-agent -f
```

- Para el agente Net Vigil:

```bash
sudo journalctl -u net_vigil-agent -f
```

---
# Visualización de Alertas y Saturación de Métricas de los agentes ejecutados por ansible

Para interactuar con los agentes directamente en los dispositivos *edge* (ver alertas o saturar métricas), primero debes conectarte por **SSH**.

---

## Sentinel Core

Accede al directorio de scripts:

```bash
ssh <usuario>@<ip_del_dispositivo>
cd /opt/sentinel_core/scripts/
```

### Ver Alertas con detalle (con los deltas)

Ejecuta el script visualizador para ver las alertas generadas por el agente:

```bash
python3 watch_alerts_sentinel_core.py
```

### Saturar Métricas

Para saturar métricas, ejecuta el script de saturación:

```bash
python3 saturation.py
```

---

## Net Vigil

Accede al directorio de scripts:

```bash
ssh <usuario>@<ip_del_dispositivo>
cd /opt/net_vigil/scripts/
```

### Ver Alertas

Ejecuta el script visualizador para ver las alertas de red:

```bash
python3 watch_alerts_net_vigil.py
```

### Saturar Métricas de Red

Este script utiliza `iperf3` para generar un gran volumen de tráfico de red.

Instala el pre-requisito si no lo tienes:

```bash
sudo apt update && sudo apt install iperf3
```

Ejecuta el script de saturación:

```bash
./saturation.sh
```


## Eliminar el agente (servicio)

Para desinstalar los servicios del agente del dispositivo edge, ejecuta el siguiente comando desde el directorio
correspondiente:

### Sentinel Core

```bash
cd ansible_sentinel_core
ansible-playbook -i inventory.ini playbook_quit_edge_service.yml
```

### Net Vigil

```bash
cd ansible_net_vigil
ansible-playbook -i inventory.ini playbook_quit_edge_service.yml
```
### Como limitar el despliegue a un solo dispositivo o grupo de dispositivos
```bash
ansible-playbook -i inventory.ini playbook_quit_edge_service.yml --limit "hpa06pi.tri.lan"
```
Si hay problemas con las claves públicas de 
---

## Estructura de los Roles

Cada playbook está dividido en roles según el tipo de dispositivo edge al que va dirigido:

- `raspberries`: Para Raspberry Pi
- `jetson_nano`: Para Jetson Nano
- `google_coral`: Para Google Coral

---

## Notas Finales

- **Monitoreo Avanzado:**  
  Esta configuración permite realizar un monitoreo profundo del sistema utilizando Telegraf e InfluxDB.

- **Predicciones y Alertas:**  
  La integración con RiverML añade la capacidad de realizar predicciones y generar alertas en tiempo real, facilitando
  la detección temprana de problemas.

- **Detección de Anomalías:**  
  Se combinan técnicas de detección de anomalías basadas en datos en tiempo real (HST) con detección predictiva (PAD),
  lo que mejora la precisión en la detección de eventos anómalos.

- **Flexibilidad:**  
  La utilización de `config.yaml` y `preprocess.py` permite adaptar la configuración de forma sencilla según las
  necesidades específicas del entorno.

---

**Desarrollado para monitoreo avanzado con Telegraf, InfluxDB, predicciones con RiverML y detección de anomalías con HST
y PAD.**

# Process Warden (ejecutarlo primero, es obligatorio que esté ejecutándose)

## Propósito

Process Warden es un agente de monitorización inteligente y dinámico diseñado para vigilar el estado y el rendimiento de los procesos y servicios que se ejecutan en los dispositivos.

A diferencia de un agente estático, Process Warden utiliza un sistema de descubrimiento automático para supervisar:

* **Servicios de systemd Etiquetados**: Descubre y monitoriza automáticamente cualquier servicio de systemd que contenga una etiqueta de entorno específica (`MONITOR_BY_WARDEN=true`).
* **Contenedores Docker**: Descubre y monitoriza automáticamente todos los contenedores que se encuentren en ejecución en el host.

El agente utiliza **Telegraf** para recolectar el estado (`state="active"`, `state="inactive"`) y métricas de rendimiento (`cpu_usage`, `memory_rss`), enviando los datos al bucket `process_warden_data` en **InfluxDB** para su posterior visualización y alerta.

## Principios de Funcionamiento

El sistema se compone de un único agente (`process_warden-agent.service`) que ejecuta Telegraf. Su fichero de configuración (`process_warden.conf`) está diseñado para el descubrimiento automático:

### Plugins

* **[[inputs.docker]]**: Se conecta al socket de Docker (`/var/run/docker.sock`) y descubre automáticamente todos los contenedores en ejecución, recopilando métricas de CPU, memoria, red y E/S.
* **[[inputs.exec]]**: Ejecuta periódicamente el script de descubrimiento `get_systemd_stats.py`.

### Script get_systemd_stats.py

Este script de Python es el "cerebro" de la monitorización de systemd:

1. Escanea `/etc/systemd/system/` en busca de ficheros `.service` que contengan la etiqueta `Environment="MONITOR_BY_WARDEN=true"`.
2. Para cada servicio etiquetado y activo, obtiene su `MainPID` y `ActiveState` usando `systemctl`.
3. Utiliza la librería `psutil` para obtener el consumo total de memoria (sumando el proceso padre y todos sus hijos).
4. Utiliza `systemctl show -p CPUUsageNSec` para obtener el uso total de CPU del CGroup del servicio y calcula un porcentaje preciso basado en el tiempo transcurrido.
5. Imprime las métricas en formato **InfluxDB Line Protocol** en la salida estándar.

Telegraf captura esta salida y la envía a InfluxDB como cualquier otra métrica.

## Despliegue y Uso con Ansible

La gestión del agente se centraliza en el directorio `ansible_process_warden`.

### 1. Desplegar el Agente de Descubrimiento

Este es el único playbook que necesitas ejecutar para poner en marcha todo el sistema de monitorización. Instala el agente Telegraf, el script de descubrimiento en Python con sus dependencias, y lo configura todo.

```bash
cd ansible_process_warden
ansible-playbook -i inventory.ini playbook_deploy_process_warden.yml
```

Una vez ejecutado, el agente comenzará a monitorizar automáticamente todos los contenedores Docker existentes y buscará servicios systemd etiquetados.

### 2. Cómo Monitorizar Nuevos Servicios

El nuevo flujo de trabajo es completamente automático y se basa en "etiquetar" los servicios que quieres vigilar.

#### A. Monitorizar un Servicio systemd

Para que Process Warden descubra y monitorice un servicio gestionado por systemd, añade la siguiente línea a la sección `[Service]` de su fichero `.service` (ubicado en `/etc/systemd/system/`):

```ini
[Service]
# ... otras directivas ...
Environment="MONITOR_BY_WARDEN=true"
```

**Ejemplo de fichero `mi_app.service`:**

```ini
[Unit]
Description=Mi Aplicación Personalizada

[Service]
ExecStart=/opt/mi_app/mi_app.py
Environment="MONITOR_BY_WARDEN=true"  # <-- La etiqueta
Restart=always

[Install]
WantedBy=multi-user.target
```

Después de añadir la etiqueta y recargar el demonio de systemd:

```bash
sudo systemctl daemon-reload
```

el agente Process Warden detectará y comenzará a monitorizar el servicio en su siguiente ciclo de recolección.

#### B. Monitorizar un Contenedor Docker

La monitorización es 100% automática. Simplemente despliega y ejecuta tu contenedor (con `docker run` o `docker-compose`). El plugin `[[inputs.docker]]` del agente Process Warden lo detectará y comenzará a enviar sus métricas de inmediato.

### 3. Dejar de Monitorizar un Servicio

* **Servicio systemd**: Edita su fichero `.service` y elimina o comenta la línea `Environment="MONITOR_BY_WARDEN=true"`. Tras un `daemon-reload`, el script `get_systemd_stats.py` dejará de encontrarlo y las métricas dejarán de enviarse.
* **Contenedor Docker**: Detén o elimina el contenedor (`docker stop` o `docker rm`). El agente dejará de verlo y, por lo tanto, de enviar sus métricas.

### 4. Desinstalar el Agente Completo

Para eliminar por completo el agente Process Warden y todas sus configuraciones de un dispositivo:

```bash
ansible-playbook -i inventory.ini playbook_quit_process_warden.yml
```

## Visualización de Datos

Los datos recopilados se almacenan en el bucket de InfluxDB `process_warden_data`.

* **Métricas de procstat (systemd)**: `state`, `cpu_usage`, `memory_rss`, `pid`, etiquetados con `process.name`.
* **Métricas de Docker**: `state`, `health_status`, `cpu_usage`, `mem_usage`, `network_rx_bytes`, `network_tx_bytes`, `io_read_bytes`, `io_write_bytes`, etiquetados con `container_name`.

# Despliegue de Aplicaciones con Ansible para que sean detectadas por process warden

Este apartado del proyecto contiene **playbooks de Ansible** para desplegar dos tipos de aplicaciones en los dispositivos *edge*:

1. **Servicios `systemd`**: Scripts de Python que se ejecutan como servicios del sistema.
2. **Contenedores `Docker`**: Aplicaciones definidas en ficheros `docker-compose.yml`.

Ambos métodos están diseñados para ser descubiertos automáticamente por el agente **Process Warden**, que se asume ya está desplegado en los dispositivos.

---

## Despliegue de un Servicio systemd

A continuación, se describe cómo desplegar un servicio **systemd** utilizando un **playbook de Ansible**, instalando un script de Python como servicio y configurando la monitorización automática con **process-warden**.

### Funcionalidad del Playbook

Este playbook realiza dos configuraciones clave:

1. **Añade la etiqueta `MONITOR_BY_WARDEN=true`** para permitir la detección automática del servicio por parte de process-warden.
2. **Configura la etiqueta de propietario (`service.owner.email`)** para identificar quién es el responsable del servicio.

---

### Requisito

El script de Python (por ejemplo `my_app_1.py`) debe estar ubicado en:

```
Telegraf-agent/ansible_deploy_docker_and_services/systemd/app-1/
```

Se debe de crear el directorio con el nombre que desees para la aplicación (en este ejemplo: `app-1`).

---

### Comando de Ejecución (Recomendado)

Despliega el servicio indicando quién es el propietario:

```bash
ansible-playbook -i inventory.ini playbook_deploy_systemd.yml --extra-vars "target_hosts=edge_raspberries app_name=app-1 script_name=my_app_1.py owner_email=email@tecnalia.com"
```

**Parámetros:**

* **target_hosts**: Grupo o host del `inventory.ini` donde se va a desplegar. Ejemplos: `hpa01pi.tri.lan`, `edge_devices`.
* **app_name**: Nombre de la carpeta dentro de `ansible_deploy_docker_and_services/systemd/`.
* **script_name**: Nombre del fichero `.py` a ejecutar dentro de la carpeta.
* **owner_email** *(opcional pero recomendado)*: Correo del responsable del servicio. Se inyecta como variable de entorno `service.owner.email`. Si no se define, se asignará el valor `unknown`.
* **venv_dir** *(opcional)*: Ruta a un entorno virtual específico en caso de que se desee utilizar.

---

### Ejemplo de Ejecución con Entorno Virtual (venv)

```bash
ansible-playbook -i inventory.ini playbook_deploy_systemd.yml --extra-vars "target_hosts=edge_raspberries app_name=app-1 script_name=my_app_1.py owner_email=email@tecnalia.com venv_dir=/opt/venvs/app-1"
```

---

## Despliegue de un Contenedor Docker

Este playbook instala y ejecuta una aplicación definida en un `docker-compose.yml`.
El agente `process-warden` detectará los contenedores automáticamente mediante su plugin de Docker.

### Requisito

El fichero `docker-compose.yml` debe estar ubicado en:

```
Telegraf-agent/ansible_deploy_docker_and_services/docker/docker-app-1
```
Se puede crear el directorio con el nombre que se desee para la aplicación (en este caso es docker-app-1)

### Etiquetado para Monitorización (Owner)

Para que **Process Warden** (a través de **Telegraf**) pueda identificar al propietario de un contenedor, es necesario añadir una sección de **labels** (etiquetas) a cada servicio definido en el archivo `docker-compose.yml`.

El agente **process-warden** está configurado para leer la etiqueta `service.owner.email` y convertirla en un *tag* de **InfluxDB**, lo que permite filtrar por propietario en los dashboards de monitorización.

### Ejemplo de `docker-compose.yml`

```yaml
version: '3.7'
services:
  mi_servicio_web:
    image: nginx:alpine
    container_name: mi_web_app_1
    restart: always
    ports:
      - "8080:80"
    # --- ETIQUETA DE PROPIEDAD REQUERIDA ---
    labels:
      - "service.owner.email=email@tecnalia.com"
```

### Comando de Ejecución para desplegar el docker-compose.yml definido:

```bash
ansible-playbook -i inventory.ini playbook_deploy_docker_compose.yml --extra-vars "target_hosts=hpa01pi.tri.lan app_name=docker-app-1"
```

**Parámetros:**

* `target_hosts`: El grupo o host del inventory.ini donde quieres desplegar.
* `app_name`: El nombre de la carpeta dentro de `ansible_deploy_docker_and_services/docker/`.

---

## Notas

* Los playbooks están diseñados para ser **idempotentes**: puedes ejecutarlos varias veces sin afectar la configuración existente.
* Se asume que los hosts destino ya tienen acceso SSH funcional.
* Los servicios y contenedores desplegados quedarán bajo supervisión automática del **Process Warden**.

---

# Acceso a Grafana e InfluxDB (ubicadas en el servidor)

Este apartado describe cómo acceder al stack de monitorización (Grafana e InfluxDB) desplegado en **OpenShift**, dentro del entorno **Katea de Tecnalia**.

Para acceder a las interfaces web de Grafana e InfluxDB, necesitas modificar el archivo `hosts` de tu máquina local (tu PC) para que tu navegador sepa a qué IP apuntar.

---

## 1. Modificar el archivo `hosts`

Añade las siguientes dos líneas al final del archivo `hosts` de tu sistema operativo:

```
172.26.112.131 grafana-monitoring.apps.example.com
172.26.112.131 influxdb-monitoring.apps.example.com
```

### Ubicación del archivo `hosts`

* **Windows:** Abre el Bloc de notas **como Administrador** y abre el archivo:

  ```
  C:\Windows\System32\drivers\etc\hosts
  ```
* **macOS / Linux:** Edita el archivo con permisos de superusuario:

  ```bash
  sudo nano /etc/hosts
  ```

---

## 2. Acceder a los servicios

Una vez guardado el archivo `hosts`, abre las siguientes URLs en tu navegador:

### Grafana

* **URL:** [http://grafana-monitoring.apps.example.com](http://grafana-monitoring.apps.example.com)
* **Usuario:** `admin`
* **Contraseña:** `Tecnalia#2025.lab`

### InfluxDB

* **URL:** [http://influxdb-monitoring.apps.example.com](http://influxdb-monitoring.apps.example.com)
* **Usuario:** `admin`
* **Contraseña:** `Tecnalia#2025.lab`

> **Nota:** Para que funcione el sistema correctamente, es obligatorio haber desplegado el agente process warden.
# Telegraf-Agents
