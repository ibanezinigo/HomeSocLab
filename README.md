# Home SOC Lab

Laboratorio doméstico de ciberseguridad orientado al aprendizaje práctico de monitorización, centralización de logs, análisis de eventos, Active Directory, Sysmon, PowerShell Logging y Wazuh.

El objetivo es construir progresivamente una pequeña infraestructura corporativa virtualizada que permita generar actividad controlada, recopilar telemetría y analizarla desde un SIEM.

---

# 1. Objetivos

Este laboratorio está diseñado para practicar conceptos como:

- Active Directory.
- Windows Event Logs.
- Advanced Audit Policy.
- Group Policy Objects (GPO).
- Sysmon.
- PowerShell Logging.
- Centralización de logs.
- Wazuh.
- Threat Hunting.
- Análisis de procesos.
- Correlación de eventos.
- Autenticación Windows.
- Kerberos.
- DNS.
- Monitorización de sistemas Linux.
- MITRE ATT&CK.
- Creación y ajuste de reglas de detección.
- Simulación controlada de actividad adversaria.

La idea principal no es simplemente generar alertas, sino entender el recorrido completo de la información:

```text
Actividad
   │
   ▼
Sistema operativo
   │
   ▼
Fuente de telemetría
   │
   ▼
Agente
   │
   ▼
SIEM
   │
   ▼
Detección
   │
   ▼
Investigación
```

---

# 2. Arquitectura

El laboratorio utiliza VMware Workstation y una red virtual aislada.

## Máquinas

| Host | Sistema operativo | RAM aprox. | Función |
|---|---|---:|---|
| DC01 | Windows Server 2022 | 4-6 GB | Active Directory, DNS, Kerberos, LDAP |
| WS01 | Windows 11 Pro | 6 GB | Workstation Windows |
| SRV01 | Ubuntu Server | 2-4 GB | Servidor Linux, SSH y servicios web |
| KALI01 | Kali Linux | 4 GB | Simulación controlada de actividad |
| SOC01 | Ubuntu Server | 8-12 GB | Wazuh y herramientas de monitorización |

Estado actual:

```text
DC01    [OK]
WS01    [OK]
SOC01   [OK]
SRV01   [PENDIENTE]
KALI01  [PENDIENTE]
```

---

# 3. Diseño de red

Se utiliza una red VMware Host-only dedicada:

```text
VMnet2
192.168.50.0/24
```

Direcciones principales:

```text
DC01     192.168.50.10
WS01     192.168.50.20
SOC01    192.168.50.50
```

Arquitectura:

```text
                  VMnet2
             192.168.50.0/24
                    │
       ┌────────────┼────────────┐
       │            │            │
      DC01         WS01         SOC01
     .50.10       .50.20       .50.50
                                   │
                                   │ segunda NIC
                                   ▼
                              VMware NAT
                                   │
                                   ▼
                               Internet
```

DC01 y WS01 permanecen normalmente sin acceso directo a Internet.

SOC01 dispone de dos interfaces:

```text
ens33
192.168.50.50/24
Red del laboratorio

ens34
192.168.222.x/24
VMware NAT
```

La ruta por defecto utiliza exclusivamente la interfaz NAT:

```text
default via 192.168.222.2 dev ens34
```

Mientras que:

```text
192.168.50.0/24 dev ens33
```

permite la comunicación con los sistemas del laboratorio.

Esto permite que SOC01 tenga acceso a Internet para actualizaciones e instalación de herramientas sin proporcionar automáticamente acceso a Internet a las máquinas monitorizadas.

---

# 4. DC01 - Domain Controller

## Sistema

```text
Windows Server 2022
Hostname: DC01
IP: 192.168.50.10
```

DC01 proporciona:

```text
Active Directory Domain Services
DNS
Kerberos
LDAP
Group Policy
```

Dominio utilizado:

```text
corp.test
```

La estructura básica queda:

```text
corp.test
│
├── Domain Controllers
│     └── DC01
│
├── LAB-Workstations
│     └── WS01
│
├── LAB-Users
│
├── LAB-Groups
│
├── LAB-Service-Accounts
│     ├── svc_backup
│     └── svc_web
│
└── LAB-Servers
```

Esta estructura permite separar equipos, usuarios, servidores y cuentas de servicio y aplicar políticas diferentes mediante GPO.

---

# 5. WS01 - Windows Workstation

## Sistema

```text
Windows 11 Pro
Hostname: WS01
IP: 192.168.50.20
DNS: 192.168.50.10
```

