# CAI-4 — Análisis forense de memoria con Volatility 3

**Equipo:** Persona A / Persona B / Persona C
**Fecha de entrega:** 25/11/2026, 23:59
**Límite:** 15 páginas (anexos no incluidos en el límite, solo como referencia)

---

## 1. Introducción (Persona A)

El análisis forense de memoria RAM permite reconstruir el estado de un sistema en el instante exacto de la captura: procesos en ejecución, conexiones de red abiertas, código inyectado y credenciales cargadas, información que normalmente desaparece al apagar el equipo o que no deja rastro en el disco. En este trabajo se simula el compromiso de un equipo Windows 10 mediante una sesión remota (reverse shell) y se analiza un volcado de su memoria con **Volatility 3**, con el objetivo de identificar el proceso malicioso, su comunicación con el atacante, el código inyectado en memoria y las credenciales expuestas.

El laboratorio se ha montado en un entorno completamente aislado (red *host-only*, sin acceso a Internet desde las máquinas virtuales) para poder simular el ataque de forma controlada y segura.

## 2. Hipótesis (Persona A)

> Un equipo Windows ha sido comprometido y un atacante mantiene una sesión remota. Con la RAM podemos identificar el proceso malicioso, su conexión de salida, el código inyectado y las credenciales expuestas.

## 3. Entorno (Persona A)

| Componente | Detalle |
|---|---|
| Hipervisor | Oracle VM VirtualBox 7.0.6 |
| Red | Host-only aislada, `192.168.56.0/24`, sin adaptador NAT/bridged (sin salida a Internet) |
| VM víctima | `Win10-Victima` — Windows 10 (64 bits, build 19041), 4 GB RAM, 2 vCPU, 80 GB disco. IP: `192.168.56.101` |
| VM atacante | `Kali-Atacante` — Kali Linux 2026.3 (imagen oficial preconfigurada, con Metasploit Framework). IP: `192.168.56.102` |
| Usuario de prueba | `victima`, contraseña débil (`Password1`), con al menos un inicio de sesión interactivo antes del ataque |
| Instantáneas | `comprometido` — tomada inmediatamente tras la captura de RAM, con la sesión del atacante todavía activa |

El aislamiento de red garantiza que la simulación del ataque no afecta a ningún sistema externo y que el tráfico observado en el análisis (sección de Persona B) corresponde exclusivamente al laboratorio.

## 4. Adquisición y cadena de custodia (Persona A)

**Simulación del ataque:** desde `Kali-Atacante` se generó un payload con `msfvenom` (`windows/x64/meterpreter/reverse_tcp`, LHOST `192.168.56.102`, LPORT `4444`), guardado como `update.exe`. Se transfirió a la VM víctima y se ejecutó como el usuario `victima`, abriendo una sesión Meterpreter contra un listener (`exploit/multi/handler`) en Kali.

**Captura de memoria:** con la sesión del atacante activa, se ejecutó dentro de la VM víctima, como administrador:
```
winpmem_mini_x64_rc2.exe memoria.raw
```
WinPmem vuelca la memoria física completa a un archivo `.raw`, sin depender del sistema de archivos ni de estructuras del sistema operativo (acceso a bajo nivel vía driver).

**Hash y verificación:** inmediatamente tras la captura se calculó el hash SHA-256 del archivo, y se volvió a verificar en cada transferencia posterior (de la VM víctima a la VM atacante, y de ahí a la estación de análisis), confirmando en todos los casos un hash idéntico:

| Campo | Valor |
|---|---|
| Archivo | `memoria.raw` |
| Tamaño | 4.831.838.208 bytes (~4,5 GB) |
| SHA-256 | `7EDCDB4CBB91F5B5AD470119EEB788D6994951C9476911F523A84410A1BECCDE` |
| Herramienta | WinPmem (winpmem_mini_x64_rc2.exe) |

Tabla de custodia completa, con horas y registro de cada transferencia, en `cadena_custodia.md` (anexo).

## 5. Cómo interpretar un volcado en crudo (Persona A)

Un volcado `.raw` es una copia binaria de la memoria física del equipo en el instante de la captura: no tiene formato de archivo ni sistema de ficheros propio, es simplemente la secuencia de bytes tal como estaban en la RAM. Para extraer información útil de ahí, Volatility 3 necesita reconstruir las estructuras internas del kernel de Windows (procesos, hilos, conexiones, etc.), para lo cual usa **símbolos de depuración** del sistema operativo correspondiente (descargados automáticamente la primera vez que se analiza una imagen de un build concreto).

