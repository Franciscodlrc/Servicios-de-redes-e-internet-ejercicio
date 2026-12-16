[pacd_1_despliegue_y_administraci_n_de_un_servidor_web.md](https://github.com/user-attachments/files/36428906/pacd_1_despliegue_y_administraci_n_de_un_servidor_web.md)
# Servicios-de-redes-e-internet-ejercicio# 
PACD 1: Despliegue y Administración de un Servidor Web

**Módulo:** Servicios de Redes e Internet (ASIR)  
**Autor:** Francisco de la Rosa Cabezas  
**Fecha:** Octubre 2026

<img width="1414" height="2000" alt="image" src="https://github.com/user-attachments/assets/cfae19ba-2cfc-43c4-b350-5802a446d3c3" />


---

## Índice

- [Descripción](#descripción)
  - [Situación planteada](#situación-planteada)
  - [Entorno de trabajo](#entorno-de-trabajo)
- [PARTE 1 – Preparación del servidor](#parte-1--preparación-del-servidor)
- [PARTE 2 – Instalación y administración del servicio web](#parte-2--instalación-y-administración-del-servicio-web)
- [PARTE 3 – Despliegue de la página web](#parte-3--despliegue-de-la-página-web)
- [PARTE 4 – Configuración de www.tecnoweb.local](#parte-4--configuración-de-wwwtecnoweblocal)
- [PARTE 5 – HTTPS](#parte-5--https)
- [PARTE 6 – Logs básicos](#parte-6--logs-básicos)
- [PARTE 7 – Comprobación final](#parte-7--comprobación-final)
- [Bibliografía](#bibliografía)

---

## Descripción

### Situación planteada

La empresa ficticia **TecnoWeb Solutions** necesita publicar su página corporativa. Como administrador/a de sistemas deberás preparar un servidor GNU/Linux y conseguir que la página proporcionada sea accesible mediante un servidor web.

Durante la práctica trabajarás principalmente con:

- Instalación de servicios.
- Administración de servicios en GNU/Linux.
- Servidor web Apache2 o equivalente.
- Puertos utilizados por el servicio.
- Despliegue de una página web.
- Configuración de un nombre de dominio local.
- HTTPS.
- Logs básicos del servidor.

El objetivo principal es comprender cómo se instala, configura y comprueba un servicio web en GNU/Linux.

### Entorno de trabajo

La práctica se realizará utilizando:

- 1 máquina virtual.
- Ubuntu Server LTS o distribución GNU/Linux equivalente.
- 2 GB de RAM recomendados.
- 1 CPU.
- Conexión de red.
- Apache2, Nginx o servidor web equivalente.

---

## PARTE 1 – Preparación del servidor

Para la preparación del servidor, hemos aplicado la configuración descrita en *Entorno de trabajo*:

<img width="617" height="405" alt="image" src="https://github.com/user-attachments/assets/cd7bea52-c102-4130-9d2f-f703d1c1ecbf" />
<img width="850" height="504" alt="image" src="https://github.com/user-attachments/assets/2fba5bb3-02c9-4cb7-99e1-b73150a6fab2" />


```bash
ubuntu@Ubuntu:~$ hostnamectl
 Static hostname: Ubuntu
       Icon name: computer-vm
         Chassis: vm
      Machine ID: 52b4856690484a88a228fb0d654968e9
         Boot ID: 2555730633a24434aefdfefb4adc0a5e
  Virtualization: oracle
Operating System: Ubuntu 26.04 LTS
          Kernel: Linux 7.0.0-22-generic
    Architecture: x86-64
 Hardware Vendor: innotek GmbH
  Hardware Model: VirtualBox
Hardware Version: 1.2
Firmware Version: VirtualBox
   Firmware Date: Fri 2006-12-01
    Firmware Age: 19y 10month 3w 6d
ubuntu@Ubuntu:~$ 
```

```bash
ubuntu@Ubuntu:~$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:6f:02:20 brd ff:ff:ff:ff:ff:ff
    inet 10.0.2.15/24 brd 10.0.2.255 scope global dynamic noprefixroute enp0s3
       valid_lft 80523sec preferred_lft 80523sec
    inet6 fd17:625c:f037:2:a00:27ff:fe6f:220/64 scope global dynamic noprefixroute 
       valid_lft 86231sec preferred_lft 14231sec
    inet6 fe80::a00:27ff:fe6f:220/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
ubuntu@Ubuntu:~$ apache2ctl -S
AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using 127.0.1.1. Set the 'ServerName' directive globally to suppress this message
VirtualHost configuration:
*:80                   127.0.1.1 (/etc/apache2/sites-enabled/000-default.conf:1)
ServerRoot: "/etc/apache2"
Main DocumentRoot: "/var/www/html"
Main ErrorLog: "/var/log/apache2/error.log"
Mutex watchdog-callback: using_defaults
Mutex default: dir="/run/apache2/" mechanism default
PidFile: "/run/apache2/apache2.pid"
Define: DUMP_VHOSTS
Define: DUMP_RUN_CFG
User: name="www-data" id=33 not_used
Group: name="www-data" id=33 not_used
ubuntu@Ubuntu:~$ 
```

En ambas imágenes podemos distinguir los siguientes elementos:

- Sistema Operativo (SO) Ubuntu Linux con entorno gráfico.
- IPv4 con dirección `10.0.2.15/24`.
- Servicio de red disponibilizado, cuyo nombre de interfaz es `enp0s3` donde se muestra el mensaje de estado: `"State UP"`.
- Y el nombre del servidor es visible en la parte superior de la terminal.

---

## PARTE 2 – Instalación y administración del servicio web

Para comenzar con la instalación del servidor web, realizaremos la ejecución de `sudo apt install apache2 -y` en la terminal.

Como podemos ver en la siguiente imagen, a través de la ejecución del comando `sudo systemctl status apache2`, vemos que el servicio está operativo y funcionando en nuestra máquina.

<img width="448" height="295" alt="image" src="https://github.com/user-attachments/assets/48a06697-5aa8-4052-bfec-4b3e80b717f8" />

```bash
ubuntu@Ubuntu:~$ sudo systemctl status apache2
● apache2.service - The Apache HTTP Server
     Loaded: loaded (/usr/lib/systemd/system/apache2.service; enabled; preset: enabled)
     Active: active (running) since Wed 2026-10-28 16:23:59 UTC; 19s ago
 Invocation: e9a1aafa2f4d4b02ae9773f3b43dd684
       Docs: https://httpd.apache.org/docs/2.4/
   Main PID: 7269 (apache2)
     Status: "Total requests: 0; Idle/Busy workers 100/0; Requests/sec: 0; Bytes served/sec: 0 B/sec"
      Tasks: 55 (limit: 5100)
     Memory: 5.5M (peak: 5.8M)
        CPU: 185ms
     CGroup: /system.slice/apache2.service
             ├─7269 /usr/sbin/apache2 -k start -DFOREGROUND
             ├─7291 /usr/sbin/apache2 -k start -DFOREGROUND
             └─7292 /usr/sbin/apache2 -k start -DFOREGROUND

oct 28 16:23:58 Ubuntu systemd[1]: Starting apache2.service - The Apache HTTP Server...
oct 28 16:23:59 Ubuntu apachectl[7269]: AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using 127.0.1.1. Set the 'ServerName' directive globally to suppress this message
oct 28 16:23:59 Ubuntu systemd[1]: Started apache2.service - The Apache HTTP Server.
```

Los comandos a tener en cuenta son los siguientes:

| Uso | Comando |
| :--- | :--- |
| **Instalar servicio** | `sudo apt install apache2 -y` |
| **Iniciar servicio Apache** | `sudo systemctl start apache2` |
| **Detener servicio** | `sudo systemctl stop apache2` |
| **Consultar estado** | `sudo systemctl status apache2` |
| **Comprobar que arranca automáticamente** | `sudo systemctl is-enabled apache2` |
| **Identificar puerto usado por HTTP** | `apache2ctl -S` |

Para identificar el puerto que utiliza el servicio HTTP, se hace uso del comando `apache2ctl -S`, mostrando en pantalla el VirtualHost configurado y el puerto usado, que en nuestro caso es el **80**.

<img width="873" height="143" alt="image" src="https://github.com/user-attachments/assets/f1034c91-a4cc-4e44-86fc-abee3fc6b53c" />


```bash
ubuntu@Ubuntu:~$ apache2ctl -S
AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using 127.0.1.1. Set the 'ServerName' directive globally to suppress this message
VirtualHost configuration:
*:80                   127.0.1.1 (/etc/apache2/sites-enabled/000-default.conf:1)
```

Y como podemos ver a continuación, nuestro servicio web estaría disponibilizado en la dirección indicada en *Preparación del servidor*.

<img width="879" height="594" alt="image" src="https://github.com/user-attachments/assets/241e7f8c-ceb5-4b33-80a0-71d2dc22c0a8" />


---

## PARTE 3 – Despliegue de la página web

Tras comprobar que el servicio web es accesible a través de la IP del servidor, añadiremos los archivos que conformarán la página web. Los sustituiremos en el directorio `/etc/apache2/sites-available` (y en el `DocumentRoot` correspondiente). Como podemos ver en la siguiente imagen, accediendo a la IP del servicio ya no se muestra la página de inicio de Apache, sino el `index` correspondiente a la página de nuestra empresa ficticia **TecnoWeb Solutions**.

<img width="880" height="504" alt="image" src="https://github.com/user-attachments/assets/e3b50dc7-f4cd-4579-8eea-063f3fdea818" />


---

## PARTE 4 – Configuración de www.tecnoweb.local

Para realizar la configuración necesaria que nos permita acceder a la página por la URL y no por la IP, editaremos el fichero `/etc/hosts` donde estableceremos la relación entre la IP y la URL deseada.

<img width="360" height="189" alt="image" src="https://github.com/user-attachments/assets/6a970042-d27a-4828-a509-2454f6507ef6" />


```text
127.0.0.1 localhost
127.0.1.1 Ubuntu
10.0.2.15 www.tecnoweb.local

# The following lines are desirable for IPv6 capable hosts
::1     ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
```

<img width="674" height="425" alt="image" src="https://github.com/user-attachments/assets/ad373786-0f0f-4957-8c90-f1da857ec282" />


---

## PARTE 5 – HTTPS

Tras la necesidad requerida por la empresa de tener acceso mediante HTTPS, vamos a realizar la configuración del servidor haciendo uso de un certificado autofirmado.

Para crear este certificado, debemos realizar los siguientes pasos:

1. Instalamos Certbot y su módulo para Apache:

```bash
sudo apt update
sudo apt install certbot python3-certbot-apache
```

2. Obtenemos e instalamos el certificado para nuestro dominio, en nuestro caso `tecnoweb.local`:

```bash
sudo certbot --apache
```

<img width="613" height="386" alt="image" src="https://github.com/user-attachments/assets/f4f7203c-ab7d-4e89-b8ec-6eede7015f24" />


```apache
SSLEngine on

SSLCertificateFile      /etc/ssl/certs/tecnoweb-selfsigned.crt
SSLCertificateKeyFile   /etc/ssl/private/tecnoweb-selfsigned.key
```

Tras esta configuración tendremos:

- Un certificado que hace posible la creación de un puerto seguro por parte de Apache y poder atender las peticiones con el prefijo `https://`.
- Habilita el cifrado con protocolos `SSL/TLS` protegiendo los datos frente a agentes externos.

<img width="585" height="369" alt="image" src="https://github.com/user-attachments/assets/70df20dd-392f-4aaf-b703-35461327b6ef" />


### Preguntas

#### 1. ¿Qué puerto utiliza HTTPS?
De forma predeterminada, hace uso del **puerto 443** (protocolo TCP), aunque el puerto alternativo podría ser el **8443**, para paneles de control, servicios secundarios y/o interfaces de administración.

#### 2. ¿Para qué sirve un certificado digital?
Un certificado digital se utiliza para encriptar la información que se envía entre un servidor y un cliente. Este certificado se utiliza para que la información que se envía entre el servidor y el cliente no pueda ser leída por terceros.

#### 3. ¿Por qué puede aparecer una advertencia en el navegador al utilizar un certificado autofirmado?
Es debido principalmente a que, al no ser una "credencial" emitida por un organismo oficial de certificación (CA reconocida) y haber sido emitido por el propio servidor, no tenemos forma de autentificar externamente de quién es la identidad.

---

## PARTE 6 – Logs básicos

### Preguntas

#### 1. ¿Dónde se encuentra el log de acceso?
En el directorio de logs por defecto: `${APACHE_LOG_DIR}/access.log` (`/var/log/apache2/access.log`).

<img width="880" height="288" alt="image" src="https://github.com/user-attachments/assets/df0aced7-c503-48e4-b71d-e9f1344b1a07" />


```bash
ubuntu@Ubuntu:~$ sudo tail -f /var/log/apache2/access.log
10.0.2.15 - - [28/Oct/2026:19:51:12 +0000] "GET /assets/favicon.svg HTTP/1.1" 200 3311 "-" "Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:149.0) Gecko/20100101 Firefox/149.0"
10.0.2.15 - - [28/Oct/2026:19:51:55 +0000] "GET / HTTP/1.1" 200 4398 "-" "Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:149.0) Gecko/20100101 Firefox/149.0"
10.0.2.15 - - [28/Oct/2026:19:58:27 +0000] "GET /js/main.js HTTP/1.1" 200 3447 "https://www.tecnoweb.local/" "Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:149.0) Gecko/20100101 Firefox/149.0"
10.0.2.15 - - [28/Oct/2026:19:58:27 +0000] "GET /css/styles.css HTTP/1.1" 200 4765 "https://www.tecnoweb.local/" "Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:149.0) Gecko/20100101 Firefox/149.0"
10.0.2.15 - - [28/Oct/2026:19:58:27 +0000] "GET /assets/logo.svg HTTP/1.1" 304 269 "https://www.tecnoweb.local/" "Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:149.0) Gecko/20100101 Firefox/149.0"
```

#### 2. ¿Dónde se encuentra el log de errores?
En `${APACHE_LOG_DIR}/error.log` (`/var/log/apache2/error.log`).

<img width="881" height="249" alt="image" src="https://github.com/user-attachments/assets/dbeeb3d6-524d-4db9-9da3-b58790e2299e" />


```bash
ubuntu@Ubuntu:~$ sudo tail -f /var/log/apache2/error.log
[Wed Oct 28 19:32:49.017141 2026] [mpm_event:notice] [pid 14421:tid 14421] AH00493: SIGUSR1 received. Doing graceful restart
[Wed Oct 28 19:32:49.024724 2026] [ssl:warn] [pid 14421:tid 14421] AH01906: www.tecnoweb.local:443:0 server certificate is a CA certificate (BasicConstraints: CA == TRUE !?)
[Wed Oct 28 19:32:49.024724 2026] [ssl:warn] [pid 14421:tid 14421] AH01909: www.tecnoweb.local:443:0 server certificate does NOT include an ID which matches the server name
[Wed Oct 28 19:32:49.024724 2026] [mpm_event:notice] [pid 14421:tid 14421] AH00489: Apache/2.4.66 (Ubuntu) OpenSSL/3.5.5 configured -- resuming normal operations
[Wed Oct 28 19:32:49.024724 2026] [core:notice] [pid 14421:tid 14421] AH00094: Command line: '/usr/sbin/apache2 -D FOREGROUND'
```

#### 3. ¿Qué significa el código HTTP 404?
El error **404** (o *404 Not Found*) hace referencia a un código de estado de respuesta HTTP que nos indica que el cliente pudo comunicarse con el servidor al que se quiere acceder, pero el recurso o la página solicitada no se ha encontrado.

#### 4. ¿Para qué pueden servir los logs a un administrador de sistemas?
Los logs (o archivos de registro) sirven para que un administrador de sistemas pueda consultar un historial de todo lo que ocurre en un equipo, una red, una aplicación, una base de datos... de forma detallada. Como principales utilidades podemos destacar:

- **Monitorización del rendimiento** (consumo de recursos, latencia, cuellos de botella en el servidor...).
- **Detección de intrusiones** (identificación de accesos no autorizados, de fuerza bruta, comportamientos extraños de la red...).
- **Auditoría y seguridad** (registro de accesos, intentos de inicio de sesión exitosos y/o fallidos, cambios de configuración, historial de ejecución de comandos...).
- **Diagnóstico de fallos y errores** (encontrar la raíz de un fallo de sistema, servicios que dejaron de funcionar...).

---

## PARTE 7 – Comprobación final

- **El servidor GNU/Linux funciona correctamente:**

<img width="617" height="405" alt="image" src="https://github.com/user-attachments/assets/9a6250f0-4c09-4605-a1f6-bbf6501695a1" />


- **Tiene conectividad:**

<img width="850" height="504" alt="image" src="https://github.com/user-attachments/assets/f0620ef1-0056-444c-bbeb-5a5eae41a67f" />


- **El servicio web está iniciado:**

<img width="448" height="295" alt="image" src="https://github.com/user-attachments/assets/3d0c20a8-ba9c-46af-9284-45e29e34972c" />


- **La página proporcionada se visualiza:**

<img width="879" height="594" alt="image" src="https://github.com/user-attachments/assets/728e7095-5781-433e-8d4d-6bb437626d17" />


- **`http://www.tecnoweb.local` funciona:**

<img width="674" height="425" alt="image" src="https://github.com/user-attachments/assets/0c586f94-cefc-43ce-a3b9-0afcc046297a" />


- **`https://www.tecnoweb.local` funciona:**

<img width="585" height="369" alt="image" src="https://github.com/user-attachments/assets/83b1eb2f-8abb-4a7d-923c-8984008ad58e" />


- **Puedes localizar los logs del servidor:**

<img width="880" height="288" alt="image" src="https://github.com/user-attachments/assets/72efed2f-636e-42c2-8aa7-b780f203a06c" />


---

## Bibliografía

1. *SSL - Instalación de Certificado en Servidor con Debian o Ubuntu vía SSH*
2. *Cómo instalar el servidor web Apache en Ubuntu 20.04* | DigitalOcean
3. *Cómo instalar Apache en Ubuntu 22.04* | EXTASSIS NETwork Tutoriales
4. *1.2. Los archivos de configuración de Apache | Despliegue de diferentes tipos de servidores* | Red Hat Enterprise Linux 8 | Red Hat Documentation
5. *Tutorial del Servidor Apache HTTP: Ficheros `.htaccess`* | Servidor HTTP Apache Versión 2.4
6. *Archivos de Registro (Log Files)* | Servidor HTTP Apache
7. *Archivos de registro del servidor Apache* | NinjaOne
8. *Configurar dominios ficticios (DNS) a nivel local* | ochobitshacenunbyte
9. *Configuración de HTTPS en nuestro VPS*
