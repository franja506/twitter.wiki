Welcome to the twitter wiki!

# Arquitectura

# Assumptions
- Considero que a la hora de seguir a un usuario, este existe (Para no sobrecargar de validaciones el proyecto) 
- Para el ejemplo estoy utilizando una base PostgreSql debido a que ya tengo la estructura definida del los dominios. Otro punto es escalabilidad de la misma y como se comporta bajo grandes volumenes de datos.
 Otra opcion seria utilizar una base como DinamoDB. Datos a destacar: 
 - La posibilidad de escalar horizontalmente,
 - El sharding que podriamos tener en diferentes regiones para bajar la latencia de los llamados a la base.
 - El SLA que manejan es del 99.999%


