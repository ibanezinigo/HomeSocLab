# Capítulo 1 — Montaje completo del Home SOC Lab

Este capítulo explica paso a paso cómo construir desde cero un pequeño laboratorio de ciberseguridad orientado a monitorización, análisis de eventos, Active Directory, Windows, Linux, Sysmon y Wazuh.

Al finalizar tendremos una infraestructura similar a una pequeña red corporativa:

```text
                         HOME SOC LAB

                          VMware
                            │
                  VMnet2 - Host Only
                   192.168.50.0/24
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
      DC01                WS01                SRV01
192.168.50.10       192.168.50.20       192.168.50.30
Windows Server       Windows 11          Ubuntu Server
     │                   │                   │
     │                   │                   │
     │                   │                   │
     └───────────────────┼───────────────────┘
                         │
                         ▼
                       SOC01
                  192.168.50.50
                   Ubuntu Server
                         │
                  ┌──────┴──────┐
                  │             │
                Wazuh        NIC NAT
                  │             │
                  │             ▼
                  │          Internet
                  │
                  ▼
              Monitoring


                  KALI01
              192.168.50.40
                    │
                    ▼
          Simulación controlada
```

---

# 1. Objetivo del laboratorio

El laboratorio permitirá aprender de forma práctica:

* Active Directory.
* DNS.
* Kerberos.
* LDAP.
* Windows Event Logs.
* Group Policy.
* Advanced Audit Policy.
* PowerShell Logging.
* Sysmon.
* Linux Logging.
* Wazuh.
* Centralización de eventos.
* Threat Hunting.
* Correlación de eventos.
* Detección.
* MITRE ATT&CK.
* Análisis de procesos.
* Autenticaciones.
* Simulación controlada de actividad adversaria.

La arquitectura inicial estará formada por cinco máquinas virtuales.

| Máquina | Sistema operativo   |    RAM | CPU | Disco | Función                 |
| ------- | ------------------- | -----: | --: | ----: | ----------------------- |
| DC01    | Windows Server 2022 | 4-6 GB |   2 | 60 GB | Active Directory + DNS  |
| WS01    | Windows 11 Pro      |   6 GB |   2 | 64 GB | Workstation corporativa |
| SRV01   | Ubuntu Server       | 2-4 GB |   2 | 40 GB | Servidor Linux          |
| KALI01  | Kali Linux          |   4 GB |   2 | 40 GB | Simulación controlada   |
| SOC01   | Ubuntu Server       |   8 GB |   4 | 80 GB | Wazuh                   |

No es necesario ejecutar todas las máquinas simultáneamente durante la instalación.

---

# 2. Hipervisor

Se utiliza:

```text
VMware Workstation Pro
```

El host utilizado puede ser Windows 10 u 11.

VMware Workstation Player ya no es necesario para este laboratorio.

---

# 3. Diseño de red

Antes de desplegar Active Directory conviene definir correctamente la red.

No conectaremos las máquinas del laboratorio directamente mediante `Bridged`.

Crearemos una red privada VMware.

## 3.1 Crear VMnet2

En VMware Workstation:

```text
Edit
→ Virtual Network Editor
→ Change Settings
→ Add Network
```

Seleccionar:

```text
VMnet2
```

Configurar:

```text
Network type:
Host-only

Subnet IP:
192.168.50.0

Subnet mask:
255.255.255.0
```

Desactivar:

```text
Use local DHCP service to distribute IP addresses to VMs
```

Mantener activado:

```text
Connect a host virtual adapter to this network
```

Resultado:

```text
VMnet2
192.168.50.0/24

VMware DHCP: OFF
Host Adapter: ON
Internet: NO
```

---

# 4. Plan de direccionamiento

Utilizaremos direcciones estáticas.

```text
DC01      192.168.50.10
WS01      192.168.50.20
SRV01     192.168.50.30
KALI01    192.168.50.40
SOC01     192.168.50.50
```

DC01 funcionará también como servidor DNS para el dominio.

---

# 5. Instalación de DC01

## 5.1 Crear la máquina virtual

Crear una VM:

```text
Name:
DC01

Operating System:
Windows Server 2022

RAM:
4-6 GB

CPU:
2 vCPU

Disk:
60 GB

Network:
VMnet2
```

Instalar:

```text
Windows Server 2022 Standard
Desktop Experience
```

Se recomienda Desktop Experience para este laboratorio porque facilita el aprendizaje de:

