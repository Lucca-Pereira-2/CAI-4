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

### 6.1 Procesos
- `windows.pslist`, `windows.pstree`, `windows.psscan`, `windows.cmdline` — capturas + interpretación, identificación del proceso sospechoso.

### 6.2 Código en memoria
- `windows.malfind` — hallazgos, `windows.memmap --pid X --dump` del proceso sospechoso.

### 6.3 Red
- `windows.netscan` — IP, puerto y proceso de la conexión sospechosa.

## 7. Credenciales (Persona C)

- `windows.hashdump`, `windows.lsadump`, `windows.cachedump` — capturas + interpretación.
- Intento de crackeo del hash de la cuenta de prueba; límites (NTLM vs contraseña en claro).

## 8. Conclusiones y limitaciones (Persona C)

- Resumen de hallazgos frente a la hipótesis, limitaciones del laboratorio/metodología.

## 9. Bibliografía (Persona C)

---

## Anexos (no cuentan para el límite de páginas)

- Salidas completas de comandos
- Capturas adicionales
- `cadena_custodia.md`
