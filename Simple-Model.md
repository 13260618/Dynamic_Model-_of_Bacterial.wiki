# **El modelo SIR**
\justifying
Las ecuaciones diferenciales son una herramienta indispensable en la modelación de fenómenos y procesos biológicos, químicos y físicos. La modelación matemática nos permite establecer relaciones entre dichos fenómenos o procesos biológicos mediante variables y parámetros para poder estudiar sistemas complejos. En este caso nuestro interés de estudio serán los modelos epidemiológicos de las plagas en plantas. Pliego E. (2011)


El modelo es uno de los modelos compartimentales más simples, y muchos modelos son derivados de esta forma básica. El modelo consta de tres compartimentos:

* **S** : El número de individuos susceptibles. Cuando un individuo susceptible y uno infeccioso entran en "contacto infeccioso", el individuo susceptible contrae la enfermedad y pasa al compartimento infeccioso.

* **I** : El número de individuos infecciosos. Estos son individuos que han sido infectados y son capaces de infectar a individuos susceptibles.

* **R** : Para el número de personas removidas (e inmunes) o fallecidas. Se trata de personas que han sido infectadas y se han recuperado de la enfermedad y han entrado en el compartimento extraído o han muerto. Se supone que el número de muertes es despreciable con respecto a la población total. Este compartimento también puede denominarse " recuperado " o " resistente ".


## Ecuaciones diferenciales ordinarias del modelo

Como la población total _N(t)_ se dividió en Susceptible, Infecciosos y Recuperados, tenemos que _N(t)  _= _S(t) + I(t)  + R(t)_ .
El siguiente sistema de ecuaciones al cual se le conoce como modelo clásico de Kermack McKendrick.
                     
 ![image](https://user-images.githubusercontent.com/111941844/197264152-4d57b642-ccfb-484f-9b8f-1747c3ad1a39.png)

donde, $\beta$ y $\gamma$ son constantes positivas, que representan la tasa de interacción de susceptibles e infecciosos y la tasa de individuos recuperados de la infección.




![image](https://user-images.githubusercontent.com/111941844/197260680-b61fc038-43fe-42bb-92df-07a8d0cb2943.png)
