## Error en android 5+
La aplicación del master no funciona en android 5 o superior. 
Para ello se creo una rama llamada staticLib. Esta rama contiene una versión de la aplicación que es capaz de correr en teléfonos arm con versiones de android 5 o superior. 
Sin embargo esta versión conlleva una perdida de performance que en un dispositivo Samsung Core 2 es en promedio de 2.2 segundos por prueba. Esto se puede ver en las hojas de calculo [dinamic Library](https://github.com/javierbrk/reconocedordebilletes/blob/staticCVlibs/ReconTest/results/SamsungCoreDuos-Android-4.4.2-Dinamic-Lib-ReconTest%2020160530-113403.ods) y [Static Library](https://github.com/javierbrk/reconocedordebilletes/blob/staticCVlibs/ReconTest/results/Core-4.4.2-staticLib-NODebug-ReconTest%2020160530-151559.ods)