```text
Active Directory Users and Computers
DNS Manager
Group Policy Management
Event Viewer
Server Manager
```

---

# 6. Renombrar DC01

Después de instalar Windows Server:

```text
Server Manager
→ Local Server
→ Computer Name
```

Cambiar el nombre a:

```text
DC01
```

Reiniciar.

---

# 7. Configuración IP de DC01

Abrir:

```text
Win + R
```

Ejecutar:

```text
ncpa.cpl
```

Ir a:

```text
Ethernet
→ Properties
→ Internet Protocol Version 4
```

Configurar:

```text
IP:
192.168.50.10

Subnet mask:
255.255.255.0

Default gateway:
[Vacío]

Preferred DNS:
192.168.50.10
```

Aunque DNS todavía no esté instalado, esta será la dirección que utilizará DC01 cuando se convierta en servidor DNS.

Comprobar:

```powershell
ipconfig /all
```

Resultado esperado:

```text
IPv4 Address:
192.168.50.10

Subnet Mask:
255.255.255.0

Default Gateway:
-

DNS:
192.168.50.10
```

---

# 8. Instalar Active Directory

Abrir:

```text
Server Manager
→ Manage
→ Add Roles and Features
```

Seleccionar:

```text
Role-based or feature-based installation
```

Seleccionar DC01.

Activar:

```text
Active Directory Domain Services
```

Aceptar:

```text
Add Features
```

Completar la instalación.

---

# 9. Promocionar DC01 a Domain Controller

Después de instalar AD DS aparecerá una notificación en Server Manager.

Seleccionar:

```text
Promote this server to a domain controller
```

Elegir:

```text
Add a new forest
```

Dominio:

```text
corp.test
```

Utilizamos `.test` porque está destinado a entornos de prueba.

---

# 10. Configuración del Domain Controller

Configurar:

```text
Forest functional level:
Windows Server 2016

Domain functional level:
Windows Server 2016
```

Activar:

```text
DNS Server
Global Catalog
```

No activar:

```text
Read Only Domain Controller
```

Configurar una contraseña DSRM exclusiva del laboratorio.

---

# 11. NetBIOS

Windows debería proponer:

```text
CORP
```

Mantener ese valor.

Los usuarios podrán identificarse como:

```text
CORP\usuario
```

---

# 12. Rutas de Active Directory

Mantener:

```text
Database:
C:\Windows\NTDS

Logs:
C:\Windows\NTDS

SYSVOL:
C:\Windows\SYSVOL
```

Completar la promoción.

DC01 se reiniciará.

---

# 13. Verificar Active Directory

Después del reinicio iniciar sesión como:

```text
CORP\Administrator
```

Abrir PowerShell:

```powershell
Get-ADDomain
```

Y:

```powershell
Get-ADForest
```

El dominio debería aparecer como:

```text
corp.test
```

---

# 14. Crear estructura de OUs

Abrir:

```text
Server Manager
→ Tools
→ Active Directory Users and Computers
```

Crear:

```text
LAB-Users
LAB-Workstations
LAB-Servers
LAB-Service-Accounts
LAB-Groups
```

Resultado:

```text
corp.test
│
├── Domain Controllers
│
├── LAB-Users
│
├── LAB-Workstations
│
├── LAB-Servers
│
├── LAB-Service-Accounts
│
└── LAB-Groups
```

---

# 15. Crear usuarios

Dentro de:

```text
LAB-Users
```

Crear varios usuarios ficticios.

Ejemplo:

```text
m.lopez
j.garcia
l.perez
i.user
i.admin
```

Utilizar exclusivamente contraseñas de laboratorio.

No reutilizar credenciales personales.

---

# 16. Crear grupos

En:

```text
LAB-Groups
```

Crear:

```text
GG-Employees
GG-IT-Admins
GG-Finance
GG-HR
```

Configuración:

```text
Group scope:
Global

Group type:
Security
```

Asignar usuarios de ejemplo.

---

# 17. Crear cuentas de servicio

En:

```text
LAB-Service-Accounts
```

Crear usuarios:

```text
svc_backup
svc_web
```

Estas cuentas representarán servicios del entorno.

Para el laboratorio:

```text
User must change password:
OFF

Password never expires:
ON
```

No añadirlas a:

```text
Domain Admins
```

Más adelante servirán para estudiar:

```text
Kerberos
SPN
Service Accounts
Credential Access
```

---

# 18. Crear GPO de auditoría para Domain Controllers

Abrir:

```text
Server Manager
→ Tools
→ Group Policy Management
```

