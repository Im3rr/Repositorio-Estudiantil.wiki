# **Sprint 2**
### _**Backlog del Sprint 2**_
HU-04 (Cruza de especímenes): Como científico, quiero combinar características de dos criaturas existentes para generar un nuevo espécimen mutado, para probar combinaciones impredecibles.

HU-05 (Simulación de pruebas): Como científico, quiero simular pruebas de laboratorio con un nivel de dificultad configurable, para observar si la criatura sobrevive o falla según su rendimiento.

HU-06 (Algoritmo de puntuación): Como investigador, quiero calcular una puntuación de supervivencia para cada criatura según sus atributos, mutaciones, historial de victorias/derrotas, dificultad y estado de liberación, para determinar qué espécimen supera cada prueba.

### _**Funcionamiento del sprint 2**_
En este sprint se añade la lógica experimental y el criterio de evaluación del laboratorio:

Cruza dos criaturas distintas (a != b) mediante apuntadores para generar un espécimen mutante combinado e incrementar el contador de mutaciones de los padres y del hijo.

Registra automáticamente el evento de combinación en el historial de experimentos.

Evalúa a un espécimen activo frente a una dificultad (1 a 10) usando lab_puntuacion, compara el resultado contra meta = 20 + (dificultad * 2), actualiza victorias o derrotas y guarda el resultado en historial

### _**Diagrama de flujo**_

[Sprint 2 - Proyecto 2.pdf](https://github.com/user-attachments/files/35384169/Sprint.2.-.Proyecto.2.pdf)

### Kanban

<img width="914" height="470" alt="image" src="https://github.com/user-attachments/assets/72f24464-79fe-4cfb-bc8b-6b238a6cee8f" />