El primer paso de cualquier análisis es `windows.info`, que recorre la imagen, localiza las estructuras base del kernel y confirma que Volatility puede interpretarla correctamente. Resultado obtenido sobre `memoria.raw`:

| Campo | Valor |
|---|---|
| Kernel Base | `0xf8005c800000` |
| Is64Bit | True |
| Major/Minor (build) | 15.19041 |
| NtMajorVersion / NtMinorVersion | 10 / 0 |
| SystemTime | 2026-11-25 16:40:33 UTC |

Esto confirma que la imagen corresponde a un **Windows 10 de 64 bits (build 19041)**, válida y analizable, y que la hora del sistema en el momento de la captura es coherente con el registro de la cadena de custodia — validación necesaria antes de pasar a los análisis de procesos, red y credenciales de las siguientes secciones.

## 6. Caso práctico: procesos, código en memoria y red (Persona B)

Metodología: análisis reproducible con **Volatility 3 (v2.28.2) + Capstone**, mediante un script (`analizar_parte_b.sh`) que ejecuta cada plugin sobre `memoria.raw` y guarda todas las salidas como evidencia.

### 6.1 Procesos (`pslist`, `psscan`, `pstree`, `cmdline`)

- **Proceso sospechoso:** entre 116 procesos activos, `update.exe` (**PID 3260**), creado a las **16:39:49 UTC** — apenas 44 segundos antes de la captura de RAM (`winpmem_mini_x64_rc2.exe`, PID 4796, 16:40:33 UTC). Binario nativo de 64 bits (`Wow64 = False`).
- **Sin ocultación a nivel de kernel:** `psscan` localiza los mismos 116 PIDs únicos que `pslist` (0 procesos ocultos, sin indicios de rootkit/DKOM).
- **Ejecución manual:** la cadena `winlogon.exe (544) -> userinit.exe (4376) -> explorer.exe (4428) -> update.exe (3260)` confirma lanzamiento interactivo desde el escritorio gráfico.
- **Masquerading:** `cmdline` revela la ruta `C:\Users\Test\Desktop\update.exe` — un "actualizador" ejecutándose desde el Escritorio de un usuario en vez de `C:\Windows\` o `C:\Program Files\`, patrón típico de malware disfrazado.

![Figura 1. Salida de windows.pslist y windows.psscan: detección de update.exe (PID 3260) y verificación de ausencia de procesos ocultos.](evidencia/img/B_p2_1_X21.png)

![Figura 2. Salida de windows.pstree y windows.cmdline: ejecución interactiva de update.exe desde explorer.exe (PID 4428), con ruta anómala en el Escritorio.](evidencia/img/B_p2_2_X27.png)

### 6.2 Código inyectado en memoria (`malfind`)

`windows.malfind` localiza regiones de memoria privada (sin archivo respaldado en disco) con permisos `PAGE_EXECUTE_READWRITE` (RWX), rasgo clásico de shellcode. El escaneo global detectó 17 regiones RWX en 5 procesos; tras descartar falsos positivos legítimos (Defender, SmartScreen, JIT de PowerShell/.NET), **solo `update.exe` (PID 3260)** presenta una región RWX con **cabecera MZ** (`0x170000–0x1aefff`, 252 KB) — un ejecutable completo cargado en memoria privada, no en disco.

El desensamblado (Capstone) muestra el patrón clásico de *Reflective DLL Injection*: los propios bytes `MZ` se ejecutan como código x64 válido, seguido de un `call/pop/add/call` que calcula en tiempo de ejecución la dirección del cargador reflexivo de **Meterpreter x64** y lo despliega sin tocar el disco. Dentro del bloque inyectado se encontraron además cadenas de APIs ofensivas (`ImpersonateLoggedOnUser`, `OpenProcessToken`, `CreateNamedPipeW`, `WinHttpOpen`, `WS2_32.dll`), típicas de un agente de post-explotación.

![Figura 3. Salida de windows.malfind --pid 3260 --dump: región privada RWX con cabecera MZ y desensamblado Capstone mostrando el cargador reflexivo de Meterpreter.](evidencia/img/B_p3_1_X36.png)

**Extracción de artefactos:** `windows.memmap --pid 3260 --dump` y `windows.malfind --pid 3260 --dump` volcaron el proceso completo (`pid.3260.dmp`, ~472,7 MB) y la región inyectada (`pid.3260.vad.0x170000-0x1aefff.dmp`, 252 KB), cada uno con su SHA-256 registrado. Un `strings` sobre el volcado reveló en texto claro la configuración del C2: `tcp://192.168.56.102:4444`. `dlllist` confirma la carga de módulos de red y criptografía (`ws2_32.dll`, `WININET.dll`, `WINHTTP.dll`, `CRYPT32.dll`, `bcrypt.dll`) y `handles` confirma un socket TCP activo (`\Device\Afd\Endpoint`).

