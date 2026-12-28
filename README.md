# Laboratorio de Active Directory

Un dominio Windows pequeño y propio, montado a mano para **atacarlo, detectar cada ataque y corregirlo**. Es un laboratorio de práctica para entender cómo se comprometen los entornos de Active Directory y, sobre todo, qué rastro deja cada técnica y cómo se mitiga. Sirve como preparación para la OSCP.

> ⚠️ **Entorno vulnerable a propósito.** Las máquinas de este laboratorio tienen contraseñas débiles y configuraciones inseguras *deliberadas*. Todo vive en una **red interna aislada, sin salida a Internet ni a la red doméstica**. No reutilices estas contraseñas, ni conectes estas máquinas a una red real. Las técnicas descritas aquí solo deben usarse contra sistemas propios o con autorización explícita por escrito.

---

## Resumen del proyecto

El objetivo no es solo "hackear" el dominio, sino cerrar el ciclo completo de cada técnica:

1. **Ataque** — reproducir la técnica desde Kali.
2. **Rastro / detección** — identificar el evento de Windows que delata el ataque.
3. **Corrección** — aplicar la mitigación y comprobar que el ataque ya falla.

Se cubren cinco escenarios clásicos de AD: *password spraying*, *AS-REP roasting*, *Kerberoasting*, *abuso de permisos (ACL)* y *DCSync*. Antes de todo se enumera el dominio con BloodHound.

El laboratorio se montó **a mano** (en lugar de usar un entorno prefabricado como GOAD) precisamente para entender cada pieza y poder explicarla, que es lo que importa de cara a una entrevista o un CV.

---

## Estado actual

El laboratorio está **en desarrollo**: la base (DC01 + Kali, dominio `lab.test`) funciona y los escenarios se van completando uno a uno. El diseño descrito más abajo —las tres máquinas, los cinco escenarios y la metodología— es el **plan completo** del laboratorio; esta tabla indica qué hay montado y probado hoy.

| Elemento | Estado |
|---|---|
| DC01 (dominio, usuarios, auditoría, Sysmon) | ✅ Montado |
| Kali (atacante en la red interna) | ✅ Montado |
| WS01 (cliente Windows 11 unido al dominio) | ⏳ Pendiente de crear |
| Enumeración con BloodHound | 🚧 Parcial (requiere acceso puntual a Internet para instalar la herramienta) |
| Escenario 1 · Password spraying | ✅ Completo (ataque + detección + corrección) |
| Escenario 2 · AS-REP roasting | 🚧 En curso |
| Escenario 3 · Kerberoasting | ⏳ Pendiente |
| Escenario 4 · Abuso de ACL | ⏳ Pendiente |
| Escenario 5 · DCSync | ⏳ Pendiente |

> Mientras WS01 no esté creada, el movimiento lateral del escenario 5 (reutilizar credenciales contra WS01) queda como parte del diseño, no como paso ya reproducido.

---

## La red

Red interna de VirtualBox llamada `labad`, en `10.10.10.0/24`, **sin salida al exterior**. Tres máquinas:

```
                 Red interna  labad  (10.10.10.0/24)  —  SIN salida a Internet
        ┌──────────────────────────────────────────────────────────────┐
        │                                                                │
   ┌────┴─────┐          ┌──────────────┐          ┌──────────────────┐ │
   │   Kali   │          │     DC01     │          │       WS01       │ │
   │ Atacante │◀────────▶│  AD + DNS    │◀────────▶│  Cliente unido   │ │
   │          │          │ Server 2022  │          │   Windows 11     │ │
   │10.10.10.30          │ 10.10.10.10  │          │   10.10.10.20    │ │
   └──────────┘          └──────────────┘          └──────────────────┘ │
        │                       ▲                           ▲           │
        └───────────────────────┴───────────────────────────┘           │
                      DNS de WS01 y Kali apunta a DC01 (10.10.10.10)      │
        └────────────────────────────────────────────────────────────────┘
```

Diagrama equivalente en Mermaid:

```mermaid
graph LR
    subgraph labad["Red interna labad · 10.10.10.0/24 · aislada"]
        Kali["Kali · Atacante<br/>10.10.10.30"]
        DC01["DC01 · AD + DNS<br/>Windows Server 2022<br/>10.10.10.10"]
        WS01["WS01 · Cliente<br/>Windows 11 Enterprise<br/>10.10.10.20"]
    end
    Kali <--> DC01
    WS01 <--> DC01
    Kali -. ataca .-> WS01
    WS01 -->|DNS| DC01
    Kali -->|DNS| DC01
```

### Máquinas

