******

### Historial de versiones

******

# v2.1.2

###### 2026/12/04

* `Corrección` Cuando la apariencia del complemento no coincidía con la del sistema (por ejemplo, un sistema claro con el complemento siguiendo un AutoJs6 oscuro), un arranque en frío mostraba primero el modo y el idioma del sistema y luego saltaba a los del complemento. Ahora el complemento recuerda el último idioma, modo y color de tema de AutoJs6, así que la primera pantalla de un arranque en frío ya los usa; en Android 12 y posteriores además comunica su apariencia al sistema, así que desde el segundo inicio después de instalarlo la pantalla de inicio también la usa desde el principio (en Android 11 y anteriores la pantalla de inicio sigue al sistema)
* `Mejora` Se reemplazaron los enlaces a autojs6.com por sus direcciones en GitHub (el dominio caduca en marzo de 2027)

# v2.1.1

###### 2026/11/20

* `Mejora` La página Historial de versiones se expande y contrae por versión: una versión contraída muestra su fecha y el número de entradas por categoría, una expandida nombra cada categoría una sola vez; todas las versiones se pueden expandir o contraer a la vez, la más reciente se abre expandida y el subtítulo muestra el nombre del plugin
* `Mejora` Se reescribieron las instrucciones del Centro de plugins en cinco partes: primeros pasos, funciones principales, uso en scripts, requisitos y preguntas frecuentes
* `Dependencia` Se añadió Jetpack Compose BOM 2026.09.00 (página Historial de versiones)
* `Dependencia` Se actualizaron los plugins de compilación compartidos versión 1.9.0 -> 1.9.7

# v2.1.0

###### 2026/10/17

* `Función` Con AutoJs6 6.8.0 o posterior, la conversión china de este plugin se ofrece como la herramienta opencc_convert a MCP Server (para asistentes de IA) y a plugins.tools en los scripts; los nombres de conversión son los mismos 32 que los del objeto opencc, hasta 16384 caracteres por llamada
* `Corrección` En la interfaz en árabe, 3-Hanzi CC ya no aparece invertido como Hanzi CC-3
* `Corrección` En la interfaz en árabe, la página del historial de versiones ya no pega la fecha al número de versión, y las entradas que empiezan con una palabra en inglés como README se leen de derecha a izquierda como las demás
* `Corrección` En la página del historial de versiones, los nombres como opencc y S2T de versiones anteriores ya no muestran acentos graves sobrantes, que en árabe además aparecían en el extremo opuesto de la línea

# v2.0.1

###### 2026/10/05

* `Mejora` Los iconos del centro de plugins usan los tamaños, posiciones, imágenes claras y oscuras y fondos circulares ajustados en Icon Studio, conservando fuentes y parámetros reproducibles
* `Mejora` Los iconos de información de la aplicación de Android comparten las imágenes y los fondos claros y oscuros de Icon Studio, conservando las imágenes transparentes del centro de plugins y las opciones del lanzador

# v2.0.0

###### 2026/10/04

* `Aviso` El identificador cambia de io.github.supermonster003.autojs6.plugin.opencc a io.github.supermonster003.autojs6.plugin.three.hanzi.cc. Android lo instala como una aplicación independiente; se pueden conservar las aplicaciones y los datos anteriores, sin migración automática de ajustes
* `Mejora` 3-Hanzi CC utiliza el diseño Hanzi proporcionado por el mantenedor en el inicio, lanzador, documentación y centro de plugins

# v1.5.0

###### 2026/09/30

* `Función` Elige iconos de inicio adaptables claros, oscuros, automáticos (predeterminados) o transparentes en Ajustes. Los colores automáticos y la transparencia dependen del lanzador.
* `Corrección` Las actualizaciones mantienen una sola entrada y conservan el icono elegido expresamente. La apariencia del anfitrión se lee en segundo plano sin interrumpir los cambios pendientes.
* `Mejora` Ajustes uniformes de idioma, modo oscuro, color e icono, con fondos neutros, controles temáticos y confirmación. Previsualiza colores predefinidos o HEX/RGB antes de aplicarlos. Cancelar conserva los ajustes guardados.
* `Mejora` Tamaño visual uniforme de los iconos del lanzador y del Centro de complementos, con fondos transparentes y diseños en blanco, negro o grises neutros

# v1.4.2

###### 2026/09/19

