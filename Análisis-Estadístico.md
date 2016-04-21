# Pruebas
Se construyo una base de pruebas con imágenes de billetes de distintas denominaciones, en total son 132 imagenes (11 por cada denominación). el proyecto de test se encuentra como un proyecto de JUnit en la carpeta de ReconTest del Repositorio. Una vez corrido este conjunto de pruebas los resultados fueron analizados estadísticamente recolectando los resultados obtenidos y esperados, para construir las matrices de confusión para cada billete. A continuación mostraremos estos resultados

## Resultados
A continuación describiremos las tablas de confusión para cada billete. La _**Sensibilidad**_ de la aplicación bajo este set de pruebas es la capacidad de detectar un billete específico cuando en la imagen se encuentra dicho billete. La _**Especificidad**_ es la capacidad de la aplicación de no detectar un billete específico cuando en la imagen no se encuentra dicho billete. 
***
<table>
<tr>
  <td><strong>2 Pesos</strong></td>
  <td><strong>Imagen con billete esperado</strong></td>
  <td><strong>Imagen sin billete esperado</strong></td>
</tr>
 
<tr>
  <td>Encontró el billete</td>
  <td>8</td>
  <td>2</td>
</tr>
 
<tr>
  <td>No encontró el billete</td>
  <td>14</td>
  <td>108</td>
</tr>
</table> 

**Sensibilidad = 36,36**

**Especificidad = 98,18**
***
<table>
<tr>
  <td><strong>5 Pesos</strong></td>
  <td><strong>Imagen con billete esperado</strong></td>
  <td><strong>Imagen sin billete esperado</strong></td>
</tr>
 
<tr>
  <td>Encontró el billete</td>
  <td>12</td>
  <td>0</td>
</tr>
 
<tr>
  <td>No encontró el billete</td>
  <td>10</td>
  <td>110</td>
</tr>
</table> 

**Sensibilidad = 54,55**

**Especificidad = 100,00**
***
<table>
<tr>
  <td><strong>10 Pesos</strong></td>
  <td><strong>Imagen con billete esperado</strong></td>
  <td><strong>Imagen sin billete esperado</strong></td>
</tr>
 
<tr>
  <td>Encontró el billete</td>
  <td>11</td>
  <td>2</td>
</tr>
 
<tr>
  <td>No encontró el billete</td>
  <td>11</td>
  <td>108</td>
</tr>
</table> 

**Sensibilidad = 50,00**

**Especificidad = 98,18**
***
<table>
<tr>
  <td><strong>20 Pesos</strong></td>
  <td><strong>Imagen con billete esperado</strong></td>
  <td><strong>Imagen sin billete esperado</strong></td>
</tr>
 
<tr>
  <td>Encontró el billete</td>
  <td>17</td>
  <td>0</td>
</tr>
 
<tr>
  <td>No encontró el billete</td>
  <td>4</td>
  <td>111</td>
</tr>
</table> 

**Sensibilidad = 80,95**

**Especificidad = 100,00**
***
<table>
<tr>
  <td><strong>50 Pesos</strong></td>
  <td><strong>Imagen con billete esperado</strong></td>
  <td><strong>Imagen sin billete esperado</strong></td>
</tr>
 
<tr>
  <td>Encontró el billete</td>
  <td>18</td>
  <td>1</td>
</tr>
 
<tr>
  <td>No encontró el billete</td>
  <td>4</td>
  <td>109</td>
</tr>
</table> 

**Sensibilidad = 81,82**

**Especificidad = 99,09**
***
<table>
<tr>
  <td><strong>100 Pesos</strong></td>
  <td><strong>Imagen con billete esperado</strong></td>
  <td><strong>Imagen sin billete esperado</strong></td>
</tr>
 
<tr>
  <td>Encontró el billete</td>
  <td>18</td>
  <td>0</td>
</tr>
 
<tr>
  <td>No encontró el billete</td>
  <td>4</td>
  <td>110</td>
</tr>
</table> 

**Sensibilidad = 81,82**

**Especificidad = 100,0**
***
Para poder tener una valoración general de la aplicación se procedio a sumar todos estos resultados parciales generando la siguiente tabla para todos los billetes:

***
<table>
<tr>
  <td><strong>General</strong></td>
  <td><strong>Imagen con billete </strong></td>
  <td><strong>Imagen sin billete </strong></td>
</tr>
 
<tr>
  <td>Encontró billete</td>
  <td>84</td>
  <td>47</td>
</tr>
 
<tr>
  <td>No encontró billete</td>
  <td>5</td>
  <td>656</td>
</tr>
</table> 

**Sensibilidad = 64,12**

**Especificidad = 99,24**
***

## Conclusiones

Con este análisis estadístico observamos que cumplimos con el objetivo de que la aplicación tenga un nivel mayor al 90% de Especificidad esto implica un bajo número de falsos positivos; que es decir que hay un billete de cierta denominación cuando en la realidad no lo hay. Por otro lado no hemos alcanzado el nivel de Sensibilidad planteado del 90%, solo alcanzamos al 64,12% esto se debe a que los templetes utilizados para los billetes de 2, 5 y 10 pesos no son los mejores y deberíamos buscar otros que mejoren estos resultados obtenidos. Mejorando estos templates obtendremos un nivel de sensibilidad mayor que nos permita acercarnos al nivel deseado.      

 
        