| Máquina | Rol | Sistema | IP | DNS | RAM |
|---------|-----|---------|-----|-----|-----|
| **DC01** | Controlador de dominio (AD DS + DNS) | Windows Server 2022 Standard (Desktop Experience) | `10.10.10.10` | — | 4 GB |
| **WS01** *(pendiente de crear)* | Cliente unido al dominio | Windows 11 Enterprise | `10.10.10.20` | `10.10.10.10` | 4 GB |
| **Kali** | Máquina atacante | Kali Linux | `10.10.10.30` | `10.10.10.10` | 4 GB |

- **Dominio:** `lab.test` (NetBIOS `LAB`)
- **Usuarios:** `ana`, `luis`, `marta`, `svc_sql`, `svc_backup`
- **Grupo objetivo:** `GG-ServerAdmins` (administradores locales de WS01)

> **Notas de montaje:** Server 2022 (no 2025) porque trae menos protecciones activadas por defecto y es más fácil empezar. Las ISO en inglés para que los nombres de cuentas y grupos coincidan con las guías. Las evaluaciones caducan: Windows 11 Enterprise a los **90 días** y Server 2022 a los **180 días** — anota la fecha de instalación. Se usan dos instantáneas: `limpio` (dominio sano) y `con-fallos` (dominio con las vulnerabilidades introducidas). Cada escenario de ataque empieza restaurando `con-fallos`.

---

## Auditoría previa

Antes de atacar, en DC01 se activa la auditoría avanzada para que cada técnica deje rastro, y se instala **Sysmon** (Sysinternals):

```powershell
"Kerberos Authentication Service","Kerberos Service Ticket Operations",
"Credential Validation","Logon","Security Group Management",
"Directory Service Access","Directory Service Changes" |
  ForEach-Object { auditpol /set /subcategory:"$_" /success:enable /failure:enable }

.\Sysmon64.exe -accepteula -i
```

> Antes de restaurar la instantánea tras cada escenario, exporta los eventos o se pierden:
> ```powershell
> wevtutil epl Security C:\evidencias\escenario.evtx
> ```

---

## Metodología de pentesting

Más allá de las técnicas sueltas, el laboratorio sigue las fases habituales de una prueba de intrusión. Cada fase se conecta abajo con los cinco escenarios del apartado siguiente.

### 1 · Alcance y reglas de enfrentamiento

Antes de tocar nada se define qué está permitido. En un encargo real es un documento firmado: sistemas en alcance, ventana horaria, técnicas prohibidas (p. ej. denegación de servicio) y contactos de emergencia. Aquí el "alcance" es la red aislada `labad` (`10.10.10.0/24`), sin salida al exterior, y la regla de oro: nada de lo generado (claves, hashes, volcados) se reutiliza ni se publica. Las dos instantáneas (`limpio` y `con-fallos`) permiten repetir sin consecuencias.

### 2 · Reconocimiento

Recoger información sin interactuar apenas con el objetivo. En un dominio interno (escenario de *brecha asumida*) significa identificar el controlador de dominio, el nombre del dominio (`lab.test`), rangos de red y, si se puede, una lista de usuarios. El objetivo es dibujar el terreno antes de atacar.

### 3 · Escaneo y enumeración

Interrogar activamente a los servicios para listar usuarios, grupos, SPN, cuentas sin preautenticación y permisos (ACL). **BloodHound** es la herramienta clave: convierte esa enumeración en un grafo que revela rutas de escalada que a simple vista no se ven. Esta fase es la que alimenta a casi todos los ataques:
- La **lista de usuarios** habilita el *password spraying*.
- Las cuentas **sin preautenticación** habilitan el *AS-REP roasting*.
- Las cuentas de servicio **con SPN** habilitan el *Kerberoasting*.
- Las **ACL mal puestas** que BloodHound marca habilitan el abuso de permisos.

### 4 · Explotación

Convertir la información en acceso. En este laboratorio son los ataques que obtienen credenciales sin un punto de apoyo previo: **password spraying** (una clave débil compartida), **AS-REP roasting** y **Kerberoasting** (pedir material cifrado y crackearlo offline). El resultado de esta fase es una o varias credenciales de dominio válidas.

### 5 · Post-explotación: escalada y movimiento lateral

Con credenciales en mano, subir privilegios y moverse por el dominio:
- **Escalada por abuso de ACL**: un usuario normal (`marta`) con un permiso sobrante se añade a un grupo privilegiado.
- **Movimiento lateral**: esas credenciales se reutilizan para autenticarse en otras máquinas (p. ej. WS01), donde el grupo `GG-ServerAdmins` da administración local.
- **Compromiso del dominio con DCSync**: una cuenta con permisos de replicación (`svc_backup`) extrae los secretos del dominio, incluido el hash de `krbtgt`.