* `Corrección` Advertencias de lectura de SDK XML v4 con AGP 9.1 y comprobaciones de alineación nativa de APK activadas por error al ensamblar pruebas unitarias JVM, mediante los plugins de compilación compartidos 1.8.3
* `Mejora` Tras compileSdk, targetSdk sube a 37 (Android 17); el comportamiento del plugin no depende del nuevo objetivo

# v1.4.1

###### 2026/09/15

* `Mejora` compileSdk sube a 37 (Android 17); targetSdk se mantiene en 36 hasta verificar el comportamiento que depende del objetivo

# v1.4.0

###### 2026/09/13

* `Función` Unificar la interfaz independiente con Material 3 y añadir ajustes, información e historial de versiones, con preferencias de idioma y tema
* `Función` Añadir búsquedas manuales y automáticas opcionales de actualizaciones de GitHub, un intervalo de 12 horas y gestión de versiones ignoradas; el texto convertido permanece en el dispositivo
* `Corrección` Usar fechas de compilación en inglés independientemente del idioma de la máquina
* `Corrección` Informar solo de las ABI nativas presentes en el APK instalado
* `Corrección` Comparar correctamente los identificadores numéricos de versiones preliminares al buscar actualizaciones
* `Mejora` Puntuación uniforme en los textos de la interfaz
* `Mejora` Verificación de compilación de la alineación de páginas de 16 KB en bibliotecas nativas de 64 bits, con controles del contrato manifest e informes JSON
* `Mejora` Activación del host, metadatos, documentación traducida y recopilación de APK firmados conforme a las convenciones comunes

# v1.3.0

###### 2026/09/03

* `Aviso` El mismo APK funciona ahora tanto como aplicación autónoma totalmente sin conexión en Android 7.0+ como en su función existente de complemento para AutoJs6; AutoJs6 solo es necesario para la ruta del complemento
* `Función` Añade un lanzador de escritorio y un editor totalmente sin conexión para los 14 tipos de conversión OpenCC, con acciones para convertir, cancelar, borrar, pegar, intercambiar, copiar y compartir, procesamiento de textos largos en segundo plano y restauración tras rotación o recreación del proceso
* `Función` Añade una interfaz autónoma en 10 idiomas con temas claro/oscuro, RTL, fuentes grandes, semántica y orden de foco para TalkBack, atajos de teclado, áreas desplazables y seleccionables por separado, y diseños adaptables para teléfono, tableta y pantalla dividida
* `Mejora` Comparte un único motor oficial OpenCC para todo el proceso entre las entradas autónoma y Binder, conservando el applicationId, la identidad de firma, el límite de permisos del complemento, los números de transacción AIDL y los valores predeterminados sin conexión/sin historial
* `Mejora` Amplía la verificación a minSdk 24, ARM de 32 bits, arm64, x86, x86_64 y páginas reales de 16 KB; audita las propiedades locale, manifest, R8, ELF y ZIP de los APK finales y fija capturas de interfaz reproducibles sin editar
* `Mejora` Verifica que la actualización directa desde v1.2.0 conserve el UID del paquete y el servicio del complemento mientras añade exactamente un lanzador, y ejecuta conversiones de UI y Binder heredado sin procesar sobre la release firmada y minificada

# v1.2.0

###### 2026/09/01

* `Aviso` Los diccionarios de OpenCC 1.4.2 cambian intencionadamente algunos resultados, como `复盘` -> `復盤`, `内卷` -> `內捲`, conservar `什么怎么这么` y `内存条` -> `記憶體模組`; la lista completa está en el informe de migración
* `Mejora` Compilar directamente OpenCC 1.4.2 oficial y los diccionarios de la misma versión en una biblioteca JNI enlazada estáticamente por ABI, manteniendo toda la conversión sin conexión
* `Mejora` Admitir dispositivos con páginas de 16 KB mediante NDK 28.2, alineación ELF y ZIP de 16 KB y verificación Binder en un emulador real de 16 KB
* `Mejora` Instalar atómicamente el ZIP de recursos fijado con validación de tamaño y SHA-256, recuperación automática ante daños, conversión JNI segura para Unicode y caché de convertidores de uso frecuente
* `Dependencia` Eliminar el envoltorio sin mantenimiento `com.github.brooklet:android-opencc:1.2.2` y fijar OpenCC oficial `ver.1.4.2` en el commit `025f371dc76b598d77384fbdab90c937471844d8`
* `Dependencia` Documentar las fuentes y licencias incluidas de OpenCC, Marisa Trie, Darts Clone y RapidJSON en `THIRD_PARTY_NOTICES.md`

