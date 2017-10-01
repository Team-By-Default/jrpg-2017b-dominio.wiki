Welcome to the jrpg-2017b-dominio wiki!

# Asignar puntos de Skills:

## Acá voy a definir el diagrama de metodos para la asignación de puntos. Tambien voy a dejar en claro como debería quedar:

### _Dentro de la clase Personaje, tenemos varios metodos que se encargan de manejar el nivel y los puntos de experiencia:_

cargarTablaNivel: No nos afecta, pero noté que la progresión es lineal, una buena progresión de niveles suele ser logaritmica o NLogaritmica.

SubirDeNivel(): Ademas de subir de nivel, cosa que no nos importa como hace, luego de terminar de subir de nivel, utiliza el metodo modificarAtributos. No creo que valla acá. De todas formas eso es pregunta para el profe supongo.

AsignarPuntosSkills(int STR, int DEX, int INT): Por cada Skill lo que hace el codigo es verificar que no se pase del máximo.
En los tres casos, si pasa, el suma el valor(STR,INT, o DEX) a su correspondiente en el objeto. En el caso de fuerza, lo hace con una funcion de MadreDeTodo, que hace lo mismo.
Al final, llama a modificarAtributos.

ModificarAtributos: El ataque y la magia son igual a calcularPuntosDeAtaque y calcularPuntosDeMagia respectivamente.
La defensa no utiliza su atributo, sino que llama a un metodo, al cual le pasa la destreza, aumentarDefensa(destreza).
Esta ultima ejecución es extraña ya que existe un metodo llamado calcularPuntosDestreza que no se utiliza(cuando es bastante evidente que destreza y defensa aca son sinonimos).

calcularPuntosDeAtaque: devuelve la Fuerza actual multiplicada por una constante. Funciona bien aplicada en caulquier momento que se cambie la fuerza.

calcularPuntosDeMagia: Lo mismo que la anterior, pero con la inteligencia.

(MadreDeTodo)aumentarDefensa: a la defensa le suma la defensa actual mas el bonus. Esto es un error, ya que cada vez que actualice la destreza(incluso aunque la haya bajado y vuelto a subir), ésta subirá. Preguntar al profe pero recomiendo que se aplique una logica similar a la de ataque y magia.

De acá podemos sacar varias cosas: 
-En ningun lugar se guardan los puntos de Skills, anotado en Issues.
-La defensa, por culpa del mal diseño, aumenta desproporcionalmente. Siendo que la defensa se resta directamente del ataque enemigo, esto causa peleas sin daño.
-Los atributos se modifican en dos lugares. Dado que dependen de las Skills, lo logico es que se modifiquen tras ajustar estas. Ademas, quitar el error de Defensa para eviar abuso.