![Figura 4. Extracción con windows.memmap, verificación SHA-256 y recuperación en texto claro de tcp://192.168.56.102:4444 mediante strings.](evidencia/img/B_p4_1_X42.png)

![Figura 5. Librerías de red y criptografía cargadas (dlllist) y handles de socket/criptografía abiertos en el kernel (handles) por update.exe.](evidencia/img/B_p4_2_X46.png)

### 6.3 Red (`netscan`)

De 46 entradas de red, 45 corresponden a servicios locales legítimos de Windows. **Existe una única conexión TCP saliente `ESTABLISHED`**: desde la víctima `192.168.56.101:49673` hacia el atacante `192.168.56.102:4444`, propiedad de `update.exe` (PID 3260), establecida a las **16:39:50 UTC** — 1 segundo después del lanzamiento del proceso.

![Figura 6. Salida de windows.netscan: única conexión saliente ESTABLISHED del sistema, perteneciente a update.exe (PID 3260).](evidencia/img/B_p5_1_X52.png)

### 6.4 Cronología reconstruida

| Hora (UTC) | Evento | Evidencia |
|---|---|---|
| 16:25:34 | Arranque de Windows, escritorio del usuario | `pstree` |
| 16:39:49 | Ejecución de `update.exe` (PID 3260) desde el Escritorio | `pslist`, `psscan`, `cmdline` |
| 16:39:50 | Apertura de la conexión saliente hacia el atacante e inyección de Meterpreter en RAM | `netscan`, `malfind`, `dlllist` |
| 16:40:33 | Captura completa de la RAM con el ataque activo | `windows.info` |

![Figura 7. Cronograma completo del compromiso reconstruido a partir de las evidencias de la Parte B.](evidencia/img/B_p6_1_X58.png)

**Conclusión de la Parte B:** las cuatro fuentes de evidencia (procesos, código inyectado, artefactos extraídos y conexión de red) son consistentes entre sí y apuntan al mismo proceso, mismo PID y mismo intervalo de tiempo, confirmando la hipótesis: `update.exe` es el proceso malicioso, con Meterpreter inyectado en memoria sin tocar disco, y una conexión activa hacia `192.168.56.102:4444`.

## 7. Credenciales (Persona C)

### 7.1 Hashes locales (`hashdump`)

```
python -m volatility3 -f memoria.raw windows.hashdump
```

| Usuario | RID | NT Hash |
|---|---|---|
| Administrador | 500 | `31d6cfe0d16ae931b73c59d7e0c089c0` |
| Invitado | 501 | `31d6cfe0d16ae931b73c59d7e0c089c0` |
| DefaultAccount | 503 | `31d6cfe0d16ae931b73c59d7e0c089c0` |
| WDAGUtilityAccount | 504 | `f0a2a01fba82c6f884d1ecc9806bb15d` |
| Test | 1001 | `7ce21f17c0aee7fb9ceba532d0546ad6` |
| **victima** | **1002** | **`7ce21f17c0aee7fb9ceba532d0546ad6`** |

El `lmhash` es idéntico en todas las cuentas (valor constante de "sin hash LM", deshabilitado por defecto en Windows 10). Las cuentas de sistema (Administrador, Invitado, DefaultAccount) comparten NT hash de contraseña vacía, comportamiento habitual al estar deshabilitadas. El hallazgo relevante: **`Test` y `victima` comparten el mismo NT hash**, es decir, la misma contraseña.

### 7.2 Secretos LSA y credenciales cacheadas

`windows.lsadump` extrajo dos secretos: `DefaultPassword` (a cero, sin autologon configurado) y `DPAPI_SYSTEM` (clave maestra interna de Windows para cifrado DPAPI, no es una credencial de usuario directa).

`windows.cachedump` devolvió un resultado vacío — coherente con que el equipo no está integrado en un dominio Windows (Active Directory), ya que este plugin solo almacena credenciales cuando hay autenticación previa contra un controlador de dominio.

### 7.3 Crackeo de la contraseña y límites (NTLM vs. contraseña en claro)

Volatility **nunca recupera la contraseña en texto claro** a partir de un hash NTLM — el hash no es reversible matemáticamente. Para obtenerla hace falta un ataque de diccionario/fuerza bruta externo. Se usó **hashcat** (modo `-m 1000`, NTLM) con la wordlist pública `rockyou.txt` (14.344.391 contraseñas), acelerado por GPU (NVIDIA GeForce RTX 2060):

```
hashcat.exe -m 1000 hash_victima.txt rockyou.txt
```

![Figura 8. Inicialización de hashcat: detección de la GPU NVIDIA RTX 2060 y construcción de la caché del diccionario rockyou.txt (14.344.391 contraseñas).](evidencia/img/C_p3_1_X14.png)

Resultado: `7ce21f17c0aee7fb9ceba532d0546ad6:1234` — recuperada en 0 segundos a ~74.745 kH/s. La cuenta `victima` usaba la contraseña **`1234`**, una de las más comunes, de ahí la velocidad casi instantánea del crackeo.

![Figura 9. Resultado del ataque de diccionario: hash de victima crackeado a la contraseña 1234 en 0 segundos.](evidencia/img/C_p3_2_X17.png)

**Límite clave:** el éxito depende por completo de que la contraseña esté en el diccionario usado; una contraseña robusta (larga, aleatoria) no se habría recuperado en un tiempo razonable con este método. El hash NTLM en sí mismo no revela la contraseña — solo permite *verificar* candidatas, no derivarla directamente.

## 8. Conclusiones y limitaciones (Persona C)

### Conclusiones

El análisis conjunto de la RAM capturada confirma íntegramente la hipótesis de partida:

1. **Proceso malicioso:** `update.exe` (PID 3260), ejecutado manualmente desde el Escritorio, sin ocultación a nivel de kernel.
2. **Código inyectado en memoria:** región RWX con cabecera MZ y cargador reflexivo de Meterpreter x64, desplegado sin escribirse en disco.
3. **Conexión de salida:** única sesión TCP activa hacia `192.168.56.102:4444`, el equipo atacante.
4. **Credenciales expuestas:** el hash NTLM de la cuenta `victima` se extrajo directamente de la RAM y se crackeó en segundos por tratarse de una contraseña débil (`1234`).

Esto demuestra que un volcado de memoria RAM, sin necesidad de acceso al disco, contiene información suficiente para reconstruir el ataque completo y comprometer las credenciales del sistema cuando las contraseñas son débiles.

### Limitaciones

- El éxito del crackeo de contraseñas depende enteramente del diccionario empleado; una contraseña robusta no habría sido recuperada en un tiempo razonable.
- `cachedump`/`lsadump` no aportan información relevante en equipos fuera de dominio o sin autologon, como el analizado.
- Un volcado de RAM es una fotografía de un instante: credenciales o procesos ya finalizados antes de la captura no serían visibles.
- El laboratorio es una simulación controlada (red aislada, ataque propio); un incidente real añadiría ruido, anti-forense y mayor volumen de procesos legítimos que dificultarían el triage.

## 9. Bibliografía (Persona C)

- The Volatility Foundation — *Volatility 3 Documentation*. https://volatility3.readthedocs.io/
- The Volatility Foundation — *Volatility 3 GitHub Repository*. https://github.com/volatilityfoundation/volatility3
- Rapid7 — *Metasploit Framework Documentation*. https://docs.metasploit.com/
- Offensive Security — *Kali Linux Documentation*. https://www.kali.org/docs/
- Velocidex — *WinPmem*. https://github.com/Velocidex/WinPmem
- hashcat — *hashcat Wiki*. https://hashcat.net/wiki/
- MITRE ATT&CK — *T1055 Process Injection*, *T1003.002 OS Credential Dumping: Security Account Manager*. https://attack.mitre.org/
- MemLabs — *Public memory forensics challenges (práctica previa)*. https://github.com/stuxnet999/MemLabs

---

## Anexos (no cuentan para el límite de páginas)

- Salidas completas de comandos y capturas de terminal (ver `informeB.pdf`, `informeC.pdf` e `evidencia/windows_info.txt` para el detalle visual completo de cada plugin)
- `cadena_custodia.md`
