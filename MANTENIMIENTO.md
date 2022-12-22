# Acciones perfectivas y correctivas detectadas
En la herramienta PMD, FindBugs y Checkstyle, se comprueban las mejoras que podemos realizar a nuestro proyecto una vez finalizado en cuanto a funcionalidad, para presentarle a nuestro cliente un correcto código.
Podemos clasificar estos fallos en:
- Correctivos: permiten localizar y eliminar defectos que en un futuro o incluso en la ejecución pudieran ir causando fallos.
- Perfectivos: mejorar o añadir funcionalidad debido a cambios en los requisitos de un producto software


- **CAMBIOS CORRECTIVOS**

1.Asignar los números mágicos (valores numéricos literales) a nuevas variables (tanto en la clase Principal como en la clase Triangulo), este cambio es respecto al coding

2. Respecto a withespace debemos corregir todo lo relacionado, ya que tanto en la clase Triangulo, como en la Principal, se generan errores debido a ello.

3. UnusedImports, en la clase Principal (Unused import java.util.InputMismatchException.)

4. RightCurly en la clase triangulo, respecto a los bloques.

5. Useless parentheses en la clase Triangulo.

6. Realizar un constructor en la clase Principal(HideUtilityClassConstructor), relacionado al aspecto de diseño. 


- **CAMBIOS PERFECTIVOS**
1. Añadir documentación a las clases del proyecto, este cambio es respecto a javadoc.

2. Reducir lineas a 80 caracteres **No se realizara**.

3. Renombrar la variable local cos_lado en todos los metodos de calcular los angulos utilizando pattern '^[a-z][a-zA-Z0-9]*$').


# 2. Análisis exploratorio del impacto de cada uno de los posibles cambios.

Tras reunirnos, decidimos que debíamos controlar y cambiar/corregir esos errores, ya que ayudarían a que nuestro código funcionara correctamente, coherencia de valores y sobre todo encontramos una gran importancia a la hora de javadoc, ya que proporcionaría al cliente, una aportación de gran utilidad a la hora de explorar el código, ya bien sea para futuras modificaciones o porque le interese cómo hemos fundamentado y plasmado sus requisitos.
Además, todo apunta, que tras realizar dichos cambios y mejoras, el rendimiento de nuestro programa, sin duda, mejorará.

# 3. Criterio de prioridad para determinar el orden en el que deben abordarse los cambios.

En el equipo llegamos a la conclusión de que, debíamos realizar los cambios correctivos con la más antelación posible respecto a los perfectivos, ya que éstos últimos, no influirían notáblemente en la funcionalidad del código, mientras que los otros, sí.


# 4.  Asignación a cada desarrollador de las tareas que suponen los cambios previstos

El grupo cuenta con dos desarrolladores:
- Yolanda Ayuso Agúndez.
- Raúl González Velázquez.

La asiganción de las tareas, queda refeljada en los diferentes issues:

- Desarrrolador Yolanda