WS01 está unido al dominio:

```text
corp.test
```

y su objeto de equipo se encuentra en:

```text
OU=LAB-Workstations
```

Arquitectura:

```text
WS01
 │
 │ DNS
 ▼
DC01
 │
 ├── Active Directory
 ├── DNS
 └── Kerberos
```

---

# 6. Usuarios locales y usuarios de dominio

Es importante diferenciar entre cuentas locales y cuentas almacenadas en Active Directory.

Ejemplo de cuenta local:

```text
WS01\localadmin
```

Esta identidad existe únicamente en WS01.

Ejemplo de cuenta de dominio:

```text
CORP\usuario
```

Esta identidad está gestionada por Active Directory.

Conceptualmente:

```text
WS01\localadmin
      │
      └── SAM local de WS01


CORP\usuario
      │
      └── Active Directory
              │
              └── DC01
```

---

# 7. Configuración de auditoría mediante GPO

Se creó una Group Policy:

```text
SOC - Workstation Auditing
```

enlazada a:

```text
LAB-Workstations
```

El objetivo es aumentar la telemetría disponible en las estaciones Windows.

Entre las configuraciones utilizadas se encuentra:

```text
Computer Configuration
└── Policies
    └── Windows Settings
        └── Security Settings
            └── Advanced Audit Policy
                └── Detailed Tracking
                    └── Audit Process Creation
```

Configurado para registrar:

```text
Success
```

También se habilitó:

```text
Audit:
Force audit policy subcategory settings
to override audit policy category settings
```

Esto permite utilizar las subcategorías avanzadas de auditoría en lugar de depender únicamente de las categorías tradicionales.

---

# 8. Verificación de Group Policy

Una parte importante de la configuración fue comprobar que las políticas no solamente existían, sino que realmente estaban aplicándose.

Para comprobar las GPO aplicadas:

```powershell
gpresult /scope computer /r
```

Resultado esperado:

```text
Applied Group Policy Objects
----------------------------
SOC - Workstation Auditing
Default Domain Policy
```

Para comprobar la política efectiva de creación de procesos:

```powershell
auditpol /get /subcategory:"Process Creation"
```

Resultado esperado:

```text
Process Creation    Success
```

Durante la configuración se observó una situación en la que la GPO aparecía como aplicada pero:

```text
Process Creation    No Auditing
```

Esto demuestra una diferencia importante:

```text
GPO aplicada
     ≠
configuración necesariamente efectiva
```

Para diagnosticar problemas de este tipo resultan útiles:

```text
gpupdate
gpresult
auditpol
Group Policy Management
Event Viewer
```

---

# 9. Windows Security Event ID 4688

Una vez habilitada la auditoría de creación de procesos, Windows puede generar:

```text
Event ID 4688
A new process has been created
```

Este evento permite observar ejecuciones de procesos.

Ejemplo:

```text
powershell.exe
      │
      ▼
   cmd.exe
```

También se habilitó:

```text
Include command line in process creation events
```

Esto permite obtener información adicional.

Sin command line:

```text
Process:
cmd.exe
```

Con command line:

```text
Process:
cmd.exe

CommandLine:
cmd.exe /c "whoami"
```

Los argumentos son especialmente útiles para comprender qué estaba haciendo realmente un proceso.

---

# 10. PowerShell Logging

Se habilitaron políticas adicionales para mejorar la visibilidad sobre PowerShell.

Entre ellas:

```text
PowerShell Module Logging
PowerShell Script Block Logging
```

Uno de los eventos más interesantes es:

```text
Event ID 4104
PowerShell Script Block Logging
```

Permite registrar bloques de código procesados por PowerShell.

Por ejemplo:

```powershell
Get-Process
```

puede aparecer posteriormente en Wazuh dentro de:

```text
data.win.eventdata.scriptBlockText
```

PowerShell es utilizado tanto para administración legítima como para automatización y actividad ofensiva, por lo que disponer de esta telemetría resulta especialmente útil.

---

# 11. Sysmon

Se instaló Microsoft Sysmon en WS01.

Sysmon proporciona telemetría adicional sobre la actividad del sistema.

Algunos Event IDs relevantes:

| Event ID | Descripción |
|---:|---|
| 1 | Process Create |
| 3 | Network Connection |
| 10 | Process Access |
| 11 | File Create |
| 12/13/14 | Registry Events |
| 22 | DNS Query |

La cantidad de información generada depende de la configuración XML utilizada por Sysmon.

