## Permite la manipulación de objetos XML.

Para instalarlo será necesario descargarlo de la siguiente dirección:

[Descarga de jaxb-ri]

Y descargaremos el fichero pulsando el botón Donwload.

### Configuración

Para configurarlo será necesario configurar una variable de entorno **JAXB_HOME** apuntando al directorio de instalación por ejemplo:

**JAXB_HOME = jaxb-ri-4.0.5\jaxb-ri**

Con esto, se pueden utilizar las herramienta de generación de clases a partir de un xsd (xjc.bat) y generación de un esquema a partir del xml (schemagen.bat)

### Generar clases Java a partir del xsd

**Se ejecuta el comando:**

xjc -d src -p org.example MiEsquema.xsd

**Parámetros:**

-d src: Los archivos generados se crearan en esa carpeta «src» (El directorio debe existir).

-p org.example: Indica el paquete (package) de destino, para este ejemplo el paquete es «org.example»

MiEsquema.xsd:  Es el esquema base para la creación de clases