### 6 · Persistencia

Mantener el acceso aunque cambien las contraseñas. El hash de `krbtgt` obtenido por DCSync es la vía clásica: permite forjar un *golden ticket* válido durante mucho tiempo. En este laboratorio la persistencia se trata de forma **conceptual** —se entiende la amenaza y por qué rotar `krbtgt` dos veces es la mitigación—, sin dejar puertas traseras activas en las instantáneas.

### 7 · Limpieza y documentación

Deshacer los cambios y dejar constancia. Antes de restaurar la instantánea `limpio` se **exportan los eventos** de cada escenario (`wevtutil epl ...`), porque son la evidencia de detección y se perderían al restaurar. Después se documenta cada hallazgo con su ataque, su rastro y su corrección: eso es, precisamente, lo que recoge el apartado de escenarios de este README.

---

## Escenarios

> Estado de cada escenario: ✅ completo · 🚧 en curso · ⏳ pendiente. Los pendientes describen el procedimiento previsto.

### 1 · Password spraying ✅

Varios usuarios comparten la misma contraseña débil; el atacante prueba una sola contraseña contra muchas cuentas para no bloquearlas.

- **Ataque** — desde Kali, probar la contraseña común contra la lista de usuarios y recoger datos para BloodHound.
  ```bash
  nxc smb 10.10.10.10 -u users.txt -p '<CLAVE>' --continue-on-success
  bloodhound-ce-python -u ana -p '<CLAVE>' -d lab.test -ns 10.10.10.10 -c All
  ```
- **Rastro / detección** — una ráfaga de fallos de autenticación seguidos, todos desde `10.10.10.30`. Eventos **4625** (fallo de inicio de sesión), **4771** (fallo de preautenticación Kerberos) y **4776** (validación de credenciales) en serie.
  ```powershell
  Get-WinEvent -FilterHashtable @{LogName='Security';Id=4625,4771,4776} -MaxEvents 20 | Format-List
  ```