No todos los procesos o eventos tienen necesariamente que aparecer: pueden existir reglas de inclusión y exclusión destinadas a reducir ruido.

---

# 12. Sysmon Event ID 1

Uno de los eventos fundamentales es:

```text
Sysmon Event ID 1
Process Create
```

Puede proporcionar información como:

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

Esto permite reconstruir relaciones entre procesos.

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

En lugar de analizar únicamente qué ejecutable apareció, se puede estudiar:

```text
¿Qué usuario lo ejecutó?

¿Qué proceso lo inició?

¿Qué argumentos recibió?

¿Cuándo ocurrió?

¿Qué procesos aparecieron antes y después?
```

---

# 13. Security 4688 vs Sysmon 1

Ambos eventos pueden proporcionar información sobre creación de procesos, pero proceden de fuentes diferentes.

## Security 4688

Telemetría nativa de Windows:

```text
Process Creation
User
Process ID
Command Line
```

## Sysmon 1

Telemetría enriquecida de Sysmon:

```text
Process Creation
│
├── Image
├── CommandLine
├── User
├── ParentImage
├── ParentCommandLine
├── ProcessId
├── ProcessGuid
└── Hashes
```

No es necesario pensar en ellos como sustitutos.

Resulta más útil considerarlos **fuentes complementarias de información**.

---

# 14. SOC01 - Servidor de monitorización

Se desplegó:

```text
Ubuntu Server 24.04 LTS
Hostname: SOC01
IP: 192.168.50.50
```

Recursos aproximados:

```text
4 vCPU
8 GB RAM
80 GB almacenamiento
```

El almacenamiento utiliza LVM:

```text
/dev/sda
│
├── /boot      ~2 GB
│
└── LVM
      └── /    ~76 GB
```

También se instaló:

```text
OpenSSH Server
open-vm-tools
```

SOC01 puede administrarse desde el host mediante SSH:

```powershell
ssh socadmin@192.168.50.50
```

---

# 15. Wazuh

Wazuh se instaló en SOC01 utilizando una arquitectura all-in-one.

Conceptualmente:

```text
SOC01
│
├── Wazuh Manager
├── Wazuh Indexer
└── Wazuh Dashboard
```

Posteriormente se instaló Wazuh Agent en WS01.

La arquitectura resultante:

```text
WS01
│
├── Windows Event Logs
├── PowerShell Logs
├── Sysmon
│
└── Wazuh Agent
       │
       ▼
     SOC01
       │
       ├── Wazuh Manager
       ├── Wazuh Indexer
       └── Wazuh Dashboard
```

---

# 16. Configuración del Wazuh Agent

El fichero principal del agente Windows se encuentra en:

```text
C:\Program Files (x86)\ossec-agent\ossec.conf
```

Se configuró la recopilación de diferentes canales.

## Security

```xml
<localfile>
  <location>Security</location>
  <log_format>eventchannel</log_format>
</localfile>
```

## Sysmon

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

## PowerShell

```xml
<localfile>
  <location>Microsoft-Windows-PowerShell/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

El agente recopila actualmente información procedente de:

```text
Application
Security
System
Sysmon
PowerShell
active-response.log
```

---

# 17. Flujo de telemetría

Una vez configurado el agente, la información sigue aproximadamente este recorrido:

```text
                  WS01
                    │
        ┌───────────┼───────────┐
        │           │           │
        ▼           ▼           ▼
    Security      Sysmon    PowerShell
      Logs         Logs        Logs
        │           │           │
        └───────────┼───────────┘
                    │
                    ▼
               Wazuh Agent
                    │
                    │ VMnet2
                    ▼
                  SOC01
                    │
                    ▼
              Wazuh Manager
                    │
                    ▼
               Wazuh Indexer
                    │
                    ▼
               Wazuh Dashboard
```

---

# 18. Threat Hunting

Con WS01 registrado como agente activo se comenzaron a analizar eventos desde:

```text
Wazuh
→ Threat Hunting
→ Events
```

Un filtro básico:

```text
agent.name: WS01
```

permite limitar la búsqueda al endpoint.

Para buscar eventos Sysmon Process Create:

```text
data.win.system.eventID: 1
```

Se confirmó así el recorrido completo:

```text
Acción
  │
  ▼
Windows
  │
  ▼
Sysmon
  │
  ▼
Wazuh Agent
  │
  ▼
Wazuh Manager
  │
  ▼
Indexer
  │
  ▼
