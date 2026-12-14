# NEXUS · versiones para el equipo

Aquí se publican los instaladores de NEXUS. Solo se descargan: nadie puede modificar este repositorio desde aquí.

## Instalar

1. Entra a **[la última versión](https://github.com/Nexus-Equipo/nexus-versiones/releases/latest)** y descarga `NEXUS-Setup-<versión>.exe`.
2. Ábrelo. Windows puede mostrar «Windows protegió su PC», porque el instalador no tiene firma digital: pulsa **Más información** y luego **Ejecutar de todas formas**.
3. Sigue los pasos del instalador. Al abrir NEXUS, conecta **tus propias** cuentas de IA (Claude, Codex, etc.). Cada persona usa las suyas, y sus claves nunca salen de su PC.

## Actualizaciones

NEXUS revisa este repositorio cada pocas horas. Cuando hay una versión nueva, la descarga, comprueba su huella SHA-256 y te avisa para instalarla sin cortar lo que estés haciendo. No necesitas cuenta de GitHub.

## Comprobar un instalador a mano (opcional)

Cada versión trae `SHA256SUMS.txt`. En PowerShell:

```powershell
Get-FileHash .\NEXUS-Setup-<versión>.exe -Algorithm SHA256
```

El resultado debe coincidir con la línea del archivo.
