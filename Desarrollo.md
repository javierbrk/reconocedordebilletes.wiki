# Aportes
El desarrollo de la aplicación y las contribuciones se manejaran mediante el esquema descripto a continuación

[fork a repo](https://help.github.com/articles/fork-a-repo/)

[Syncing a fork](https://help.github.com/articles/syncing-a-fork/)

En el siguiente [tutorial](https://github.com/javierbrk/reconocedordebilletes/wiki/Tutorial-Fork-y-Sincronizacion) podrán ver un ejemplo completo de como hacer todo esto para el repo de los billetes.


#Herramientas de desarrollo y su configuración
Existen dos alternativas para el desarrollo, una es utilizando eclipse, y la otra es utilizando Android Studio.

## Eclipse
La forma mas directa de obtener todas las herramientas instaladas es mediante un instalador de NVIDIA. 
[codeworks-android](https://developer.nvidia.com/codeworks-android)

### Instalación de herramientas de desarrollo
Es indispensable instalar:
* Android 4.0.3 
* Eclipse
* OpenCV2.4

### Importar proyectos y vincularlos
Una vez instalado es necesario importar los proyectos desde el repositorio local del proyecto.
Una vez importados los dos proyectos es necesario importar el proyecto de la librería de opencv. Para que el proyecto compile debe cambiar las propiedades del proyecto ReconJ para agregar una referencia a la librería de opencv.


## Android Studio
Para importar el proyecto usando Android Studio se pueden seguir los siguientes pasos:

 * Descargar [Android Studio](http://developer.android.com/intl/es/sdk/index.html)
 * Una vez instalado, importar el proyecto haciendo click en **Import project (Eclipse ADT, Gradle, etc.)**
 * En la siguiente pantalla, seleccionar el directorio **../Recon-J**
 * Luego, seleccionar el directorio donde se va a importar el código. 
   Para evitar tener dos copias del código fuente y poder trabajar con normalidad sin tener que mover archivos de un lugar a otro para poder commitear, seleccionamos el mismo directorio donde se hizo git clone, es decir **../Recon-J**
 * El instalador va a decir que el directorio ya existe, que no está vacío y que ciertos datos se pueden sobrescribir.
   Seleccionamos **Yes** para continuar.
 * En la pantalla siguiente **desmarcamos** todas las opciones opciones y hacemos click en **Finish.**
 
 ### Importar OpenCV como Android SDK module en Android Studio.
    * Para importar OpenCV SDK como modulo en el proyecto, ir a File>New>Import Module
      Luego, colocar el path donde está tu OpenCV (e.g. ..\OpenCV-android-sdk\sdk\java)
    * Precione Next y Finish.
    * Ahora necesitamos corregir la asociacion con opencv.
    * Ir a File>Project Structure.
      Cuando se abra la ventana, debajo de Modules, seleccione app.
      Click Dependencies.
      Click +.
      Seleccione Module Dependencies.
      Seleccione :openCVLibrary300.
      Presione Ok and Ok.

Despues de unos segundos, las librerias seran asociadas con el projecto.
 
# Corridas de puebas
Para instalar y ejecutar la aplicación en un teléfono es necesario contar con las librerías de opencv salvo que se utilice una versión con las librerías estáticas. 
La librería de opencv es necesario instalar opencv manager