Threat Hunting
```

---

# 19. Análisis de PowerShell 4104

También se buscaron eventos:

```text
data.win.system.eventID: 4104
```

Wazuh comenzó a generar detecciones relacionadas con determinados comandos PowerShell.

Entre ellas aparecieron descripciones como:

```text
Powershell executing process discovery
```

y:

```text
Powershell script querying system environment
```

Para un evento 4104 uno de los campos más interesantes es:

```text
data.win.eventdata.scriptBlockText
```

Es importante tener en cuenta que campos utilizados por Sysmon como:

```text
image
commandLine
parentImage
```

pueden aparecer vacíos en un 4104.

Esto no implica necesariamente un problema.

Los diferentes proveedores de eventos generan estructuras de datos distintas.

---

# 20. Correlación de eventos

Una de las ideas principales del laboratorio es evitar depender de un único evento.

Una ejecución de PowerShell puede dejar evidencias en diferentes fuentes:

```text
                       ACTIVIDAD
                           │
          ┌────────────────┼────────────────┐
          │                │                │
          ▼                ▼                ▼
   Windows Security      Sysmon        PowerShell
        4688                1              4104
          │                │                │
          └────────────────┼────────────────┘
                           │
                           ▼
                      CORRELACIÓN
```

Cada fuente responde a preguntas diferentes.

## Security 4688

```text
¿Se creó un proceso?
¿Qué usuario estaba relacionado?
¿Cuál era su PID?
```

## Sysmon 1

```text
¿Qué ejecutable?
¿Qué command line?
¿Qué proceso padre?
¿Qué ProcessGuid?
¿Qué hashes?
```

## PowerShell 4104

```text
¿Qué código procesó PowerShell?
```

La combinación proporciona mucho más contexto que cualquiera de las fuentes individualmente.

---

# 21. Actividad de Discovery

Se generó actividad controlada mediante comandos como:

```powershell
Get-Process
Get-LocalUser
Get-LocalGroup
whoami /all
```

Estas acciones permiten observar detecciones relacionadas con **Discovery**.

Un concepto importante es que la presencia de una técnica asociada a MITRE ATT&CK no implica automáticamente actividad maliciosa.

Por ejemplo:

```powershell
Get-Process
```

puede ser utilizado por:

```text
Administradores
Scripts corporativos
Herramientas de monitorización
Pentesters
Atacantes
```

Por ello, una detección necesita contexto.

---

# 22. Evento, detección, alerta e incidente

Estos conceptos no son equivalentes.

```text
EVENTO
   │
   ▼
DETECCIÓN
   │
   ▼
ALERTA
   │
   ▼
ANÁLISIS
   │
   ├──► Actividad esperada
   │
   ├──► Falso positivo
   │
   ├──► Actividad sospechosa
   │
   └──► Incidente
```

Una alerta es un punto de partida para una investigación, no una confirmación automática de compromiso.

---

# 23. Metodología básica de análisis

Ante una detección se puede seguir una serie de preguntas.

## ¿Qué ocurrió?

Identificar el comportamiento que provocó la alerta.

## ¿Dónde ocurrió?

```text
Hostname
IP
Sistema operativo
```

## ¿Quién realizó la actividad?

```text
Usuario
Cuenta de servicio
SYSTEM
Administrador
```

## ¿Cuándo ocurrió?

Analizar:

```text
Timestamp
Eventos anteriores
Eventos posteriores
```

## ¿Qué proceso intervino?

```text
Image
CommandLine
ProcessId
ProcessGuid
```

## ¿Cuál era el proceso padre?

```text
ParentImage
ParentCommandLine
```

## ¿Qué comportamiento realizó?

Por ejemplo:

```text
Process Discovery
Account Discovery
Network Discovery
DNS Query
File Creation
Registry Modification
Authentication
```

## ¿Es una actividad esperada?

Finalmente se necesita contexto para determinar si el comportamiento es:

```text
Normal
Inusual
Sospechoso
Malicioso
```

---

# 24. Modelo mental de investigación

Una investigación puede visualizarse de esta forma:

```text
                    ALERTA
                       │
                       ▼
                 ¿QUÉ OCURRIÓ?
                       │
           ┌───────────┼───────────┐
           ▼           ▼           ▼
         HOST       USUARIO      TIEMPO
           │           │           │
           └───────────┼───────────┘
                       ▼
                    PROCESO
                       │
                ┌──────┴──────┐
                ▼             ▼
             PARENT       COMMANDLINE
                │             │
                └──────┬──────┘
                       ▼
                   ACTIVIDAD
                       │
                       ▼
              EVENTOS RELACIONADOS
                       │
                       ▼
                    CONTEXTO
                       │
            ┌──────────┼──────────┐
            ▼          ▼          ▼
         NORMAL     SOSPECHOSO   MALICIOSO
