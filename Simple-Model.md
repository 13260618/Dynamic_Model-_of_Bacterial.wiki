# The SIR model
 
Differential equations are an indispensable tool in the modeling of biological, chemical and physical phenomena and processes. Mathematical modeling allows us to establish relationships between these biological phenomena or processes by means of variables and parameters in order to study complex systems. In this case our study interest will be the epidemiological models of plant pests. Pliego E. (2011)

The model is one of the simplest compartmental models, and many models are derived from this basic form. The model consists of three compartments:

* **S** : The number of susceptible individuals. When a susceptible and an infectious individual come into "infectious contact," the susceptible individual contracts the disease and moves into the infectious compartment.

* **I** : The number of infectious individuals. These are individuals that have been infected and are capable of infecting susceptible individuals.

* **R** : For the number of removed (and immune) or deceased individuals. These are individuals who have been infected and have recovered from the disease and have entered the removed compartment or have died. The number of deaths is assumed to be negligible with respect to the total population. This compartment may also be referred to as "recovered" or "resistant".


## Ordinary differential equations of the model

Since the total population _N(t)_ was divided into Susceptible, Infectious and Recovered, we have that _N(t) _= $S(t) + I(t) + R(t)$ .
The following system of equations is known as the classical Kermack McKendrick model.
                     
 ![image](https://user-images.githubusercontent.com/111941844/197264152-4d57b642-ccfb-484f-9b8f-1747c3ad1a39.png)

where, $\beta$ and $\gamma$ are positive constants, representing the interaction rate of susceptible and infectious and the rate of individuals recovered from infection.




![image](https://user-images.githubusercontent.com/111941844/197260680-b61fc038-43fe-42bb-92df-07a8d0cb2943.png)
