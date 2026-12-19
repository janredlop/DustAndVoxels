# Dust & Voxels

**Videojuego 3D micro-voxel con física estructural real, destrucción, construcción, vehículos, editor de mapas y multijugador en LAN e Internet (Windows x64 y Android ARM64).**

Desarrollado con **Godot Engine 4.7.1 (.NET 10 / C#)** a escala micro-voxel **1:16** (cada vóxel mide `6,25 cm`).

![Sala multijugador de Dust & Voxels en Distrito Akari](screenshots/lan-lobby-akari.png)

---

## Descargas oficiales (Build `v78`)

Descarga la última versión desde **[Releases → v78](https://github.com/janredlop/DustAndVoxels/releases/tag/v78)**:

| Plataforma | Archivo | Tamaño | SHA-256 |
|---|---|---:|---|
| **Windows (64 bits)** | `DustAndVoxels-Windows-x64.zip` | 205,14 MB | `87746ac9ab24de17c8cbd268e01208693da32dd3e4f001a3ba92be7e8d20d258` |
| **Android (ARM64)** | `DustAndVoxels-Android-arm64.apk` | 178,53 MB | `98cf10ff9ddb76ecb2c55e7c51e04f92d1fcc31cc24c43e13d598b5782c48a9f` |
| **Sumas de verificación** | `SHA256SUMS.txt` | — | Verificación de integridad oficial |

### Cómo instalar y jugar
- **Windows:** descomprime **todo** el contenido de `DustAndVoxels-Windows-x64.zip` en una carpeta (manteniendo `DustAndVoxels.exe` junto a `data_DustAndVoxels_windows_x86_64`) y ejecuta `DustAndVoxels.exe`.
- **Android:** copia `DustAndVoxels-Android-arm64.apk` a tu dispositivo ARM64 e instálalo (acepta la instalación desde el navegador o gestor de archivos).
- **Verificar integridad en Windows (PowerShell):**
  ```powershell
  Get-FileHash .\DustAndVoxels-Windows-x64.zip -Algorithm SHA256
  Get-FileHash .\DustAndVoxels-Android-arm64.apk -Algorithm SHA256
  ```
  Compara los valores con los publicados en `SHA256SUMS.txt`.

> **Importante:** Todos los jugadores de una sala multijugador (LAN o Internet) deben usar la misma versión del juego.

---

## Qué incluye Dust & Voxels

- **Destrucción y física estructural en tiempo real:** escala micro-voxel de `6,25 cm` (`4.096` vóxeles por m³), colapsos estructurales por pérdida de apoyo, cuerpos rígidos compuestos, cuerdas físicas y propagación/extinción de fuego.
- **Multijugador en LAN e Internet (hasta 12 jugadores):**
  - **Paintball por equipos** (`3v3` a `6v6` con bots adaptativos o configurables, rachas de bajas, botín y arenas dedicadas).
  - **Todos contra todos** y **Cooperativo**.
  - **Conexión por Internet (`DV2-`) sin abrir puertos en el router**, con enrutamiento autenticado y tráfico de partida **cifrado extremo a extremo (`AES-256-GCM`)**.
- **Herramientas y armamento:** pico de precisión, maza de demolición, ametralladora pesada, cargas de nitroglicerina con detonador remoto, pincel de construcción (`1³`, `2³`, `4³`, `6³`), cuerda de tensión, soplete, extintor, revólver .38 Magnum, escopeta, lanzagranadas (explosivo/humo) y vendas.
- **Editor de mapas integrado:** esculpe terreno, pinta materiales, añade carreteras, tráfico, trenes, peatones, animales, edificios con interiores interactivos y comparte mapas personalizados por red.
- **8 escenarios integrados:** *El Gran Puerto Marítimo*, *Museo de Bellas Artes*, *La Gran Mansión Monumental*, *Central térmica de Valdebruma*, *Distrito Akari*, *Apolo 15 · Hadley*, *Galería voxel de pruebas* y *Villa del Ocho*, además de mapas geográficos como *La Pola Siero*.

---

## Capturas de pantalla

| Villa del Ocho (Arena nocturna) | Distrito Akari |
|---|---|
| ![Villa del Ocho](screenshots/villa-del-ocho-paintball.png) | ![Distrito Akari](screenshots/neon-city.png) |

| La Gran Mansión Monumental | El Gran Puerto Marítimo |
|---|---|
| ![La Gran Mansión Monumental](screenshots/mansion.png) | ![El Gran Puerto Marítimo](screenshots/harbor.png) |

| Apolo 15 · Hadley (Base lunar y rover) | Multijugador · Sala de Paintball |
|---|---|
| ![Apolo 15 · Hadley](screenshots/lunar-apollo15.png) | ![Sala de Paintball](screenshots/lan-lobby-akari.png) |

---

## Controles rápidos (PC)

| Acción | Tecla |
|---|---|
| Moverse / Saltar / Correr / Agacharse | `WASD` / `Espacio` / `Shift` / `C` |
| Usar herramienta / Acción secundaria o apuntar | Clic izquierdo / Clic derecho |
| Herramientas y armas | `1`–`9`, `0`, `-` o rueda del ratón |
| Recargar / Venda / Interactuar o subir a vehículo | `R` / `V` / `E` |
| Materiales / Tamaño pincel / Cámara / Consola | `B` / `Q` / `F5` / `T` o `Enter` |
| Clasificación Paintball / Menú de pausa | `Tab` / `Escape` |

*(En Android y con mando USB/Bluetooth, los controles se muestran automáticamente en pantalla.)*

---

## Página oficial de descargas y estado

- **Repositorio oficial de descargas:** https://github.com/janredlop/DustAndVoxels
- **Directorio público DV2:** https://dustvoxels-rooms2.amplify.app
- Esta página aloja únicamente los paquetes compilados oficiales, sus sumas SHA-256 e información pública del juego.