```

---

# 25. Event IDs utilizados

## Windows Security

| Event ID | Descripción |
|---:|---|
| 4688 | Process Creation |

## PowerShell

| Event ID | Descripción |
|---:|---|
| 4104 | Script Block Logging |

## Sysmon

| Event ID | Descripción |
|---:|---|
| 1 | Process Create |
| 3 | Network Connection |
| 10 | Process Access |
| 11 | File Create |
| 12 | Registry Object Create/Delete |
| 13 | Registry Value Set |
| 14 | Registry Object Rename |
| 22 | DNS Query |

A medida que se incorpore DC01 al sistema de monitorización serán especialmente interesantes eventos como:

| Event ID | Descripción |
|---:|---|
| 4624 | Successful Logon |
| 4625 | Failed Logon |
| 4672 | Special privileges assigned |
| 4720 | User account created |
| 4728 | Member added to global security group |
| 4732 | Member added to local security group |
| 4768 | Kerberos TGT requested |
| 4769 | Kerberos service ticket requested |

---

# 26. Estado actual

```text
HOME SOC
│
├── DC01
│   ├── Windows Server 2022
│   ├── Active Directory
│   ├── corp.test
│   ├── DNS
│   ├── Kerberos
│   └── Group Policy
│
├── WS01
│   ├── Windows 11 Pro
│   ├── Domain Joined
│   ├── Advanced Audit Policy
│   ├── PowerShell Logging
│   ├── Sysmon
│   └── Wazuh Agent
│
├── SOC01
│   ├── Ubuntu Server
│   ├── Wazuh Manager
│   ├── Wazuh Indexer
│   ├── Wazuh Dashboard
│   └── OpenSSH
│
├── SRV01
│   └── Pendiente
│
└── KALI01
    └── Pendiente
```

Actualmente está funcionando:

```text
WS01
 │
 ├── Security
 ├── Sysmon
 └── PowerShell
        │
        ▼
   Wazuh Agent
        │
        ▼
      SOC01
        │
        ▼
      Wazuh
        │
        ▼
 Threat Hunting
```

---

# 27. Próximos pasos

La siguiente fase del laboratorio estará centrada en utilizar la infraestructura existente para realizar investigaciones y ampliar progresivamente las fuentes de telemetría.

Próximos objetivos:

1. Realizar ejercicios de triage sobre WS01.
2. Correlacionar Sysmon 1, Security 4688 y PowerShell 4104.
3. Analizar relaciones parent-child.
4. Construir timelines.
5. Relacionar detecciones con MITRE ATT&CK.
6. Crear reglas personalizadas en Wazuh.
7. Ajustar reglas y estudiar falsos positivos.
8. Instalar Wazuh Agent en DC01.
9. Monitorizar autenticaciones y Kerberos.
10. Desplegar SRV01.
11. Centralizar logs Linux.
12. Desplegar KALI01.
13. Generar actividad controlada desde una máquina externa.
14. Analizar eventos de red, autenticación y procesos de forma correlacionada.

La evolución prevista es:

```text
FASE 1
Infraestructura
     ↓
FASE 2
Telemetría
     ↓
FASE 3
Centralización
     ↓
FASE 4
Detección
     ↓
FASE 5
Threat Hunting
     ↓
FASE 6
Correlación
     ↓
FASE 7
Simulación controlada
     ↓
FASE 8
Investigaciones completas
```

---

# 28. Conclusión

En esta primera fase se ha construido la base de un pequeño entorno de monitorización.

El laboratorio ya permite observar el recorrido completo de un evento:

```text
Usuario
   │
   ▼
Actividad en WS01
   │
   ├── Windows Security
   ├── Sysmon
   └── PowerShell
          │
          ▼
     Wazuh Agent
          │
          ▼
        SOC01
          │
          ▼
        Wazuh
          │
          ▼
       Detección
          │
          ▼
      Investigación
```

La siguiente fase utilizará esta infraestructura para estudiar cómo se investigan actividades reales, cómo se correlacionan distintas fuentes de telemetría y cómo se distingue entre comportamiento legítimo y actividad potencialmente maliciosa.
