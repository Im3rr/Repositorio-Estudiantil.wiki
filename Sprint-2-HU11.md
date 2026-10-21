Caso A: Intercambio de Apuntadores
ESTADO INICIAL:
[ Direccion: 0x100 ]            [ Direccion: 0x200 ]
+--------------------+          +--------------------+
|   jennie (Idol)    |          |    rose (Idol)     |
| Popularidad: 50    |          | Popularidad: 45    |
| Energia: 100       |          | Energia: 100       |
+--------------------+          +--------------------+
         ^                               ^
         |                               |
    (0x100)                         (0x200)
+--------------------+          +--------------------+
|    turno (pTR)     |          |     otra (PTR)     |
+--------------------+          +--------------------+


DESPUÉS DEL INTERCAMBIO (aux = turno; turno = otra; otra = aux;):
[ Direccion: 0x100 ]            [ Direccion: 0x200 ]
+--------------------+          +--------------------+
|   jennie (Idol)    |          |    rose (Idol)     |
| Popularidad: 50    |          | Popularidad: 45    |
| Energia: 100       |          | Energia: 100       |
+--------------------+          +--------------------+
         ^                               ^
          \                             /
           \                           /
            \                         /
    (0x100)  \                       /  (0x200)
+--------------------+          +--------------------+
|     otra (PTR)     |          |    turno (PTR)     |
+--------------------+          +--------------------+

En este enfoque NO se mueven ni se copian las integrantes en memoria. Únicamente cambian las direcciones a las que apuntan las variables turno y otra.

Caso B: Intercambio de Structs:
ESTADO INICIAL:
  jennie (0x100): {"jennie", 50, 100...}  <--- apuntado por turno
  rose   (0x200): {"rose",   45, 100...}  <--- apuntado por otra

DESPUÉS DEL INTERCAMBIO DE STRUCTS:
  jennie (0x100): {"rose",   45, 100...}  <--- turno sigue apuntando a 0x100
  rose   (0x200): {"jennie", 50, 100...}  <--- otra sigue apuntando a 0x200


¿Qué se copia en cada caso?   Por Apuntador: Solo se copia una dirección de memoria (habitualmente de 8 bytes en sistemas de 64 bits). Es una operación instantánea y ligera.   Por Struct Completo: Se copian todos y cada uno de los atributos de la estructura (los 30 bytes del arreglo nombre, los enteros de popularidad, energia, fans y el apuntador cancion).
¿Qué cambia en jennie y rose?   Al intercambiar apuntadores: Las variables jennie y rose se quedan intactas en sus mismas direcciones de memoria (0x100 y 0x200). Solo reasignamos qué dirección guarda turno y cuál guarda otra. 
Al intercambiar structs: La dirección 0x100 pasa a contener los datos de Rose y la dirección 0x200 los datos de Jennie, lo cual es ineficiente y puede romper referencias si otras partes del programa apuntaban directamente a la ubicación original de una de ellas.
¿Por qué usamos intercambio de apuntadores en el algoritmo por turnos (HU-10)?
Porque es más eficiente computacionalmente y respeta la identidad de cada objeto en memoria sin duplicar ni sobrescribir información innecesariamente. 