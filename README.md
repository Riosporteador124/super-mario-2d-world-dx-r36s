<h1 align="center">Super Mario 2D World DX</h1>
<p align="center"><strong>Port por Dani · R36S y R36 Max</strong><br>Fangame de Android · Hotfix 1.5 · Gama Baja-Media</p>
<p align="center">
  <a href="https://github.com/Riosporteador124/super-mario-2d-world-dx-r36s/releases/tag/super-mario-2d-world-dx-2026-12-28"><img src="portada.webp" width="320" alt="Portada de Super Mario 2D World Deluxe"></a>
</p>
<p align="center">
  <a href="https://github.com/Riosporteador124/super-mario-2d-world-dx-r36s/releases/download/super-mario-2d-world-dx-2026-12-28/super-mario-2d-world-dx.zip"><img src="https://img.shields.io/badge/Descargar_port-ZIP-c81f35?style=for-the-badge" alt="Descargar port en ZIP"></a>
  <a href="https://riosporteador124.github.io/ports-by-dani/#ports"><img src="https://img.shields.io/badge/Ports_by_Dani-Catálogo-24292f?style=for-the-badge" alt="Catálogo de Ports by Dani"></a>
</p>
<p align="center"><a href="#instalación">Instalación</a> · <a href="#controles">Controles</a> · <a href="#solución-de-problemas">Ayuda</a> · <a href="https://github.com/Riosporteador124/super-mario-2d-world-dx-r36s/releases/tag/super-mario-2d-world-dx-2026-12-28">Ver release</a></p>

Corre, salta y usa los objetos de reserva con los botones de la consola. El port centra la imagen 4:3 y sustituye los controles táctiles por el mando físico.

## Qué necesitas

| Componente | Edición compatible |
|---|---|
| Plataforma de origen | Android · Hotfix 1.5 · Gama Baja-Media |
| Archivo del juego | `Hotfix 1.5 SM2DW Deluxe Android.apk` |
| Arquitectura del juego | ARMv7 · GameMaker · v1.0.2.4 (2001026) |
| Consola | Linux ARM64 con ejecución y gráficos de 32 bits para gmloader |
| Sistemas indicados por Dani | dArkOSClone · ArkOSClone · dArkOSRE · dArkOSEN · DavOS |
| Rendimiento | ≈ 59,3 FPS estimados en el port base. Falta validar esta revisión en consola. |

Usa tu propia copia del fangame. El port se instala sin OBB. También puedes usar un XAPK que contenga exactamente ese APK y sus recursos intactos.

## Instalación

> [!IMPORTANT]
> Guarda el APK original fuera de la microSD. Tanto en consola como en Windows, el preparador elimina de `gamedata/` los archivos usados cuando termina la verificación. Para reinstalar necesitarás volver a copiarlos.

1. [Descarga super-mario-2d-world-dx.zip](https://github.com/Riosporteador124/super-mario-2d-world-dx-r36s/releases/download/super-mario-2d-world-dx-2026-12-28/super-mario-2d-world-dx.zip). Si entras por Releases, elige este archivo en **Assets**.
2. Extrae `Super Mario 2D World DX.sh` y la carpeta `sm2dw/` juntos dentro de `ports/`.
3. Copia tu APK en `ports/sm2dw/gamedata/`.
4. Abre **Super Mario 2D World DX** desde Ports. La primera preparación muestra el progreso y funciona sin PC ni internet.
5. Para interrumpirla pulsa **Select + Start**. Al volver a abrir el port, la preparación continúa desde el último punto guardado.

Los siguientes arranques reutilizan los datos preparados. Si prefieres prepararlos en Windows x64, usa `sm2dw/PREPARAR DATOS.cmd`.

## Controles

| Botón | Acción |
|---|---|
| Cruceta o stick izquierdo | Moverse |
| A o B | Saltar y confirmar |
| X o Y | Correr, atacar, recoger o lanzar |
| R1 | Carrera automática |
| Select | Usar el objeto de reserva |
| Start | Pausa |
| R3 | Mostrar u ocultar los FPS |
| Select + Start | Salir de la partida |

**Para correr y saltar**, mantén X o Y mientras te mueves y pulsa A o B. R1 activa la carrera automática. Select por sí solo usa el objeto de reserva. El contador de FPS empieza oculto en cada sesión.

## Imagen y rendimiento

- El lienzo de 288 × 216 se amplía manteniendo la proporción 4:3 para conservar el encuadre y los textos.
- El preparador comprueba `libyoyo.so` y `game.droid`, aplica `sm2dw-gml.delta` y genera `game.apk`.
- El parche activa el modo de rendimiento y unifica las acciones de X/Y en 31 eventos del juego.

## Partidas y actualizaciones

Copia `ports/sm2dw/saves/` fuera de la tarjeta antes de actualizar. Esta revisión no crea una copia automática al iniciar. Cierra el juego antes de sustituir el lanzador y la carpeta del port.

## Solución de problemas

| Síntoma | Qué revisar |
|---|---|
| El juego no aparece en Ports | Comprueba que `Super Mario 2D World DX.sh` esté directamente en `ports/`, junto a `sm2dw/`. |
| El instalador rechaza el archivo | Comprueba la edición y compara la huella del APK con la tabla de abajo. |
| El APK desapareció de gamedata | Si la preparación terminó, abre el port para usar los datos instalados. |
| El juego vuelve al menú tras instalar | Comprueba que el sistema admita aplicaciones y gráficos ARM de 32 bits, además del instalador ARM64. |

<details>
<summary><strong>Verificar los archivos con SHA-256</strong></summary>

En PowerShell, abre la carpeta del archivo y ejecuta `Get-FileHash -Algorithm SHA256 -LiteralPath "nombre-del-archivo"`. En Linux usa `sha256sum "nombre-del-archivo"`. Compara cada resultado con su propia huella.

| Archivo | SHA-256 |
|---|---|
| ZIP del port | `e5584899a41e3a012b1ac327b516a637e61a76c28328eb685e6a10345e52c5f5` |
| APK de referencia | `96fe8af5afe2baf0a913ae30017f99a01a2a0da262fbf38a346d46073e83853e` |

Identificador Android de la edición compatible · `com.creativearaya.sonic2sms`

</details>

[Informar de un problema](https://github.com/Riosporteador124/super-mario-2d-world-dx-r36s/issues) · Indica el modelo, el sistema, la versión y el paso que falla. Evita adjuntar el APK o tus partidas personales.

## Créditos y licencias

Port para portátiles Linux por **Dani**. Carátula del fangame difundida por Kotaku. Los autores del fangame y los titulares de las marcas y los recursos conservan sus derechos. Los componentes de terceros mantienen sus propias licencias.