[mantenimiento 1](https://github.com/yolandaayuso/ISO2-2022-B05-2/issues/1)

[mantenimiento 2](https://github.com/yolandaayuso/ISO2-2022-B05-2/issues/2)

[mantenimiento 3](https://github.com/yolandaayuso/ISO2-2022-B05-2/issues/3)

[mantenimiento 4](https://github.com/yolandaayuso/ISO2-2022-B05-2/issues/4)

- Desarrrolador Raúl

[mantenimiento 5](https://github.com/yolandaayuso/ISO2-2022-B05-2/issues/5)

[mantenimiento 6](https://github.com/yolandaayuso/ISO2-2022-B05-2/issues/6)

[mantenimiento 7](https://github.com/yolandaayuso/ISO2-2022-B05-2/issues/7)

[mantenimiento 8](https://github.com/yolandaayuso/ISO2-2022-B05-2/issues/8)


# 6. Plan de mantenimiento
Tras finalizar la fase de testing, emprendemos el plan de mantenimiento, para así dar por finalizado nuestro proyecto.
Tras comprobar los desarrolladores los cambios que debían hacer, decidieron que dichos cambios, se harían en el menor tiempo posible (1 día máximo), debido a su poca complejidad y carga.
Aunque si supondrá una adicción de horas al plan del proyecto.
Durante el desarrollo del plan, los miembros del equipo, irán realizando commits con los cambios correspondientes por la persona encarga de realizar ese issue.
Es muy importante respetar el orden de las issues, y realizarlas de forma secuencial para evitar conflictos.
Por último, se acuerda realizar una rama para cada implementación de las correcciones.

# 7. Aprobación del plan de mantenimiento.

Según lo debatido por los dos integrantes, el plan comienza el 21/12/2022 y finaliza el 22/12/2022, si no se encuentra ningún imprevisto durante el desarrollo del mismo.


# 8. Valoración del resultado de los cambios
## ANTES DEL CAMBIO

- Se puede observar como encontramos diferentes errores generados, entre ellos, los que se mencionan que van a ser mejorados.

![image](https://user-images.githubusercontent.com/114437997/209026032-591edf70-c122-4c9f-9280-c806b13d230b.png)
![image](https://user-images.githubusercontent.com/114437997/209026071-ac3bc2a6-034c-4b21-bea9-739c891a72cf.png)
![image](https://user-images.githubusercontent.com/114437997/209026106-8c9b25d6-8e57-432e-bab5-92b19964adb2.png)
![image](https://user-images.githubusercontent.com/114437997/209026132-63c6143e-2ebc-4b17-96be-f8d059e4c08c.png)
![image](https://user-images.githubusercontent.com/114437997/209026148-1cd03380-c363-447b-b13f-f38b88cdfad8.png)
![image](https://user-images.githubusercontent.com/114437997/209026164-5b8b6e33-a404-431d-8543-5c2cde0beac4.png)
![image](https://user-images.githubusercontent.com/114437997/209026190-915cc2a8-2cc0-4ba0-89fd-fec226e3c41f.png)
![image](https://user-images.githubusercontent.com/114437997/209026233-01f12831-f477-43a5-a48e-28cb9064ddb5.png)
![image](https://user-images.githubusercontent.com/114437997/209026316-e851b5c6-c40c-4b4d-b62b-2b0a83aad3ad.png)
![image](https://user-images.githubusercontent.com/114437997/209026330-b6862376-69f4-47e7-90fa-f73b5d7ba519.png)
![image](https://user-images.githubusercontent.com/114437997/209026347-01a02d1f-e05a-4963-8ff6-b025e0298e70.png)
![image](https://user-images.githubusercontent.com/114437997/209026365-a57a8db0-1dde-4bb0-a005-cecc7c70f829.png)
![image](https://user-images.githubusercontent.com/114437997/209026388-96249e6e-69c3-47cf-91dd-8758f5027d92.png)
![image](https://user-images.githubusercontent.com/114437997/209026394-ddaedbae-7ca3-4809-b914-7a9ea6a58c0d.png)
![image](https://user-images.githubusercontent.com/114437997/209026411-17b1b98f-bb37-48f9-a62c-c90627eaea7b.png)


## DESPUÉS DE MEJORAR

- Se puede observar, que tras los cambios realizados, ese error si lo buscamos ya ha desaparecido.

  - issue1:

![image](https://user-images.githubusercontent.com/114437997/209100367-4b1e161a-51a1-4438-a949-b13f3198ae43.png)

  - issue2: 

![image](https://user-images.githubusercontent.com/114437997/209104898-b3f53947-03ac-47b9-a623-8e1d31f2eb4f.png) 

  - issue3:

![image](https://user-images.githubusercontent.com/114437997/209105833-d348a02a-c7c4-4118-b342-c54659979336.png) 

  - issue4:

![image](https://user-images.githubusercontent.com/114437997/209106746-5d0f125c-d9ff-460f-989e-20afed4e0d60.png) 

  - issue5:

![image](https://user-images.githubusercontent.com/72313586/209108451-3584f01a-e74f-425b-a1f7-42930b1c4461.png) 

  - issue6:

![image](https://user-images.githubusercontent.com/72313586/209111343-e23ba429-81a0-49d8-9964-31755ccdabf1.png) 

  - issue7:

![image](https://user-images.githubusercontent.com/72313586/209113162-ae1610e5-c251-4615-b4eb-e0d75652d8cc.png) 

  - issue8:

![image](https://user-images.githubusercontent.com/72313586/209113778-92082c8d-38aa-404e-8760-3081decfce1c.png) 
 



# 9. Realización de pull requests sobre la rama mantenimiento tras corregir los cambios.

A las 11.34 del día 22 de Diciembre de 2022, los desarrolladores se han reunido, para revisar si los cambios realizados en el código, tras corregir los errores, se han realizado correctamente.
Al comprobar que no ha habido ningún imprevisto, ni incoherencia, se ha decidido realizar los pull request de cada rama issue con la rama mantenimiento.
Por último, se ha realizado el pull request de la rama mantenimiento con la rama main.


# 10. Comparación estado inicial con estado final.

![image](https://user-images.githubusercontent.com/114437997/209118928-b18e2d7b-d1f8-4bbd-a77e-15a773bb3df3.png)

En la imagen se puede observar, que se ha conseguido solucionar los errores ocasionados que se proporcionaban en la pestaña PMD.

Respecto al checkstyle, también se han reducido notablemente el número de errores generados, ya que algunos de ellos no hemos considerado oportunos de corregir.

