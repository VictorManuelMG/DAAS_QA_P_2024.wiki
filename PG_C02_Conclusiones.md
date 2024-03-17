## Conclusiones SonarQube
SonarQube es una herramienta de análisis potente comparado a otras herramientas con el mismo objetivo, se permite configurar distintos parámetros de análisis para analizar el proyecto objetivo a mayores la creación de reglas personalizadas para la medición del análisis.

La generación de Issues por la propia herramienta señalando el tipo de problema, a que se debe, en que lugar se encuentra este problema, etc..

Incluye una sencilla interfaz grafica para poder comparar distintas métricas disponibles que ofrece la herramienta para facilitar el seguimiento de la evolución del proyecto a lo largo del tiempo, facilitando el uso por parte del usuario.

También incluye badges para integrar en los distintos repositorios compatibles con la herramienta e integración de analizadores externos. 

Por último, recalcar que es una herramienta la cual soporta 33 lenguajes de programación y se integra con 7 repositorios distintos.

## Conclusiones Codebeat
Para poder realizar una medición de esta herramienta no ha sido suficiente con utilizar la documentación oficial, ya que esta es poco exhaustiva. Añadir que, aunque es una herramienta gratuita hay opción de pago en la cual se permite utilizar repositorios privados.

Si bien Codebeat, tiene soporte para los lenguajes un total de 9 lenguajes (i.e.: Swift, Objective-C, Go, Ruby, Python, Java, Kotlin, JavaScript, TypeScript y Elixir), no todos admiten el cálculo de "test coverage". Esta medida se limita solamente a tres lenguajes: Rudy, JavaScript y Golang. Además, permite la importación de proyectos de Github, BitBucket y Gitlab.

Cabe destacar, que mira la complejidad del código clasificándola en 4 tipos (crítica, warnings, errores, info).También comprueba si hay código duplicado y la seguridad de este.
Como parte fundamental, está la tabla que realiza con las distintas clases donde las ordena de menor a mayor en función del rating que tienen. Muestra el lenguaje en el que están programadas, la complejidad, el número de issues de código y si este está duplicado. De tal manera que en un vistazo tenemos una idea general de cuáles son las clases en las que más tenemos que centrarnos.


## Conclusiones Codacy  
Codacy es una herramienta de corrección de código muy versátil, capaz de corregir código en 49 lenguajes y conectarse a 4 repositorios de gestion de proyectos distintos. Ofrecido exclusivamente como servicio en la nube, Codacy facilita a los equipos de desarrollo el acceso a sus funcionalidades sin la necesidad de una infraestructura dedicada.  
  
También, codacy es capaz de configurar reglas, issues y heurísticas de calidad, lo que mejora significativamente la flexibilidad y la aplicabilidad a proyectos específicos. Esto también permite que pueda tener las 8 características de la ISO/IEC 25000, ya que te permite incluirlas tu mismo.  
    
A pesar de todo esto, codacy también presenta una serie de limitaciones, con solo 5 cinco métricas con las que puede medir la calidad del código ,su capacidad para ofrecer una evaluación exhaustiva del código podría ser insuficiente para algunos proyectos complejos. Además la falta de exportación de resultados y una licencia close source representan desafíos para aquellos que buscan una mayor transparencia y adaptabilidad en sus herramientas de análisis de código. Aunque Codacy proporciona cuatro indicadores gráficos para una interpretación visual clara de la calidad del código, estas limitaciones pueden afectar su utilidad para algunos usuarios.  
 En definitiva, Codacy es una herramienta útil para la mejora de la calidad del código, aunque con espacio para mejorar en aspectos de reportes y claridad de licenciamiento.
  

## Conclusiones Code Climate
Code Climate es una herramienta enfocada en la calidad y mantenibilidad del código, soportando 11 lenguajes de programación. Su funcionamiento exclusivo en la nube favorece la accesibilidad y la simplicidad para los equipos de desarrollo pero es una limitación en caso de no querer depender de un servicio y querer tenerlo en nuestro ordenador

La integración limitada con un solo tipo de repositorio de gestión de proyectos restringe la flexibilidad para equipos que utilizan múltiples plataformas. Cuenta con 7 métricas de código que se pueden quedar un poco escasas si la comparamos con las otras herramientas, aun así nos ofrecen un análisis significativo del código.

Permite una personalización profunda a través de la configuración de reglas, issues y heurísticas de calidad, lo cual es fundamental para adaptar la herramienta a las necesidades específicas de cada proyecto. Sin embargo, la ausencia de capacidad para exportar resultados y su naturaleza no open source pueden limitar su utilidad para ciertos usuarios que buscan mayor transparencia y flexibilidad.

Code climate se enfoca principalmente en las características de eficiencia, mantenibilidad y seguridad del codigo recogidas en ISO/IEC 25000, sin embargo, las otras 5 las deja mas de lado.

En resumen, Code Climate es una solución robusta para la mejora continua de la calidad del código, diseñada para equipos que valoran la simplicidad, la eficiencia y la integración fluida en entornos de desarrollo basados en la nube.


## Conclusión de general 
Una vez realizado el proceso de caracterización de las distintas herramientas, hemos observado como a pesar de que todas las herramientas son útiles a la hora de realizar un análisis sobre un proyecto dentro de un repositorio no todas cubren igual de bien las distintas métricas.

De entre las cuatro herramientas hemos concluido que SonarQube es la que ofrece una mayor gama de servicios a comparación al resto de herramientas. Pese a no ser la que más lenguajes de programación tiene integrados es la que ofrece una mayor integración con repositorios de gestión de proyectos. Una de las ventajas que ofrece esta herramienta es que es accesible tanto desde oncloud como desde el ordenador. 
Desde el punto de vista de la parte visual, es la que más indicadores gráficos tiene, y la única que permite la exportación.

Por todo ello, pensamos que es la que mayor adaptabilidad tiene, y que por lo tanto puede ser usada en un mayor número de diferentes proyectos. Por otra parte, también es la que más recursos visuales ofrece, ayudando todo ello a mejorar la comprensión de las medidas obtenidas.