# ESTRUCTURAS CONDICIONALES
if
el if siempre va acompañado por la condición y después se cierra con dos puntos para entrar al cuerpo del if
`if x>10:`
`print(x,"es mayor que 10)`
siempre hay que tener en cuenta los niveles de identacion, pues tienen el fin de que podamos saber en qué parte del if nos encontramos.

# EJERCICIO
## crea un piedra, papel o tijera usando los condicionales. Puedes usar input:
> `print("piedra,papel o tijera")`
> `persona_1=input()`
> `print("piedra,papel o tijera")`
> `persona_2=input()`
> `if persona_1==persona_2:`
>     `print("hay empate")`
> `elif persona_1=="piedra" and persona_2=="tijera":`
>     `print("gana",persona_1)`
> `elif persona_1=="papel" and persona_2=="piedra":`
>     `print("gana", persona_1)`
> `elif persona_1=="tijera" and persona_2=="papel":`
>     `print("gana", persona_1)`
> `elif persona_2=="piedra" and persona_1=="tijera":`
>     `print("gana", persona_2)`
> `elif persona_2=="papel" and persona_1=="piedra":`
>     `print("gana", persona_2)`
> `elif persona_2=="tijera" and persona_1=="papel":`
>     `print("gana", persona_2)`
> `else:`
>     `print("complete la informacion para jugar")`

hay otra manera de hacerlo mas corto y es separar cada condicion por parentesis y añadir "or\"