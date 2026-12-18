# CLANNAD PS Vita en Español

Parche de traducción al español latino para CLANNAD de PS Vita, adaptado de la traducción original de PC y del parche en inglés para Vita.

## Juego Compatible

- CLANNAD (PS Vita) — PCSG00415.

## Características

- Guion completo en español, incluido After Story.
- Decisiones, nombres, fechas y títulos traducidos.
- Menús, configuración, asignación de botones y mensajes del sistema traducidos.
- Imágenes con texto traducidas: créditos, carteles, notas y títulos.
- Video de apertura y créditos finales en español.
- Manual electrónico en español.
- Fuentes del juego con acentos, ñ, ¿ y ¡.
- Voces originales en japonés.

## Estado

**Versión 0.5 — prueba pública.** El juego es muy largo y todavía no se ha jugado completo con esta traducción. Si encuentras un error, abre un [issue](../../issues) con una captura y la escena donde ocurrió.

## Descarga

El parche está disponible en la sección [Releases](../../releases).

## Instalación

El parche **no incluye archivos del juego**: convierte los archivos de tu propia copia mediante xdelta, igual que el parche en inglés. No hace falta instalar antes el parche en inglés.

Necesitas estos 17 archivos de tu copia del juego:

`eboot.bin` `imgcg.tbl` `imgcg00.pak` `imgscr.tbl` `imgscr00.pak` `imgsys.tbl` `imgsys00.pak` `op00.mp4` `ed00.mp4` `gothp32.fnt` `gothp32.pro` `mdnp32.fnt` `mdnp32.pro` `mgothp32.fnt` `mgothp32.pro` `minp32.fnt` `minp32.pro`

### PS Vita / PS TV

1. Instala el plugin rePatch.
2. En VitaShell, ponte sobre `ux0:app/PCSG00415`, presiona Triángulo y elige **Open decrypted**.
3. Copia los 17 archivos a tu PC. Si VitaShell no te deja copiarlos por USB, cópialos primero a otra carpeta de la consola.
4. Ponlos en la carpeta `input` del parche.
5. Ejecuta el archivo de tu sistema: `Windows.bat`, `Linux.sh` o `Mac.command`.
6. Copia la carpeta `repatch` a la raíz de `ux0:`. Si ya tenías el rePatch del parche en inglés, bórralo antes.
7. Reinicia la consola y abre el juego.

### Vita3K

1. Instala CLANNAD (PCSG00415) en Vita3K.
2. Haz clic derecho sobre el juego y selecciona **Open Application Folder**.
3. Haz una copia de seguridad de esa carpeta.
4. Copia los 17 archivos a la carpeta `input` del parche.
5. Ejecuta el archivo de tu sistema: `Windows.bat`, `Linux.sh` o `Mac.command`.
6. Copia el contenido de `repatch/PCSG00415` en la carpeta del juego y acepta reemplazar.

Si el script marca **ERROR** en algún archivo, ese archivo no es el original esperado: está modificado por otro parche o el volcado está dañado.

### Versiones compatibles

| Juego | ID | Base |
|---|---|---|
| CLANNAD | PCSG00415 | Archivos originales japoneses (VitaShell) o versión en inglés v1.0 para Vita3K |

Para información adicional, consulta el archivo LEEME.txt incluido en la release.

## Consideraciones

- Empieza una partida nueva. Las partidas guardadas con otra versión pueden mostrar textos anteriores en el historial.
- El logo -クラナド-, los nombres del staff en los créditos y las placas de nombres del video de apertura permanecen en japonés.
- Las notas de la maleta de Kotomi en otros idiomas se conservan como en el juego original.
- Los trofeos no están traducidos.
- El nombre por defecto del protagonista en la pantalla de cambio de nombre permanece en japonés, porque el juego lo usa para activar las voces.
- El parche funciona en Vita3K; en consola todavía falta probarlo.

## Créditos

Las traducciones originales no son de mi autoría. Este proyecto consiste en su adaptación a la versión de PS Vita, junto con las modificaciones técnicas necesarias para su funcionamiento.

### Traducción al español

- **Igna:** traducción original al español de la versión de Steam.

[Proyecto de traducción original](https://steamcommunity.com/sharedfiles/filedetails/?id=3832556009)

### Parche en inglés para PS Vita

- **FineThenIWill:** parche en inglés para PS Vita, base de los gráficos y del guion.

### Herramientas

- **devseed:** galgamereverse.
- **RikuKH3:** prot_tblpak.
- **Joshua MacDonald:** xdelta3.

### Adaptación a PS Vita

- **Darklink09:** port de la traducción, adaptación técnica, gráficos, videos y modificaciones adicionales para PS Vita.

Todos los créditos y agradecimientos a los autores de las traducciones y herramientas originales, sin cuyo trabajo este proyecto no habría sido posible.

## Aviso

Proyecto realizado por aficionados, sin fines de lucro.

CLANNAD pertenece a Key, VisualArt's y PROTOTYPE. Este proyecto no está afiliado oficialmente con sus desarrolladores ni distribuidores.

Este repositorio y sus releases no contienen archivos del juego. El parche requiere una copia propia de CLANNAD para PS Vita.
