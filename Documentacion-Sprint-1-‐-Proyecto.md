# Sprint 1
### Backlog del Sprint 1
HU-01 (Modelado y memoria): Como desarrollador, quiero definir al menos tres struct relacionados (Criatura, Experimento, Laboratorio) y administrar arreglos dinámicos con malloc, realloc y free (con apuntadores y validación de NULL), para almacenar especímenes de tamaño variable sin fugas de memoria.

HU-02 (Alta de criaturas): Como científico, quiero registrar una criatura con nombre, atributo, habilidad, debilidad, fuerza e ingenio, para iniciar el catálogo de especímenes.

HU-03 (Consulta y listado): Como científico, quiero listar las criaturas registradas y consultar sus datos mediante apuntadores, para revisar sus características actuales.

### Como funciona el sprint 1

Inicializa la estructura principal Laboratorio con capacidad inicial (cap_inicial = 2) y reserva memoria dinámica de forma segura.

Permite dar de alta monstruos defectuosos validando rangos numéricos (1 a 10) y ampliando el arreglo dinámicamente cuando se llena (realloc al doble de capacidad).

Permite consultar el estado ([ACTIVO] o [LIBERADO]), atributos, habilidades, debilidades y estadísticas de cada espécimen registrado.

Garantiza la liberación completa de memoria al finalizar mediante lab_destruir.

### Diagrama de flujo

[Sprint 1- Proyecto.pdf](https://github.com/user-attachments/files/35383737/Sprint.1-.Proyecto.pdf)

### Kanban

<img width="920" height="478" alt="image" src="https://github.com/user-attachments/assets/e8968680-d46d-4f78-b8ba-c81e6357ddd7" />