En:

```text
Domain Controllers
```

crear:

```text
SOC - Domain Controller Auditing
```

Configurar:

```text
Computer Configuration
→ Policies
→ Windows Settings
→ Security Settings
→ Advanced Audit Policy Configuration
```

Activar inicialmente:

```text
Credential Validation
Kerberos Authentication Service
User Account Management
Security Group Management
Computer Account Management
Logon
Logoff
Special Logon
Process Creation
```

---

# 19. Instalación de WS01

Crear una nueva VM:

```text
Name:
WS01

Operating System:
Windows 11 Pro

RAM:
6 GB

CPU:
2 vCPU

Disk:
64 GB

Network:
VMnet2
```

Windows 11 Pro es suficiente para:

```text
Active Directory
Group Policy
Sysmon
PowerShell Logging
Wazuh Agent
Windows Defender
```

---

# 20. Configurar WS01

Renombrar:

```text
WS01
```

Configurar IPv4:

```text
IP:
192.168.50.20

Mask:
255.255.255.0

Gateway:
[Vacío]

DNS:
192.168.50.10
```

---

# 21. Verificar comunicación

Desde WS01:

```powershell
ping 192.168.50.10
```

Comprobar DNS:

```powershell
nslookup dc01.corp.test
```

Resultado esperado:

```text
192.168.50.10
```

---

# 22. Unir WS01 al dominio

Ejecutar:

```text
sysdm.cpl
```

Ir a:

```text
Computer Name
→ Change
```

Seleccionar:

```text
Domain
```

Introducir:

```text
corp.test
```

Utilizar:

```text
CORP\Administrator
```

para autorizar el Domain Join.

Reiniciar.

---

# 23. Mover WS01 a su OU

En DC01:

```text
Active Directory Users and Computers
→ Computers
```

Mover:

```text
WS01
```

a:

```text
LAB-Workstations
```

Resultado:

```text
corp.test
└── LAB-Workstations
    └── WS01
```

---

# 24. Primer login de dominio

En WS01 seleccionar:

```text
Other user
```

Iniciar sesión con:

```text
CORP\m.lopez
```

o cualquier usuario ficticio creado.

Comprobar:

```powershell
whoami
```

Resultado:

```text
corp\m.lopez
```

Comprobar Domain Controller:

```powershell
echo $env:LOGONSERVER
```

Resultado:

```text
\\DC01
```

---

# 25. Crear GPO para Workstations

En DC01:

```text
Group Policy Management
→ corp.test
→ LAB-Workstations
```

Crear:

```text
SOC - Workstation Auditing
```

---

# 26. Activar Process Creation Auditing

Editar la GPO:

```text
Computer Configuration
→ Policies
→ Windows Settings
→ Security Settings
→ Advanced Audit Policy Configuration
→ Audit Policies
→ Detailed Tracking
→ Audit Process Creation
```

Configurar:

```text
Configure the following audit events:
ON

Success:
ON
```

---

# 27. Activar command line en Event ID 4688

Ir a:

```text
Computer Configuration
→ Policies
→ Administrative Templates
→ System
→ Audit Process Creation
```

Activar:

```text
Include command line in process creation events
```

---

# 28. Activar PowerShell Logging

Ir a:

```text
Computer Configuration
→ Policies
→ Administrative Templates
→ Windows Components
→ Windows PowerShell
```

Activar:

```text
Turn on PowerShell Script Block Logging
```

También:

```text
Turn on Module Logging
```

Configurar módulo:

```text
*
```

---

# 29. Forzar Advanced Audit Policy

En la misma GPO:

```text
Computer Configuration
→ Policies
→ Windows Settings
→ Security Settings
→ Local Policies
→ Security Options
```

Activar:

```text
Audit:
Force audit policy subcategory settings
(Windows Vista or later)
to override audit policy category settings
```

---

# 30. Aplicar la GPO

En WS01, PowerShell como administrador:

```powershell
gpupdate /force
```

Comprobar:

```powershell
gpresult /scope computer /r
```

Debe aparecer:

```text
SOC - Workstation Auditing
```

Comprobar auditoría:

```powershell
auditpol /get /subcategory:"Process Creation"
```

Resultado esperado:

```text
Process Creation    Success
```

---

# 31. Verificar Event ID 4688

Ejecutar:

```powershell
cmd.exe /c "whoami"
```

Abrir:

```text
Event Viewer
→ Windows Logs
→ Security
```

Filtrar:

```text
4688
```

Deberían aparecer eventos:

```text
A new process has been created
```

con información similar a:

```text
New Process Name
Command Line
Account Name
Process ID
```

---

# 32. Verificar PowerShell Event ID 4104

Abrir:

```text
Applications and Services Logs
→ Microsoft
→ Windows
→ PowerShell
→ Operational
```

Buscar:

```text
4104
```

Ejecutar:

```powershell
Get-Process
```

y comprobar que PowerShell genera Script Block Logging.

---

# 33. Instalar Sysmon

Antes de instalar Sysmon se recomienda crear un snapshot de WS01.

Ejemplo:

```text
03-Before-Sysmon
```

Instalar Microsoft Sysmon utilizando una configuración XML orientada a detección.

Una opción es utilizar una configuración basada en:

```text
Sysmon Modular
```

Organizar los archivos:

```text
C:\SOC\
│
├── Sysmon64.exe
└── sysmonconfig.xml
```

Instalar desde PowerShell como administrador:

```powershell
cd C:\SOC
.\Sysmon64.exe -accepteula -i .\sysmonconfig.xml
```

---

# 34. Verificar Sysmon

Abrir:

```text
Event Viewer
→ Applications and Services Logs
→ Microsoft
→ Windows
→ Sysmon
→ Operational
```

Ejecutar:

```powershell
cmd.exe /c "whoami"
```

Buscar:

```text
Event ID 1
```

Comprobar campos como:

```text
Image
CommandLine
ParentImage
ParentCommandLine
User
ProcessId
ProcessGuid
Hashes
```

---

# 35. Relación padre-hijo de procesos

Sysmon permite observar árboles de procesos.

Ejemplo:

```text
explorer.exe
      │
      ▼
powershell.exe
      │
      ▼
cmd.exe
      │
      ▼
whoami.exe
```

Este tipo de información será fundamental durante el análisis posterior.

---

# 36. Crear SOC01

Crear nueva máquina virtual:

```text
Name:
SOC01

Operating System:
Ubuntu Server 24.04 LTS

RAM:
8 GB

CPU:
4 vCPU

Disk:
80 GB
```

SOC01 tendrá DOS adaptadores.

---

# 37. Adaptadores de SOC01

NIC 1:

```text
Custom
VMnet2
```

NIC 2:

```text
NAT
```

Resultado:

```text
SOC01
│
├── NIC 1 → LAB
└── NIC 2 → Internet
```

---

# 38. Configuración de red durante Ubuntu

Normalmente VMware mostrará interfaces similares a:

```text
ens33
ens34
```

La interfaz sin DHCP probablemente será VMnet2.

Configurar:

```text
ens33

Subnet:
192.168.50.0/24

Address:
192.168.50.50

Gateway:
[Vacío]

DNS:
192.168.50.10

Search Domain:
corp.test
```

La interfaz NAT:

```text
ens34
DHCP
```

---

# 39. Configuración de almacenamiento de SOC01

Utilizar:

```text
Use entire disk
LVM
```

Para 80 GB:

```text
/boot    2 GB
/       ~76 GB
```

No es necesario utilizar LUKS para este laboratorio.

---

# 40. Perfil de SOC01

Configurar:

```text
Your name:
SOC Administrator

Server name:
soc01

Username:
socadmin
```

Utilizar una contraseña exclusiva del laboratorio.

---

# 41. Ubuntu Pro

Seleccionar:

```text
Skip for now
```

---

# 42. SSH

Activar:

```text
Install OpenSSH server
```

Inicialmente se puede permitir autenticación por contraseña.

No importar claves todavía.

---

# 43. Featured Server Snaps

No instalar ninguno.

Completar instalación.

---

# 44. Instalar open-vm-tools

En SOC01:

```bash
sudo apt update
sudo apt install open-vm-tools -y
```

Comprobar:

```bash
systemctl status open-vm-tools
```

---

# 45. Administrar SOC01 mediante SSH

Desde el host Windows:

```powershell
ssh socadmin@192.168.50.50
```

Esto permite trabajar cómodamente sin depender de la consola de VMware.

---

# 46. Verificar interfaces de SOC01

Ejecutar:

```bash
ip -br a
```

Resultado esperado:

```text
ens33    192.168.50.50/24
ens34    192.168.222.x/24
```

Comprobar rutas:

```bash
ip route
```

Resultado esperado:

```text
default via 192.168.222.2 dev ens34

192.168.50.0/24 dev ens33
```

