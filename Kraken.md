# Pros
* Los escenarios funcionales son fáciles y cortos de escribir, y la reutilización de funciones (como hacer un login) son muy fáciles de volver a llamar.
* Con base en el punto anterior, después de hacer unos escenarios y test de una aplicación, la velocidad con lo que se puede llegar a escribir sube exponencialmente.
* Al utilizar Pop_Os! linux, una derivada de ubuntu linux, fue muy fácil su instalación y mas que todos sus requerimientos (Java, Android, Appium) 

# Contras
* Aunque no es difícil, es necesario aprender Gherkin, haciendo que la curva de aprendizaje se pronunciara algo 
* Aunque los escenarios funcionales son fáciles de reutilizar, son muy difíciles de extenderlos. Por ejemplo, tener un escenario que edite el nombre del perfil, pero se necesita editar nombre y descripción, hay tres opciones:
> 1. Crear un nuevo escenario para que edite nombre y descripción,
> 2. Crear un nuevo escenario que edite descripción,
> 3. Editar el escenario para que se pueda editar nombre y descripción.
> La opción 2 es la más completa, aunque eso quiere decir que se debe de hacer dos escenarios para cumplir el escenario.