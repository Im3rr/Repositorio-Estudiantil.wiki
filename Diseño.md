Práctica 1:** Análisis de Registros de Ataques  
Materia:** Introducción a la Ingeniería de Software  

---

## 1. Entradas y Salidas del Sistema

### Entradas
- **Arreglos unidimensionales paralelos:**
  - `equipos_log[]`: Identificadores numéricos de equipos (`0` para PC-01, `1` para PC-02, `2` para PC-03, `3` para PC-04).
  - `eventos_log[]`: Códigos numéricos de eventos ocurridos en orden cronológico:
    - `0`: Acceso correcto
    - `1`: Contraseña incorrecta
    - `2`: Usuario inexistente
    - `3`: Acceso bloqueado

### Estructura de Procesamiento Intermedio
- **Matriz de frecuencia (4x4):** Arreglo bidimensional `matriz[EQUIPOS][TIPOS_EVENTO]` donde las filas representan equipos y las columnas el acumulado de cada tipo de evento.

### Salidas
1. **Log cronológico:** Impresión tabular de los eventos tal como fueron registrados.
2. **Matriz de contingencia:** Resumen de eventos por equipo con total por fila.
3. **Reporte de detección:** Clasificación de cada equipo (`NORMAL` o `SOSPECHOSO`) con el número de intentos fallidos causales.

---

## 2. Regla de Detección y Justificación de $X$

- **Criterio:** Un equipo se marca como sospechoso si acumula más de $X$ intentos sumados de **contraseña incorrecta** y **usuario inexistente**.
- **Valor por defecto:** $X = 3$.
- **Justificación:** Se utiliza la condición estricta `totalFallos > 3`. Esto permite hasta 3 equivocaciones fortuitas del usuario sin alertar a los administradores, pero 4 o más intentos fallidos denotan un posible patrón de ataque por fuerza bruta.

---

## 3. Diagrama de Flujo del Proceso

```mermaid
flowchart TD
    A([Inicio]) --> B[Inicializar arreglos: equipos, eventos y matriz en 0]
    B --> C[Imprimir Registro Cronológico - Logs]
    C --> D[Iniciar recorrido de arreglos: i = 0]
    
    D --> E{¿i < totalLogs?}
    E -- Sí --> F["Obtener idEquipo = *(ptrEq + i) y tipoEvento = *(ptrEv + i)"]
    F --> G{¿idEquipo válido y<br/>validarTipo tipoEvento == 1?}
    
    G -- Sí --> H["Calcular dirección con puntero y llamar a<br/>sumarUno(&matriz[idEquipo][tipoEvento])"]
    H --> I[i = i + 1]
    G -- No --> I
    I --> E
    
    E -- No --> J[Imprimir Matriz Resumen de Frecuencias con Totales]
    J --> K[Iniciar evaluación de seguridad: equipo = 0]
    
    K --> L{¿equipo < NUM_EQUIPOS?}
    L -- Sí --> M["totalFallos = matriz[equipo][PassIncorr] + matriz[equipo][UsrInexist]"]
    M --> N{¿totalFallos > X?}
    
    N -- Sí --> O["Clasificar y mostrar: SOSPECHOSO"]
    N -- No --> P["Clasificar y mostrar: NORMAL"]
    
    O --> Q[equipo = equipo + 1]
    P --> Q
    Q --> L
    
    L -- No --> R([Fin del Programa])