# Necronomicón Launcher

Mods accesibles para tus juegos. Antes se llamaba Gestor de mods accesible.
In English: [README-en.md](README-en.md).

Un programa gratis para Windows que te instala, actualiza y quita mods de videojuegos.
Está hecho para usarse con teclado y lector de pantalla (NVDA): todo se alcanza sin ratón
y te va diciendo qué pasa.

Lo que hace por ti:

- Encuentra tus juegos de Steam, GOG y Epic, y también los que tengas sueltos en carpetas.
- Baja los mods de un catálogo firmado y comprueba cada archivo antes de instalarlo.
- Guarda una copia de lo que va a cambiar. Si algo sale mal, tu juego vuelve a como estaba.
- Te avisa cuando sale una versión nueva de un mod o del programa.
- Te deja proponer mods que faltan en el catálogo, sin crear ninguna cuenta.
- Algunos mods son ports para PC que necesitan tu propia imagen de disco (Mario Kart Wii,
  Melee, Tenkaichi 3, Mortal Kombat 9). El programa mira si es la región correcta y no la modifica.

## Descargarlo

1. Ve a la última versión: https://github.com/lucifernava/necronomicon-launcher/releases/latest
2. En "Assets", baja el archivo que empieza por `NecronomiconLauncher-` y termina en `.zip`.
3. Extráelo en una carpeta tuya, por ejemplo en Documentos. En "Archivos de programa" no,
   porque ahí no podría actualizarse solo.
4. Entra en la carpeta `Necronomicon Launcher` y abre `Necronomicon Launcher.exe`.

### Windows dice que protegió mi PC

Puede salir la primera vez. El programa no lleva firma de editor, que es un certificado de
pago. Elige "Más información" y luego "Ejecutar de todas formas".

Si quieres asegurarte antes de que el archivo es el original, abre PowerShell en la carpeta
donde lo bajaste y escribe esto, con el nombre de tu archivo:

    Get-FileHash NecronomiconLauncher-0.12.0.zip

El resultado tiene que ser igual al código sha256 que GitHub muestra junto al archivo, en
"Assets". Da igual si unas letras salen en mayúsculas y otras en minúsculas.

### Cuando salga otra versión

No tienes que volver aquí. El programa avisa al abrirse, eliges "Actualizar ahora" y se
vuelve a abrir ya actualizado, con tus mods y tus opciones como los dejaste. También puedes
buscarla tú en el menú Ayuda, "Buscar actualización del programa".

## Idioma

Está en español y en inglés. La primera vez usa el español si tu Windows está en español, y si
no, el inglés. Si ya usabas el programa, sigue en español. Se cambia en el menú Ver, "Idioma del
programa", y se nota al volver a abrirlo.

## Proponer un mod

¿Falta un mod? En la pestaña "Proponer un mod" (Control+3) escribes el juego, el nombre del mod y
su enlace, y lo mandas (si no tienes enlace, di quién lo hizo). El juego puede ser cualquiera, aunque no esté en el catálogo.
Si ya tienes el mod puesto, "Cargar mod" saca varios datos solo.

Antes de mandar nada te enseña todo lo que va a salir de tu equipo. Va cifrado, por el servicio
ntfy.sh, y no se mandan ni tu nombre de usuario ni tus carpetas. Si quieres, puedes
adjuntar el mod en un zip de hasta 100 MB: se sube cifrado a Filebin y solo yo puedo abrirlo. En la lista
verás "Enviado", y "Listo" cuando me haya llegado; eso no quiere decir que esté aprobado. Reviso
cada mod antes de ponerlo en el catálogo.

## Atajos de teclado

Generales:
- Control+Tab: cambiar entre las pestañas Mods, Juegos y Proponer un mod. Control+1, 2 y 3: ir a cada una.
- Alt+L: ir a la lista. Alt+S: ir al campo Estado, donde queda el último mensaje.
- Escape: detener una descarga o una búsqueda.
- F1: ayuda con todos los atajos. Control+P: opciones. Alt+F4: salir.
- Tecla de aplicaciones o Mayúsculas+F10 sobre una lista: menú con sus acciones.

Pestaña Mods:
- Alt+T: vista (Todos, Instalados, No instalados, Con actualización, Solo beta, Sin beta, Novedades: lo agregado hace poco). Control+Mayúsculas+1 a 7: cambiar de vista directamente.
- Alt+J: elegir el juego. Control+F o Alt+B: buscar un mod.
- Alt+E: elegir el idioma de los mods.
- Intro o Alt+N: información del mod.
- Alt+I: instalar. Alt+U: actualizar. Alt+D: desinstalar.
- Alt+R: restaurar la copia de respaldo. Alt+C: eliminar la copia de respaldo.
- F5: buscar actualizaciones de los mods instalados.

Pestaña Juegos:
- Control+J: abrir el juego elegido.
- F5: buscar juegos automáticamente.
- Control+O: elegir a mano la carpeta del juego, o la imagen de disco si el juego la usa. Control+R: quitar la carpeta elegida.
- Control+E: abrir la carpeta en el Explorador. Control+B: carpetas donde buscar.

Pestaña Proponer un mod:
- Alt+O: cargar un mod nuevo. Alt+E: editarlo. Alt+B: borrarlo de la lista.
- Alt+Q: revisar lo que se enviaría. Alt+P: enviarlo para revisión.
- F5: preguntar si ya llegó.

## Licencia

Puedes usarlo gratis, pero no copiarlo ni redistribuirlo: todos los derechos reservados.
Los detalles están en [LICENCIA.txt](LICENCIA.txt).

Dentro van 7-Zip (GNU LGPL, https://www.7-zip.org) y otros componentes, cada uno con su
licencia. Están todos en [TERCEROS.txt](TERCEROS.txt).