La ruta por defecto debe utilizar únicamente la NIC NAT.

---

# 47. Comprobar conectividad

Desde SOC01:

```bash
ping -c 3 192.168.50.10
```

Debe alcanzar DC01.

Después:

```bash
ping -c 3 192.168.50.20
```

Debe alcanzar WS01.

Si WS01 bloquea ICMP, crear en WS01 una regla de firewall limitada a la red del laboratorio:

```powershell
New-NetFirewallRule `
-DisplayName "SOC LAB - Allow ICMPv4 from LAB" `
-Direction Inbound `
-Protocol ICMPv4 `
-IcmpType 8 `
-RemoteAddress 192.168.50.0/24 `
-Action Allow
```

No es recomendable desactivar completamente Windows Firewall.

---

# 48. Instalar Wazuh

En SOC01 instalar Wazuh utilizando un despliegue all-in-one.

Conceptualmente:

```text
SOC01
│
├── Wazuh Manager
├── Wazuh Indexer
└── Wazuh Dashboard
```

Después de instalar comprobar servicios:

```bash
sudo systemctl status wazuh-manager
sudo systemctl status wazuh-indexer
sudo systemctl status wazuh-dashboard
```

---

# 49. Acceder al Wazuh Dashboard

Desde el host:

```text
https://192.168.50.50
```

Utilizar las credenciales generadas durante la instalación.

---

# 50. Instalar Wazuh Agent en WS01

Desde Wazuh:

```text
Endpoint Management
→ Deploy New Agent
```

Seleccionar:

```text
Windows
```

Manager:

```text
192.168.50.50
```

Agent Name:

```text
WS01
```

Instalar el agente en WS01.

Comprobar:

```powershell
Get-Service WazuhSvc
```

Resultado esperado:

```text
Running
```

---

# 51. Verificar agente

En Wazuh:

```text
WS01
Status: Active
```

En este momento tenemos:

```text
WS01
 │
 │
 ▼
Wazuh Agent
 │
 │
 ▼
SOC01
 │
 ▼
Wazuh
```

---

# 52. Configurar logs recogidos por Wazuh

En WS01:

```text
C:\Program Files (x86)\ossec-agent\ossec.conf
```

Comprobar Security:

```xml
<localfile>
  <location>Security</location>
  <log_format>eventchannel</log_format>
</localfile>
```

Sysmon:

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

Añadir PowerShell:

```xml
<localfile>
  <location>Microsoft-Windows-PowerShell/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

Reiniciar:

```powershell
Restart-Service WazuhSvc
```

---

# 53. Comprobar Sysmon desde Wazuh

Generar actividad:

```powershell
cmd.exe /c "whoami"
```

En Wazuh:

```text
Threat Hunting
→ Events
```

Filtrar:

```text
agent.name: WS01
```

y:

```text
data.win.system.eventID: 1
```

Buscar campos:

```text
data.win.eventdata.image
data.win.eventdata.commandLine
data.win.eventdata.parentImage
data.win.eventdata.user
data.win.eventdata.processId
data.win.eventdata.processGuid
```

---

# 54. Comprobar PowerShell desde Wazuh

Ejecutar:

```powershell
Get-Process
```

Buscar:

```text
data.win.system.eventID: 4104
```

Examinar:

```text
data.win.eventdata.scriptBlockText
```

---

# 55. Instalar SRV01

Crear una nueva VM:

```text
Name:
SRV01

Operating System:
Ubuntu Server 24.04 LTS

RAM:
2-4 GB

CPU:
2

Disk:
40 GB

Network:
VMnet2
```

Configurar:

```text
IP:
192.168.50.30

Network:
192.168.50.0/24

Gateway:
[Vacío]

DNS:
192.168.50.10
```

Hostname:

```text
srv01
```

Instalar:

```text
OpenSSH Server
```

---

# 56. Función de SRV01

SRV01 se utilizará posteriormente como:

```text
Linux Server
│
├── SSH
├── Web Server
├── Linux Authentication Logs
├── System Logs
└── Wazuh Agent
```

Permitirá estudiar telemetría distinta a Windows.

---

# 57. Instalar KALI01

Crear VM:

```text
Name:
KALI01

Operating System:
Kali Linux

RAM:
4 GB

CPU:
2

Disk:
40 GB

Network:
VMnet2
```

Configurar:

```text
IP:
192.168.50.40

Mask:
255.255.255.0

