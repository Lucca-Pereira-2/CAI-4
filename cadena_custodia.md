# Cadena de custodia — volcado de memoria

Rellenar en el momento de cada acción (no después).

| Campo | Valor |
|---|---|
| Caso | CAI-4 — Equipo Windows 10 comprometido (laboratorio) |
| Fecha/hora de captura | 25/11/2026, 16:40:55 (hora del sistema de la VM) |
| Operador | Persona A |
| Herramienta y versión | WinPmem (winpmem_mini_x64_rc2.exe, rc2) |
| VM origen | Win10-Victima — snapshot "comprometido" |
| Nombre de archivo | memoria.raw |
| Tamaño (bytes) | 4.831.838.208 |
| SHA-256 | 7EDCDB4CBB91F5B5AD470119EEB788D6994951C9476911F523A84410A1BECCDE |
| Ubicación original | C:\Users\Test\Desktop\memoria.raw (dentro de Win10-Victima) |
| Ubicaciones de copias | Transferida por red host-only (192.168.56.0/24): Win10-Victima → Kali-Atacante (192.168.56.102) → host de análisis (carpeta `analisis/`). Hash SHA-256 verificado idéntico en cada salto. |

## Verificación por receptor

| Receptor | Fecha recibido | SHA-256 recalculado | ¿Coincide? |
|---|---|---|---|
| Persona B | | | |
| Persona C | | | |

## Registro de acciones sobre el volcado

| Fecha/hora | Quién | Acción | Nota |
|---|---|---|---|
| | A | Captura con WinPmem | |
| | A | Cálculo SHA-256 | |
| | A | Entrega a B/C | |
| | B | Copia verificada, inicio de análisis | |
| | C | Copia verificada, inicio de análisis | |

## Contexto del ataque simulado (para la hipótesis del informe)

| Campo | Valor |
|---|---|
| Hora de inicio del ataque | 25/11/2026, antes de 16:40:55 (ver hora exacta en consola de Kali/Metasploit al abrirse la sesión meterpreter) |
| IP:puerto del atacante | 192.168.56.102:4444 (Kali-Atacante) |
| Herramienta usada | Metasploit (msfvenom + exploit/multi/handler), payload windows/x64/meterpreter/reverse_tcp |
| Usuario de prueba afectado | victima (Win10-Victima, 192.168.56.101) |
| PID/nombre del proceso del payload | update.exe |
| Hora de la captura de RAM (sesión activa) | 25/11/2026, 16:40:55 (hora de sistema de la VM) |
