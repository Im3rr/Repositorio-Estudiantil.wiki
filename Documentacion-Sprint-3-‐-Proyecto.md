### **Sprint 3**
### _**Backlog del Sprint 3**_
HU-07 (Historial de eventos): Como científico, quiero registrar mutaciones, pruebas y especímenes liberados en la bitácora del laboratorio y consultarla, para mantener trazabilidad de la actividad.

HU-08 (Persistencia entre sesiones): Como científico, quiero cargar el laboratorio desde laboratorio.txt al iniciar y guardar los cambios al salir, para conservar criaturas e historial entre ejecuciones.

HU-09 (Control de liberación, validación y limpieza): Como responsable de calidad, quiero impedir liberar dos veces a un mismo espécimen, manejar entradas o selecciones inválidas y liberar toda la memoria asignada al cerrar, para mantener la consistencia del programa.

### _**Funcionamiento de sprint 3**_

En este sprint se consolida la trazabilidad, el almacenamiento en disco y el ciclo de vida completo de la aplicación:

Carga automáticamente los datos guardados en laboratorio.txt al arrancar el programa, reconstruyendo criaturas y experimentos en memoria dinámica.

Permite marcar a un espécimen como liberado (liberado = 1) y dejar constancia en el historial (Liberacion).

Muestra el historial completo de experimentos realizados durante la sesión o recuperados del archivo.

Al elegir salir (0), guarda el estado actualizado en laboratorio.txt y libera toda la memoria dinámica antes de terminar.

### _**Diagrama de flujo**_
[Sprint 3 - Proyecto.pdf](https://github.com/user-attachments/files/35384888/Sprint.3.-.Proyecto.pdf)

### kanban
<img width="917" height="458" alt="image" src="https://github.com/user-attachments/assets/dfbafb78-b3a8-4968-a17c-26791556c6a0" />