# v1.1.0

###### 2026/09/01

* `Función` Actualización al contrato de complemento OpenCC versión 2 con `getSupportedConversionTypes()`, para que los hosts recientes descubran los 14 tipos de conversión que admite realmente el complemento
* `Función` Incorporación de `convertBatch(texts, conversionType)` para convertir hasta 1024 segmentos de texto en una sola ida y vuelta de Binder, manteniendo la ruta por elemento para hosts antiguos
* `Función` Incorporación de `convertChain(text, conversionTypes)` para ejecutar hasta 32 etapas en una llamada, reduciendo los métodos compuestos en hosts recientes de hasta 3 idas y vueltas de Binder a 1
* `Mejora` Entrega de instrucciones localizadas mediante `PluginInfo.instruction` y publicación de la versión del contrato y los tipos de conversión admitidos mediante capabilities
* `Mejora` Conservación de los métodos AIDL y números de transacción originales, con pruebas unitarias y Binder reales para llamadas ampliadas, compatibilidad heredada, límites de tamaño y rutas de error
* `Mejora` Unificar el diseño del README y la gestión de versiones de la plataforma Gradle

# v1.0.2

###### 2026/08/31

* `Aviso` Esta versión mejora únicamente la documentación y el flujo de compilación; el comportamiento de conversión de OpenCC y los 14 tipos de conversión principales no cambian
* `Mejora` Reestructuración del README en los 10 idiomas con pasos de instalación, una guía para elegir paquetes, una comprobación rápida, la lista completa de 33 métodos de script, preguntas frecuentes y detalles sobre permisos y seguridad
* `Mejora` Generación de las instrucciones del centro de complementos desde la misma fuente JSON localizada que el README y el CHANGELOG, manteniendo sincronizados todos los documentos de Android desde una única fuente
* `Mejora` Refuerzo de la validación de la documentación y ejecución en GitHub Actions, con detección automática de estructuras incoherentes entre idiomas, archivos generados desactualizados, artefactos huérfanos, versiones no alineadas y marcadores residuales
* `Mejora` Incorporación de ROADMAP.md con listas de hitos verificables para documentación, ingeniería, capacidades de conversión y evolución del entorno de ejecución
* `Mejora` Migración de la configuración de Gradle a `org.autojs.build.platform-versions` 1.4.1 y uso de foojay para resolver el JDK automáticamente, simplificando y normalizando el entorno de compilación

# v1.0.1

###### 2026/07/14

* `Mejora` Distribución de paquetes divididos por arquitectura de procesador (ABI): paquetes de una sola ABI para `arm64-v8a`, `armeabi-v7a`, `x86_64` y `x86`, más un paquete `universal` con todas las arquitecturas, de modo que cada dispositivo instala solo lo que necesita y las descargas son más pequeñas
* `Mejora` Publicación de la lista de ABI compatibles en la información del complemento, para que AutoJs6 y el centro de complementos puedan identificar las variantes del complemento adecuadas para el dispositivo actual
* `Mejora` Incorporación de la versión, la ABI y la suma de comprobación CRC32 a los nombres de los archivos APK publicados, lo que facilita verificar la integridad de los archivos descargados

# v1.0.0

###### 2026/07/14

* `Función` Primera versión estable: proporciona a AutoJs6 la conversión de chino de OpenCC como complemento independiente, con el ID del complemento y el motor establecidos ambos en `opencc`
* `Función` AutoJs6 descubre y llama al complemento automáticamente mediante `org.autojs.plugin.OPENCC`; funciona justo después de la instalación, sin configuración ni reinicio
* `Función` Compatibilidad con los 14 tipos de conversión estándar de OpenCC, que cubren la conversión entre simplificado y tradicional, las variantes de Hong Kong y Taiwán y el shinjitai japonés: `S2T`/`S2TW`/`S2TWP`/`S2HK`/`T2S`/`T2TW`/`T2HK`/`T2JP`/`TW2S`/`TW2T`/`TW2SP`/`HK2S`/`HK2T`/`JP2T`
* `Función` Metadatos del complemento e instrucciones de uso localizados en 10 idiomas: chino simplificado, chino tradicional de Hong Kong, chino tradicional de Taiwán, inglés, francés, español, japonés, coreano, ruso y árabe
* `Función` README multilingüe con ejemplos de uso, instrucciones de compilación y enlaces relacionados
