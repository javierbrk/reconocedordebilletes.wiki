# Aportes
El desarrollo de la aplicación y las contribuciones se manejaran mediante el esquema descripto a continuación

[fork a repo](https://help.github.com/articles/fork-a-repo/)

[Syncing a fork](https://help.github.com/articles/syncing-a-fork/)

En el siguiente [tutorial](https://github.com/javierbrk/reconocedordebilletes/wiki/Tutorial-Fork-y-Sincronizacion) podrán ver un ejemplo completo de como hacer todo esto para el repo de los billetes.


#Herramientas de desarrollo y su configuración
Existen dos alternativas para el desarrollo, una es utilizando eclipse, y la otra es utilizando Android Studio.

## Alternativa 1 : Eclipse
La forma mas directa de obtener todas las herramientas instaladas es mediante un instalador de NVIDIA. 
[codeworks-android](https://developer.nvidia.com/codeworks-android). Esta es una herramienta que nos simplifica el proceso de instalación y configuración de todas las herramientas necesarias para trabajar. 

* Una vez descargado el instalador ejecutarlo, 
* Presionar siguiente dos veces y seleccionar las carpetas donde descargara los instaladores individuales de cada herramienta.
* Esperar a que cargue la lista de paquetes a instalar.
* En la pestaña superior izquierda seleccionar la versión "CodeWorks for Android R4u1" esta es la ultima versión que incorpora el paquete de opencv.

### Instalación de herramientas de desarrollo
Es indispensable instalar:
* Android SDK 
    * Android SDK base
    * Android Platform tools
    * Android Build tools
* Android 4.0.3 
    * SDK plataform
    * ARM EABI v7 System Image
* Android Toolchain
    * Android DNK
    * Eclipse
    * ADT
    * Apache ant 
    * Gradle
* Middleware/API
    * OpenCV

Haga clic para cada opción en la columna "acction" correspondiente a cada opción y seleccione "install"
Puede indicar que para los demás paquetes no realice ninguna opción (no action)

### Importar proyectos y vincularlos
En la carpeta ../NVPACK/eclipse encontrará el binario del entorno de desarrollo. Una vez instalado es necesario importar la librería OPENCV al workspace. Para ello seleccione 
* File-> Import 
* elija General-> Existing Android Project. 
* Luego indique la url de la librería contemplando su directorio de instalación "/NVPACK/OpenCV-2.4.8.2-Tegra-sdk/sdk/java".

Una vez importada la librería es necesario importar el proyecto desde la pagina de GIT. 
Para ello: 
* seleccione "File-> Import" 
* elija "Git -> Projects From Git" 
* "Clone URI" y a continuación ingrese la URI del proyecto "https://github.com/javierbrk/reconocedordebilletes.git".
* Seleccione la rama "master" 
* Importe los dos proyectos "ReconJ" y "ReconTest"

Para que el proyecto compile debe cambiar las propiedades del proyecto "ReconJ" para agregar una referencia a la librería Opencv.
* Click derecho en el proyecto
* Selecciones "Properties" y elija la opción "Android"
* En la sección "Library" elimine el enlace viejo y agregue uno nuevo seleccionando la librería importada anteriormente.



## Alternativa 2 : Android Studio
Para importar el proyecto usando Android Studio se pueden seguir los siguientes pasos:

 * Descargar [Android Studio](http://developer.android.com/intl/es/sdk/index.html)
 * Descargar [Opencv 2.4.13](https://sourceforge.net/projects/opencvlibrary/files/opencv-android/2.4.13/opencv-2.4.13.5-android-sdk.zip/download) y descomprimir.
 * Importar la librería haciendo click en **Import project (Eclipse ADT, Gradle, etc.)**. En la siguiente pantalla, seleccionar el directorio de extracción (e.g. ..\OpenCV-android-sdk\sdk\java) Esto convertirá la librería a un proyecto Android Studio.

 * Una vez realizado el tutorial de [fork](https://github.com/javierbrk/reconocedordebilletes/wiki/Tutorial-Fork-y-Sincronizacion) , en la directorio Recon-J/ editar el archivo project.properties del proyecto y comentar la línea "android.library.reference" agregando un símbolo numeral al comienzo de la fila

    ``# android.library.reference.1=../../../NVPACK/OpenCV-2.4.8.2-Tegra-sdk/sdk/java

 * Importar el proyecto clonado haciendo click en **Import project (Eclipse ADT, Gradle, etc.)**
 * En la siguiente pantalla, seleccionar el directorio **../Recon-J**
 * Luego, seleccionar el directorio donde se va a importar el código. 
   Para evitar tener dos copias del código fuente y poder trabajar con normalidad sin tener que mover archivos de un lugar a otro para poder commitear, seleccionamos el mismo directorio donde se hizo git clone, es decir **../Recon-J**
 * El instalador va a decir que el directorio ya existe, que no está vacío y que ciertos datos se pueden sobrescribir.
   Seleccionamos **Yes** para continuar.
 * En la pantalla siguiente **desmarcamos** todas las opciones opciones y hacemos click en **Finish.**
 * En caso de ser necesario el instalador le solicitara que instale nuevos sdk para las versiones solicitadas por la aplicación.
 * Importar OpenCV como Android SDK module en Android Studio.
    * Para importar OpenCV SDK como modulo en el proyecto, ir a File>New>Import Module
      Luego, colocar el path donde está tu OpenCV (e.g. ..\OpenCV-android-sdk\sdk\java)
    * Presione Next y Finish.
    * Ahora necesitamos corregir la asociación con opencv.
    * Ir a File>Project Structure.
      Cuando se abra la ventana, debajo de Modules, seleccione app.
      Click Dependencies.
      Click +.
      Seleccione Module Dependencies.
      Seleccione :openCVLibrary2.4.13.5.
      Presione Ok and Ok.

Después de unos segundos, las librerías serán asociadas con el proyecto.
 
# Corridas de pruebas
Para instalar y ejecutar la aplicación en un teléfono es necesario contar con las librerías de opencv salvo que se utilice una versión con las librerías estáticas. 
La librería de opencv es necesario instalar opencv manager
