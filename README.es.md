<div align="center">

<img src="imagenes/logo.png" width="112" alt="Logo de AnotherShell">

# AnotherShell

**Un shell para Windows 11, ligero y totalmente a tu gusto.**

[English](README.md) · **Español**

[**Descargar**](../../releases/latest) · [Cambios](CHANGELOG.md) · [Avisar de un fallo](../../issues/new/choose) · [Licencia](LICENSE.txt)

<img src="imagenes/personalizar.png" width="860" alt="Ventana para personalizar AnotherShell">

</div>

AnotherShell trae su propia barra, isla dinámica, menú Inicio, escritorio y configuración. Puede abrirse en lugar del Explorador de Windows al entrar, o funcionar por encima de él. Está escrito en Rust y no lleva ningún motor web dentro.

## Qué hace

- **Barra y dock**: cada pieza donde quieras y en todas las pantallas. Avisos en los iconos, progreso de las descargas y miniaturas.
- **Isla**: música, volumen, avisos y temporizadores.
- **Inicio y buscador**: tus apps, ajustes, cuentas rápidas y los archivos de todos los discos.
- **Ventanas**: acoplarlas con diseños y sugerencias, otro Alt + Tab, Win + Tab y escritorios virtuales.
- **Sonido**: un mezclador con el volumen de cada app y por qué salida o entrada va. Funciona con Voicemeeter.
- **Juegos**: una biblioteca con los tuyos y un perfil para cada uno: mezcla de sonido, viveza, barra y datos en pantalla. Todo vuelve a su sitio al cerrar el juego.
- **Portapapeles y capturas**: historial de textos e imágenes, solo en memoria.
- **Notificaciones**: un historial que nunca se escribe en el disco.
- **Configuración propia**: pantalla, Wi-Fi, Bluetooth, luz nocturna, apps predeterminadas, programas de inicio, actualizaciones y más.
- **Tu estilo**: estilos completos, colores, letras, iconos, punteros, widgets y animaciones. Lo que no uses se apaga. Guarda todos tus ajustes en un archivo y recupéralos en otro PC.

Algunas de estas funciones solo actúan cuando AnotherShell sustituye al Explorador; con él abierto las sigue atendiendo Windows.

## Rendimiento

Procesador y memoria tal como los cuenta la pestaña Procesos del Administrador de tareas:

| Qué está haciendo | CPU | Memoria |
|:---|---:|---:|
| **En reposo** | **Menos del 0,1 %** | **14 MB** |
| Ventana de ajustes abierta, sin tocarla | 0,2 % | 23 MB |
| Aplicando un estilo completo cada segundo | 2 % | 27 MB |
| Arrastrando un ajuste sin parar | 3 % | 31 MB |

Diez segundos después de cerrar los ajustes: menos del 0,1 % y 21 MB.

**Cómo se ha medido:** versión 1.4.0 en un Ryzen 7 9800X3D (16 hilos) con dos pantallas 1080p y Windows 11 25H2, con las mismas fórmulas que el Administrador de tareas. Ajustes casi de serie, sin apps fijadas ni otras apps en ese escritorio. Medias de varias pasadas de 10 a 30 segundos, redondeadas.

Es una referencia, no una promesa. Un procesador más lento dará porcentajes más altos, y suman las apps abiertas, la música, más pantallas, los widgets o las animaciones de fondo. Contando la memoria que comparte con otros programas, el total es de 49 MB en reposo y hasta 67 MB al cambiar ajustes.

## Fotos

**Estilos de la barra**

<img src="imagenes/barras.png" alt="Cinco estilos de la barra">

**Isla, portapapeles, calendario y temporizador**

<img src="imagenes/paneles.png" alt="Paneles de isla, portapapeles, calendario y temporizador">

**Mezclador de volumen y perfil de un juego**

<img src="imagenes/sonido.png" alt="Mezclador de volumen y el perfil de un juego">

**Widgets del escritorio**

<img src="imagenes/widgets.png" alt="Widgets de reloj, música y rendimiento">

| Colores y letra | Isla |
|:---:|:---:|
| <img src="imagenes/colores.png" alt="Colores y letra"> | <img src="imagenes/isla.png" alt="Isla"> |
| **Configuración** | **Instalador** |
| <img src="imagenes/configuracion.png" alt="Configuración"> | <img src="imagenes/instalar.png" alt="Instalador"> |

## Instalar

1. Descarga `AnotherShell-Setup.exe` desde [Releases](../../releases/latest).
2. Ábrelo normal, **no** como administrador.
3. Elige si quieres usarlo en lugar del Explorador y escoge un estilo.

El instalador aún no va firmado, así que SmartScreen puede avisarte. Cada versión indica su SHA-256 para que compruebes la descarga:

```powershell
Get-FileHash .\AnotherShell-Setup.exe
```

**Para actualizar**, abre Personalizar: abajo a la izquierda está tu versión. Si hay otra se pone verde y dice **Actualización disponible**; al pulsarla la descarga de aquí, la comprueba y la instala. También puedes abrir el instalador nuevo a mano. Tus ajustes se conservan.

**Requisitos:** Windows 11 de 64 bits. De momento solo se ha probado en la versión 25H2.

## Volver al Explorador

- **Desinstálalo** desde las aplicaciones de Windows o desde los ajustes de AnotherShell.
- Si falla dos veces seguidas al abrirse, el Explorador vuelve solo.
- Si no llegas a los ajustes: pulsa Ctrl + Alt + Supr, cierra la sesión y mantén pulsada **Mayús** mientras entras.

Sin el Explorador, tus apps se abren igual, también la Microsoft Store y la Calculadora; la primera tarda un par de segundos. En lugar de la Configuración de Windows se abre la de AnotherShell.

## Privacidad

Sin cuenta, sin anuncios y sin telemetría. Solo se conecta para lo que lo necesita: la letra (manda título y artista a lrclib.net), el tiempo (manda la ciudad que elijas a open-meteo.com), la prueba de velocidad (Cloudflare) y el aviso de versiones nuevas (al iniciar y una vez al día pregunta a GitHub cuál es la última; se puede apagar, y solo la descarga si se lo pides). Tus ajustes se quedan en tu equipo, en `%USERPROFILE%\.anothershell`.

## Licencia

AnotherShell es gratis, pero **no es de código abierto**. Todos los derechos reservados. No se puede modificar, revender ni redistribuir. Lee la [licencia](LICENSE.txt).

Los componentes de terceros conservan sus licencias, que están en [THIRD-PARTY.txt](THIRD-PARTY.txt).

Windows es una marca de Microsoft Corporation. AnotherShell no tiene relación con Microsoft.