- **Corrección** — política de contraseñas robusta y bloqueo de cuenta; después se cambian las claves débiles y el ataque deja de servir.
  ```powershell
  Set-ADDefaultDomainPasswordPolicy lab.test -MinPasswordLength 14 `
    -LockoutThreshold 5 -LockoutDuration 00:15:00 -LockoutObservationWindow 00:15:00
  ```

### 2 · AS-REP roasting 🚧

Una cuenta tiene desactivada la preautenticación de Kerberos, lo que permite pedir un AS-REP cifrado con el hash de su contraseña y crackearlo offline.

- **Ataque** — solicitar los AS-REP de cuentas sin preautenticación y crackear offline.
  ```bash
  impacket-GetNPUsers lab.test/ -usersfile users.txt -no-pass -dc-ip 10.10.10.10 -outputfile <salida>
  hashcat -m 18200 <salida> <diccionario>
  ```
- **Rastro / detección** — evento **4768** (se solicitó un TGT) de la cuenta afectada con `Pre-Authentication Type: 0`.
- **Corrección** — exigir preautenticación Kerberos en la cuenta; el ataque ya no devuelve ningún hash.
  ```powershell
  Set-ADAccountControl luis -DoesNotRequirePreAuth $false
  ```

### 3 · Kerberoasting ⏳

Una cuenta de servicio con SPN y contraseña débil permite pedir su ticket de servicio (TGS), cifrado con la clave de la cuenta, y crackearlo offline.

- **Ataque** — pedir los TGS de las cuentas con SPN y crackear offline.
  ```bash
  impacket-GetUserSPNs lab.test/ana -dc-ip 10.10.10.10 -request -outputfile <salida>
  hashcat -m 13100 <salida> <diccionario>
  ```
- **Rastro / detección** — evento **4769** (se solicitó un ticket de servicio) de la cuenta de servicio con tipo de cifrado `0x17` (**RC4**), que es la señal clásica de kerberoasting.
- **Corrección** — sustituir la cuenta de servicio por una **gMSA** (contraseña gestionada y rotada) y forzar solo **AES**; al repetir el ataque ya no hay nada útil que crackear.
  ```powershell
  Add-KdsRootKey -EffectiveTime ((Get-Date).AddHours(-10))
  New-ADServiceAccount gmsa_sql -DNSHostName dc01.lab.test -KerberosEncryptionType AES256
  setspn -D MSSQLSvc/dc01.lab.test:1433 LAB\svc_sql
  setspn -S MSSQLSvc/dc01.lab.test:1433 LAB\gmsa_sql$
  Disable-ADAccount svc_sql
  ```

### 4 · Abuso de permisos (ACL) ⏳

Un usuario sin privilegios tiene, por un permiso mal puesto, la capacidad de modificar la pertenencia de un grupo privilegiado, y se añade a sí mismo.

- **Ataque** — el usuario con el permiso sobrante (`WriteProperty` sobre `member`) se añade al grupo privilegiado.
  ```bash
  net rpc group addmem "GG-ServerAdmins" marta -U LAB/marta -S 10.10.10.10
  ```
- **Rastro / detección** — evento **4728** (miembro añadido a un grupo global con seguridad), con el mismo usuario como autor y como miembro añadido. Para grupos universales, **4756**.
- **Corrección** — retirar el permiso sobrante de la ACL y quitar al usuario del grupo.
  ```powershell
  dsacls "CN=GG-ServerAdmins,CN=Users,DC=lab,DC=test" /R "LAB\marta"
  Remove-ADGroupMember GG-ServerAdmins marta -Confirm:$false
  ```

### 5 · DCSync ⏳

Una cuenta tiene concedidos los permisos de replicación del directorio (los que usan los propios DC entre sí). Con ellos, un atacante puede pedir al DC que le "replique" los secretos del dominio, incluido el hash de `krbtgt`.

- **Ataque** — replicar el secreto de una cuenta usando los permisos de replicación.
  ```bash
  impacket-secretsdump lab.test/svc_backup@10.10.10.10 -just-dc-user krbtgt
  ```
- **Rastro / detección** — evento **4662** (operación sobre un objeto de AD) de la cuenta, con los GUID de derechos extendidos de replicación:
  - `1131f6aa-9c07-11d1-f79f-00c04fc2dcd2` — *Replicating Directory Changes*
  - `1131f6ad-9c07-11d1-f79f-00c04fc2dcd2` — *Replicating Directory Changes All*

  Si el evento no aparece, hay que añadir auditoría de acceso a derechos extendidos sobre el objeto del dominio.
- **Corrección** — retirar los permisos de replicación de la cuenta.
  ```powershell
  dsacls "DC=lab,DC=test" /R "LAB\svc_backup"
  ```

---

## Resumen de detección

| Escenario | Técnica (MITRE ATT&CK) | Evento(s) clave de Windows |
|-----------|------------------------|-----------------------------|
| Password spraying | T1110.003 | 4625, 4771, 4776 en serie |
| AS-REP roasting | T1558.004 | 4768 con `Pre-Auth Type: 0` |
| Kerberoasting | T1558.003 | 4769 con cifrado `0x17` (RC4) |
| Abuso de permisos (ACL) | T1098 / T1484 | 4728 (o 4756) |
| DCSync | T1003.006 | 4662 con GUID de replicación |

---

## Qué aprendí

- **Kerberos deja huellas distintas según la fase.** El 4768 es la petición del TGT (AS-REP roasting), el 4769 es la del ticket de servicio (Kerberoasting). Distinguirlos cambia por completo la interpretación de una alerta.
- **El tipo de cifrado importa.** Ver RC4 (`0x17`) donde debería haber AES es una de las señales más baratas y fiables de kerberoasting; forzar AES y gMSA elimina el problema de raíz.
- **La preautenticación de Kerberos** no es un detalle: desactivarla en una sola cuenta abre la puerta al AS-REP roasting sin necesidad de credenciales válidas.
- **Las ACL son tan peligrosas como las contraseñas.** Un `WriteProperty` mal puesto sobre un grupo convierte a un usuario normal en administrador, y BloodHound hace visibles esas rutas de escalada que a simple vista no se ven.
- **DCSync no es malware, es una función legítima** de replicación mal delegada. La defensa es de permisos (quién tiene *Replicating Directory Changes*), no de antivirus.
- **Detectar es tan importante como atacar.** Montar la auditoría *antes* de atacar y exportar los eventos *antes* de restaurar la instantánea es lo que convierte el laboratorio en algo útil para el lado defensivo.
- **Montarlo a mano** obliga a entender DNS, promoción del dominio, unión de clientes y delegación de permisos, cosas que un entorno prefabricado esconde.

---

## Fuera de alcance (por ahora)

Vagrant/Ansible para automatizar el montaje, un SIEM para centralizar los eventos, varios dominios y bosques, y evasión de antivirus. Son las siguientes iteraciones del laboratorio.

---

## Qué NO hay en este repositorio

Por higiene y por tratarse de material sensible, **no** se publican: contraseñas usadas en el laboratorio, hashes, archivos de salida de los ataques (volcados de AS-REP, TGS, credenciales), ni las ISO de los sistemas operativos. Los comandos muestran rutas y claves como marcadores de posición (`<CLAVE>`, `<salida>`, `<diccionario>`).