Gateway:
[Vacío]
```

Kali permanecerá normalmente aislada de Internet.

---

# 58. Función de KALI01

KALI01 se utilizará exclusivamente contra sistemas del propio laboratorio.

Arquitectura:

```text
KALI01
   │
   │ actividad controlada
   ▼
WS01 / SRV01 / DC01
   │
   │ generan telemetría
   ▼
Wazuh
```

La finalidad no será únicamente comprobar si una acción funciona.

El objetivo será observar:

```text
¿Qué logs genera?

¿Qué detecta Sysmon?

¿Qué ve Windows Security?

¿Qué ve PowerShell?

¿Qué recibe Wazuh?

¿Qué regla se dispara?
```

---

# 59. Arquitectura final

Cuando todas las máquinas estén desplegadas:

```text
                         INTERNET
                            │
                       VMware NAT
                            │
                           SOC01
                     192.168.50.50
                            │
                            │
                    VMnet2 Host Only
                    192.168.50.0/24
                            │
        ┌──────────┬────────┼────────┬──────────┐
        │          │        │        │          │
        ▼          ▼        ▼        ▼          ▼

      DC01       WS01     SRV01    KALI01     SOC01

      .10         .20       .30      .40        .50

     Windows    Windows    Linux     Kali      Ubuntu
     Server       11
        │          │         │
        │          │         │
        ▼          ▼         ▼
      Logs       Logs      Logs
        │          │         │
        └──────────┼─────────┘
                   │
                   ▼
                Wazuh
```

---

# 60. Fuentes de telemetría iniciales

## WS01

```text
Windows Security
PowerShell Operational
Sysmon Operational
Application
System
```

## DC01

Posteriormente:

```text
Windows Security
Kerberos
Account Management
Authentication
Group Management
DNS
Sysmon
```

## SRV01

Posteriormente:

```text
auth.log
syslog
journald
SSH
Web server logs
auditd
```

---

# 61. Event IDs iniciales

## Windows Security

```text
4624    Successful Logon
4625    Failed Logon
4672    Special Privileges
4688    Process Creation
4720    User Created
4728    Member Added to Global Group
4732    Member Added to Local Group
4768    Kerberos TGT Request
4769    Kerberos Service Ticket Request
```

## PowerShell

```text
4104    Script Block Logging
```

## Sysmon

```text
1       Process Create
3       Network Connection
10      Process Access
11      File Create
12-14   Registry
22      DNS Query
```

---

# 62. Snapshots recomendados

Es recomendable crear snapshots después de cada fase importante.

## DC01

```text
01-Windows-Clean
02-AD-Configured
03-Auditing-Configured
```

## WS01

```text
01-Windows-Clean
02-Domain-Joined
03-Before-Sysmon
04-Sysmon-Wazuh-Working
```

## SOC01

```text
01-Ubuntu-Clean-Network
02-Wazuh-Installed
```

Esto permite volver rápidamente a un estado funcional.

---

# 63. Reglas básicas de seguridad del laboratorio

Aunque sea un entorno de pruebas, conviene aplicar ciertas reglas.

No utilizar:

```text
Contraseñas reales
Credenciales personales
Tokens reales
API keys reales
Documentos personales
```

No utilizar Bridged para las máquinas víctima salvo que exista una razón específica.

Mantener normalmente:

```text
DC01       SIN Internet
WS01       SIN Internet
SRV01      SIN Internet
KALI01     SIN Internet
```

SOC01 puede disponer de NAT para actualizaciones y herramientas.

No convertir SOC01 accidentalmente en router entre VMnet2 e Internet.

---

# 64. Resultado del capítulo

Al terminar este capítulo tendremos una pequeña infraestructura corporativa funcional:

```text
Active Directory
       │
       ▼
Windows Workstation
       │
       ▼
Windows + Sysmon + PowerShell Logs
       │
       ▼
Wazuh Agent
       │
       ▼
SOC01
       │
       ▼
Wazuh Manager
       │
       ▼
Indexer
       │
       ▼
Dashboard
       │
       ▼
Threat Hunting
```

También tendremos preparados:

```text
SRV01
```

para estudiar Linux y:

```text
KALI01
```

para generar actividad controlada.

La infraestructura básica del laboratorio queda así finalizada.

El siguiente capítulo puede centrarse completamente en:

```text
Eventos
Detecciones
Alertas
Threat Hunting
Triage
Correlación
MITRE ATT&CK
Timelines
Investigaciones
```

sin necesidad de volver continuamente a la instalación de la infraestructura.
