* **[Hogar](Home)**

* **Practica 1**
  * 1. [Diagrama de flujo](Diagrama-de-flujo)
  * 2. [Diseño](Diseno)
  * 3. [Pruebas](Pruebas)
  * 4. [PSPO](PSPO)

* **Proyecto K-pop**
  * **Sprint 1 - Manager Kpop**
    * --- Contenido ---
    * 1. [Sprint BackLog](Sprint-1-BackLog)
    * 2. [Diagrama de flujo](Sprint-1-Diagrama-de-flujo)
    * 3. [Sprint Review](Sprint-1-Review)
    * 4. [Evidencias de terminal](Sprint-1-Evidencias)

  * **Sprint 2 - Grupo Kpop**
    * --- Contenido ---
    * 1. [Sprint Backlog](Sprint-2-Backlog)
    * 2. [Diagrama de flujo](Sprint-2-Diagrama-de-flujo)
    * 3. [Explicación de HU-11 y diagrama de cajas](Sprint-2-HU11)
    * 4. [Sprint Review](Sprint-2-Review)
    * 5. [Demostración de la terminal](Sprint-2-Demostracion)

  * **Sprint 3 - Manager Kpop**

  * **Sprint 4 - Manager Kpop**

[PSP_0_Registro_de_tiempos.docx](https://github.com/user-attachments/files/34302666/PSP_0_Registro_de_tiempos.docx)
[PSP_1_Estimacion_Manager_Grupo_Musical(3).docx](https://github.com/user-attachments/files/34302672/PSP_1_Estimacion_Manager_Grupo_Musical.3.docx)
[Codigo comppleto.txt](https://github.com/user-attachments/files/34302675/Codigo.comppleto.txt)


* ****PRACTICA 3****.

* Sprint 1
Backlog del Sprint 1
HU-01 (Modelado y memoria): Como desarrollador, quiero definir al menos tres struct relacionados (Criatura, Experimento, Laboratorio) y administrar arreglos dinámicos con malloc, realloc y free (con apuntadores y validación de NULL), para almacenar especímenes de tamaño variable sin fugas de memoria.

HU-02 (Alta de criaturas): Como científico, quiero registrar una criatura con nombre, atributo, habilidad, debilidad, fuerza e ingenio, para iniciar el catálogo de especímenes.

HU-03 (Consulta y listado): Como científico, quiero listar las criaturas registradas y consultar sus datos mediante apuntadores, para revisar sus características actuales.

Como funciona el sprint 1
Inicializa la estructura principal Laboratorio con capacidad inicial (cap_inicial = 2) y reserva memoria dinámica de forma segura.

Permite dar de alta monstruos defectuosos validando rangos numéricos (1 a 10) y ampliando el arreglo dinámicamente cuando se llena (realloc al doble de capacidad).

Permite consultar el estado ([ACTIVO] o [LIBERADO]), atributos, habilidades, debilidades y estadísticas de cada espécimen registrado.

Garantiza la liberación completa de memoria al finalizar mediante lab_destruir.

* ***DIAGRAMA DE FLUJO SPRINT 1***

[Sprint.1-.Proyecto.pdf](https://github.com/user-attachments/files/35387842/Sprint.1-.Proyecto.pdf)

* ***SPRINT 2***
Backlog del Sprint 2
HU-04 (Cruza de especímenes): Como científico, quiero combinar características de dos criaturas existentes para generar un nuevo espécimen mutado, para probar combinaciones impredecibles.

HU-05 (Simulación de pruebas): Como científico, quiero simular pruebas de laboratorio con un nivel de dificultad configurable, para observar si la criatura sobrevive o falla según su rendimiento.

HU-06 (Algoritmo de puntuación): Como investigador, quiero calcular una puntuación de supervivencia para cada criatura según sus atributos, mutaciones, historial de victorias/derrotas, dificultad y estado de liberación, para determinar qué espécimen supera cada prueba.

Funcionamiento del sprint 2
En este sprint se añade la lógica experimental y el criterio de evaluación del laboratorio:

Cruza dos criaturas distintas (a != b) mediante apuntadores para generar un espécimen mutante combinado e incrementar el contador de mutaciones de los padres y del hijo.

Registre automáticamente el evento de combinación en el historial de experimentos.

Evalúa a un espécimen activo frente a una dificultad (1 a 10) usando lab_puntuacion, compara el resultado contra meta = 20 + (dificultad * 2), actualiza victorias o derrotas y guarda el resultado en historial

* ***DIAGRAMA DE FLUJO SPRINT 2***

[Sprint.2.-.Proyecto.2.pdf](https://github.com/user-attachments/files/35388108/Sprint.2.-.Proyecto.2.pdf)

* ***SPRINT 3***
Backlog del Sprint 3
HU-07 (Historial de eventos): Como científico, quiero registrar mutaciones, pruebas y especímenes liberados en la bitácora del laboratorio y consultarla, para mantener la trazabilidad de la actividad.

HU-08 (Persistencia entre sesiones): Como científico, quiero cargar el laboratorio desde laboratorio.txt al iniciar y guardar los cambios al salir, para conservar criaturas e historial entre ejecuciones.

HU-09 (Control de liberación, validación y limpieza): Como responsable de calidad, quiero impedir liberar dos veces a un mismo espécimen, manejar entradas o selecciones inválidas y liberar toda la memoria asignada al cerrar, para mantener la consistencia del programa.

Funcionamiento de sprint 3
En este sprint se consolida la trazabilidad, el almacenamiento en disco y el ciclo de vida completo de la aplicación:

Carga automáticamente los datos guardados en laboratorio.txt al arrancar el programa, reconstruyendo criaturas y experimentos en memoria dinámica.

Permite marcar un espécimen como liberado (liberado = 1) y dejar constancia en el historial (Liberación).

Muestra el historial completo de experimentos realizados durante la sesión o recuperados del archivo.

Al elegir salir (0), guarda el estado actualizado en laboratorio.txt y libera toda la memoria dinámica antes de terminar.

* ***DIAGRAMA DE FLUJO SPRINT 3***

[Sprint.3.-.Proyecto.pdf](https://github.com/user-attachments/files/35388289/Sprint.3.-.Proyecto.pdf)

* ***PUEBAS DE TERMINAL***
<img width="1600" height="787" alt="proyecto 1" src="https://github.com/user-attachments/assets/2c5b8102-0d6d-4a3c-8158-2e648e4c8266" />

<img width="1567" height="925" alt="proyecto 2" src="https://github.com/user-attachments/assets/e7223a35-2073-49e8-ba8d-65054f043823" />

<img width="1367" height="677" alt="proyecto 3" src="https://github.com/user-attachments/assets/b83a130e-fbce-46d9-87f9-7dee54c0280d" />



