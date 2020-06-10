# Armar entorno de Desarrollo
El proyecto se encuentra desarrollado en lenguaje **Java** y **C++** mientras que el entorno de desarrollo sugerido es **Android Studio** (IDE oficial de Google).

Para comenzar a desarrollar en la aplicacion, es necesario armar el entorno de desarrollo. Para esto le ofrecemos 2 opciones:
* Puede ver el siguiente [video](https://www.youtube.com/watch?v=IHNxErVG9fI&t=22s) donde se describen todos los pasos (no se explican las configuraciones de git).

* Otra opcion es realizar los pasos descriptos a continuación:

**1. Fork al repo + Configuraciones en Git**

Para descargar el codigo fuente es necesario realizar un fork al repositorio y luego clonar el proyecto para tenerlo en sus maquinas.

Por esta razon, primero deben relizar las configuraciones de git descriptas a continuacion:
* [fork a repo](https://help.github.com/articles/fork-a-repo/)

* [Syncing a fork](https://help.github.com/articles/syncing-a-fork/)

**2. Clonar proyecto**

Luego de realizar las configuraciones pueden obtener el codigo fuente en el siguiente [tutorial](https://github.com/javierbrk/reconocedordebilletes/wiki/Tutorial-Fork-y-Sincronizacion)

**3. Modificar archivo**

En el directorio Recon-J/ editar el archivo project.properties y comentar la línea "android.library.reference" agregando un símbolo numeral al comienzo de la fila

``# android.library.reference.1=../../../NVPACK/OpenCV-2.4.8.2-Tegra-sdk/sdk/java

**4. Descargar y extraer librería OpenCV**

Descargar [Opencv 2.4.13](https://sourceforge.net/projects/opencvlibrary/files/opencv-android/2.4.13/opencv-2.4.13.5-android-sdk.zip/download) y descomprimir.

**5. Descargar e Instalar Android Studio**

En el siguiente link encontrará la ultima version de [Android Studio](https://developer.android.com/studio?hl=es)

**6. Importar proyecto Java**

Presionamos el boton **Import project (Eclipse ADT, Gradle, etc.)** y luego pegamos la ruta al directorio \OpenCV-android-sdk\sdk\java

Esto convertirá la librería a un proyecto Android Studio.

**7. Importar proyecto Recon-J**

En File --> New --> Import Project pegamos la ruta al directorio **../Recon-J**

Luego, seleccionar el directorio donde se va a importar el código. 
Para evitar tener dos copias del código fuente y poder trabajar con normalidad sin tener que mover archivos de un lugar a otro para poder commitear, seleccionamos el mismo directorio donde se hizo git clone, es decir, **../Recon-J**

En la pantalla siguiente **desmarcamos** todas las opciones opciones y hacemos click en **Finish.**
 * En caso de ser necesario el instalador le solicitara que instale nuevos sdk para las versiones solicitadas por la aplicación.
 * Si ocurren algunos errores, puede ver el video del principio para ver como se solucionan.

**8. Importar modulo SDK**

En File --> New --> Import Module pegamos la ruta al directorio \OpenCV-android-sdk\sdk\java y presionamos **Next** y **Finish**.

Luego nos dirigimos a File --> Project Structure. Cuando se abra la ventana
* Solapa **Dependencies**, luego **Recon**
* Presionamos boton + y seleccionamos **Module Dependencies**
* Seleccionamos **openCVLibrary2.4.13.5** y presionamos **OK** y **OK**

Después de unos segundos, las librerías serán asociadas con el proyecto.