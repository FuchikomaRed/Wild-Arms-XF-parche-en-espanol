# Wild Arms XF — Traducción al español

Traducción no oficial al español de España de **Wild Arms XF** (PSP, ULES-01085, Europa), hecha a partir de la versión inglesa.

Versión del parche: **v1.0** (versión preliminar) · Fecha: 2026-12-29

![Antes y después]<img width="980" height="880" alt="comparativa" src="https://github.com/user-attachments/assets/1baa356a-5602-4952-beed-023600da584f" />

## Qué incluye

- Guion completo: historia, combates, poblaciones y tutoriales.
- Menús, objetos, habilidades, clases, enemigos y mensajes de combate.
- Ficha de guardado y mensajes del sistema.
- Rótulos, títulos de acto, avisos y siglas redibujados.
- Vídeos: cargos de la introducción y de los créditos, y epílogo narrado.
- Letras con tilde, ñ, ü, ¿ y ¡, que el juego no tenía.

Las voces no cambian: puedes elegir inglés o japonés en la configuración del juego.

## Qué necesitas

- Tu propia copia del juego. **No se incluye.**
- 1,7 GB libres.
- Python 3.8 o posterior (gratuito), salvo que uses la alternativa manual.

Comprueba que tu copia es esta:

| Archivo | Tamaño | SHA-1 | CRC32 |
|---|---|---|---|
| ISO original (ULES-01085) | 1.681.227.776 bytes | `18fd16c40dbef0c29a985d2ceb646b379baad562` | `383BA1CB` |
| ISO traducida v1.0 | 1.681.227.776 bytes | `6f28c6e6dd71060e1604325cc50eb5f164c725bc` | `5EEF3479` |

La copia original no se ha contrastado con la base de datos de Redump. El aplicador admite ISO y CSO. Si tienes un CHD, conviértelo antes: `chdman extractdvd -i juego.chd -o juego.iso`.

## Instalación

Descarga el `.zip` de [Releases](../../releases) y descomprímelo entero.

### Windows

1. Copia tu juego (`.iso` o `.cso`) en la carpeta `parche`.
2. Haz doble clic en **`Aplicar_en_Windows.bat`**.
3. Se creará `Wild Arms XF (ES) v1.0.iso` en la misma carpeta.

*Alternativa manual (sin probar con este parche):* abre [Flips](https://github.com/Alcaro/Flips), elige *Apply Patch*, el archivo `.bps` y tu ISO original.

### macOS

1. Copia tu juego (`.iso` o `.cso`) en la carpeta `parche`.
2. Haz doble clic en **`Aplicar_en_Mac.command`**.
3. Se creará `Wild Arms XF (ES) v1.0.iso` en la misma carpeta.

Si macOS bloquea el archivo, usa el Terminal.

### Terminal (macOS y Linux)

```bash
python3 aplicar_traduccion.py "/ruta/completa/a/tu juego.iso"
```

El aplicador comprueba tu copia y el resultado. Nunca modifica el original ni sobrescribe nada.

## Cómo jugar

- Probado en RetroArch con el núcleo PPSSPP (1.18.1 y 2.0.1).
- **No se ha probado en una PSP real.** Si lo haces, cuéntanos cómo va.
- Los estados guardados del emulador hechos con el juego en inglés seguirán mostrando textos en inglés. Usa las partidas guardadas del propio juego.
- Las partidas antiguas pueden conservar el nombre del lugar en inglés en su ficha hasta que vuelvas a guardar.

## Decisiones de traducción

| Elemento | Decisión | Motivo |
|---|---|---|
| Personajes y lugares principales | Se mantienen los nombres de la versión inglesa | Son los oficiales occidentales |
| Drifter | Errante | Decisión del proyecto |
| ARM / ARMs | Se mantiene | Seña de identidad de la saga |
| HP, MP, VP, ATK, RFX… | PV, PM, VT, ATQ, VEL… | Siglas españolas en todo el juego |
| Labyrinthia | Trata de usted a todos | Rasgo de su voz |
| Algunos objetos y enemigos | Nombres abreviados | No cabían en las listas |
| Logotipos | Se mantienen | Son logotipos |
| Nombres del equipo en los créditos | Se mantienen; se traducen los cargos | Nombres propios |

Más detalles en [decisiones de traducción](docs/decisiones_de_traduccion.md), [glosario](docs/glosario_v1.0.csv), [objetos y habilidades](docs/objetos_y_habilidades.csv) y [fichas de estilo](docs/criterios_de_estilo.md).

## Estado de las pruebas

- Las 270 escenas de historia se han recorrido con pruebas automáticas y terminan sin errores.
- Los 99 combates cargan y arrancan. Uno se ha jugado hasta la victoria y hasta la derrota.
- Probado también: tiendas, guardar y cargar, contratación, cambio de clase, habilidades y configuración.

**Pendiente de comprobar:**

- Una partida seguida de principio a fin.
- La búsqueda con zonas abiertas y el taller de síntesis con recetas.
- El funcionamiento en una PSP real.

## Problemas conocidos

- La ficha de guardado va sin tildes: la dibuja el sistema de la consola.
- El teclado para poner nombre a las unidades no tiene ñ ni tildes, igual que en el original.
- La barra de ayuda inferior va sin tildes: usa una letra diminuta que no las tiene.

## Cómo reportar un fallo

Abre un *issue* con la plantilla «Reportar fallo» ([también aquí](docs/reportar_fallo.md)). Indica la versión del parche, el emulador o consola, dónde ocurre, qué esperabas y qué viste. Ayuda mucho una captura y una partida guardada justo antes.

Las erratas y sugerencias de estilo también son bienvenidas.

## Uso de herramientas de IA

En este proyecto se han utilizado herramientas de inteligencia artificial (Claude, de Anthropic) para la traducción, el análisis técnico, la creación de herramientas y las pruebas automáticas, con revisión, decisiones y pruebas de FuchikomaRed.

## Créditos

- Traducción, herramientas y pruebas: FuchikomaRed
- Fuentes usadas: TeX Gyre Schola (GUST Font License); Archivo, Archivo Black, M PLUS 1p y M PLUS 1 Code (SIL Open Font License)
- Herramientas de terceros: PPSSPP, FFmpeg, x264

## Aviso legal

Proyecto de aficionados sin ánimo de lucro, no afiliado a Sony Computer Entertainment ni a Media.Vision. No se distribuye el juego, solo un parche de diferencias. Necesitas tu propia copia legal.

## Historial de versiones

Ver [CHANGELOG.md](CHANGELOG.md).
