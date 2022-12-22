# 1) Escribir, al menos el pseudocódigo correspondiente al método o a los métodos identificados

![image](https://user-images.githubusercontent.com/114437997/208504669-1eceee10-e07b-477c-be16-2a8acdfba530.png)

# 2) Identificar las variables que se deben tener en cuenta para probar el método de interés

- Lado 1: representa las dimensiones del lado 1.

- Lado 2: representa las dimensiones del lado 2.

- Lado 3: representa las dimensiones del lado 3.

![image](https://user-images.githubusercontent.com/114437997/208504826-3af29afa-37f8-47bf-ac93-d3d7222881c7.png)

1 Siendo infinito un número entero positivo que desee para definir al lado

# 3) Identificar los valores de pruebas para cada una de las variables anteriores usando las tres técnicas vistas en teoría, especificando para cada una cual es la que ha sido usada. 

Para tener un buen conjunto de pruebas, lo correcto es definir las particiones de equivalencia para las variables definidas en el apartado anterior. Estas particiones sirven para disminuir el número de casos de prueba. Además, tenemos que detallar los valores límites (seleccionan los valores situados en los límites de las clases de equivalencia) y esto da lugar a dos tipos de variante:

-variante ligera

-variante pesada

Las clases de equivalencia para nuestro ejercicio son los siguientes:

![image](https://user-images.githubusercontent.com/114437997/208505140-90bbbcee-d0de-480b-a4c7-abcdfb9eb112.png)



# 4) Calcular el número máximo posible de casos de pruebas que se podrían generar a partir de los valores de pruebas (combinatoria). 

El número de casos de pruebas que nos resulta en este programa es infinito. Ya que, el número de casos de prueba se corresponden a tantos como valores puedan tomar las variables, que en este caso son infinitos.
 Aunque fijándonos en las clases de equivalencia podríamos definirlo tal que:

![image](https://user-images.githubusercontent.com/114437997/208505834-bbcde40a-f5cf-406f-b322-44ee279316fe.png)

Por tanto, si tenemos 4 posibilidades por variable, podemos decir que tendríamos 5^3 = 125 casos de prueba.

# 5) Defina un conjunto de casos de pruebas para cumplir con each use (cada valor una vez).

En esta técnica todos los valores deben usarse al menos una vez. No tenemos que preocuparnos de la combinación. En este caso, el número máximo de casos de prueba se determina por la variable que más valores tome. En este caso, todos toman el mismo número de valores, por tanto, realizamos 5 casos de prueba.

![image](https://user-images.githubusercontent.com/114437997/208505991-59ce3abe-a3ca-47dc-b074-8810a6c776f9.png)


# 6) Defina conjuntos de pruebas para alcanzar cobertura pairwaise usando el algoritmo explicado en clase. Se pueden comprobar los resultados con el programa PICT2.

Tenemos en cuenta los valores de los puntos anteriores. Agrupamos las variables por pares con sus posibles valores y obtenemos el siguiente resultado:

![image](https://user-images.githubusercontent.com/72313586/209198561-48c7fed3-7aaa-4aaf-9b8b-d676b35d5c2a.png)

Para facilitar la compresión y el análisis de datos juntamos las tres tablas anteriores en una sola, obteniendo el siguiente resultado:

![image](https://user-images.githubusercontent.com/114437997/208506305-992dcfe6-82af-4378-8cd8-707a6f5d69b4.png)

Gracias a la utilización de la técnica pairwaise hemos reducido el número de casos de prueba de nuestro problema, quedando un total de 30, cubriendo todos los posibles pares.

![image](https://user-images.githubusercontent.com/114437997/208506411-7eacaf8d-1bae-4127-837a-c68a5848a65d.png)


# 7) Para los trozos de código que incluyan decisiones, proponga conjunto de casos de prueba para alcanzar cobertura de decisiones.
Para la cobertura de decisiones, tenemos que evaluar cada condición a true y false.

Encontramos 8 decisiones en nuestro código.

- PRIMERA DECISIÓN

![image](https://user-images.githubusercontent.com/114437997/208506599-a9cccb79-895a-4a59-b219-339ff6457dbc.png)


- SEGUNDA DECISIÓN

![image](https://user-images.githubusercontent.com/114437997/208506677-7ef71914-5a08-4530-9814-35df17620b7c.png)

- TERCERA DECISIÓN

![image](https://user-images.githubusercontent.com/114437997/208506727-bff8777d-472f-45b6-a1fd-8ca9c17be9fc.png)


- CUARTA DECISIÓN 

![image](https://user-images.githubusercontent.com/114437997/208506770-0d505d52-84a0-4fcc-abcb-80145a290175.png)


- QUINTA DECISIÓN

![image](https://user-images.githubusercontent.com/114437997/208506848-92fca33b-c197-4eb5-b870-715415aba1d9.png)


- SEXTA DECISIÓN

![image](https://user-images.githubusercontent.com/114437997/208506891-7487d13a-9b2d-40f6-b503-16c0fc055f4f.png)

- SÉPTIMA DECISIÓN

![image](https://user-images.githubusercontent.com/114437997/208506961-b999a73d-f585-4ba5-a499-064e99482ca7.png)


- OCTAVA DECISIÓN

![image](https://user-images.githubusercontent.com/114437997/208507006-74013e83-03b4-42d5-b289-bae687aed49c.png)


# 8) Para los trozos de código que incluyan decisiones, proponga conjunto de casos de prueba para alcanzar cobertura MC/DC. 
Se satisface cuando cada posible valor de una condición determina la salida de la decisión al menos una vez.

- PRIMERA DECISIÓN

![image](https://user-images.githubusercontent.com/114437997/208507063-b96c4f50-dd36-4f91-96b8-ba71fa9adc2b.png)

- SEGUNDA DECISIÓN

![image](https://user-images.githubusercontent.com/114437997/208507100-43c7a1d1-8862-46bc-acd6-042c3fbf32c1.png)


- TERCERA DECISIÓN

![image](https://user-images.githubusercontent.com/114437997/208507139-b0db9957-b732-44b5-a063-52485a78b105.png)


- CUARTA DECISIÓN

![image](https://user-images.githubusercontent.com/114437997/208507202-aceab429-0278-49a9-8171-62307e83b70b.png)


- QUINTA DECISIÓN

![image](https://user-images.githubusercontent.com/114437997/208507240-acf12459-05c4-4c5b-8730-03dca3184314.png)


- SEXTA DECISIÓN

![image](https://user-images.githubusercontent.com/114437997/208507285-b7855d57-9148-479b-aa0b-c446c4805747.png)


- SÉPTIMA DECISIÓN

![image](https://user-images.githubusercontent.com/114437997/208507326-2c60b194-9dc9-48d8-bf3e-dd688c7e35a5.png)


- OCTAVA DECISIÓN

![image](https://user-images.githubusercontent.com/114437997/208507359-ba73195a-e35e-405c-acf7-f43c7f975c5c.png)

# 9) Comente los resultados del número de los casos de pruebas conseguidos en los apartados 4, 5 y 6 ¿qué podría decirse algo de la cobertura alcanzada?


En el punto 4, hablábamos, inicialmente de que los casos de pruebas son infinitos. Sin embargo, fijándonos en las clases de equivalencia éramos capaces de reducir este número hasta 125 casos de pruebas. Aunque, visto así, pasar desde un número infinito a 125 parece una reducción más que considerable, incluso se podría pensar que es un número razonable, en la práctica es muy complejo realizar tantos casos de pruebas para un programa como el nuestro, ya que se trata de un programa simple, así pues imagina como aumentaría este número conforme vayamos aumentando la dificultad del programa.

Existen por tanto técnicas para realizar de forma óptima el testing de un proyecto, realizando únicamente los casos de pruebas estrictamente necesarios para que todos los requisitos del programa sean probados.

Para ello usamos dos técnicas diferentes, each use (punto 5), en el que realizaremos tantos casos de pruebas como el número de valores que tome la variable con el máximo número de valores.

Por otro lado, usamos la técnica pairwise (punto 6), en el que gracias a la utilización de esta técnica hemos pasado de tener que realizar 125 casos sólo 30 casos de pruebas quedando completamente probado todo el programa.

Así pues, podemos concluir que realizar muchos casos de pruebas no garantiza el éxito (funcionalmente hablando) del programa, y que estas técnicas nos permiten ser lo más óptimos posibles, reduciendo la cantidad de fallos con el menor esfuerzo posible.
