# Documento de Pruebas de Software

**Práctica 1:** Análisis de Registros de Ataques  
**Materia:** Introducción a la Ingeniería de Software  
**Entorno de ejecución:** GCC / Terminal en Windows  

---

## 1. Especificación de la Regla Evaluada

- **Criterio de sospecha:** Si un equipo acumula más de $X$ intentos fallidos sumados ($\text{Contraseña incorrecta} + \text{Usuario inexistente}$), se marca como **SOSPECHOSO**; de lo contrario, se clasifica como **NORMAL**.
- **Umbral utilizado:** $X = 3$ (comparación estricta $> 3$).

---

## 2. Matriz General de Casos de Prueba

| ID | Tipo de Caso | Equipo Evaluado | Intentos Fallidos Calculados | Resultado Esperado | Resultado Obtenido | Estatus |
| :-: | :--- | :-: | :-: | :-: | :-: | :-: |
| **CP-01** | Comportamiento normal | `PC-01` | 0 | NORMAL | NORMAL | Aprobado |
| **CP-02** | Supera el umbral ($> X$) | `PC-02` | 4 | SOSPECHOSO | SOSPECHOSO | Aprobado |
| **CP-03** | Caso límite ($= X$) | `PC-03` | 3 | NORMAL | NORMAL | Aprobado |

---

## 3. Detalle de Casos de Prueba

### Caso de Prueba 1: Comportamiento Normal
* **ID:** CP-01
* **Equipo analizado:** `PC-01` (ID `0`)
* **Datos de entrada registrados:**
  - Evento 1: Acceso correcto
  - Evento 5: Acceso correcto
  - Evento 13: Acceso correcto
* **Resultado esperado:** Clasificación **NORMAL** (0 fallos acumulados, no representa riesgo).
* **Resultado obtenido:** Clasificación **NORMAL**.
* **Observaciones:** El sistema procesó los 3 eventos exitosos sin incrementar los contadores de fallos, manteniendo al equipo fuera de sospecha.

---

### Caso de Prueba 2: Superación de Umbral (Ataque Detectado)
* **ID:** CP-02
* **Equipo analizado:** `PC-02` (ID `1`)
* **Datos de entrada registrados:**
  - Evento 2: Contraseña incorrecta
  - Evento 3: Contraseña incorrecta
  - Evento 6: Usuario inexistente
  - Evento 10: Contraseña incorrecta
  - Evento 14: Acceso bloqueado
  - Evento 17: Acceso correcto
* **Cálculo de fallos:** $\text{Pass Incorr (3)} + \text{Usr Inexist (1)} = 4$ intentos fallidos.
* **Evaluación de la condición:** $4 > 3 \rightarrow \text{Verdadero}$.
* **Resultado esperado:** Clasificación **SOSPECHOSO**.
* **Resultado obtenido:** Clasificación **SOSPECHOSO**.
* **Observaciones:** La acumulación por referencia en la matriz reflejó adecuadamente los fallos y activó la alerta de seguridad tal como define la regla.

---

### Caso de Prueba 3: Caso Límite en el Valor de Umbral
* **ID:** CP-03
* **Equipo analizado:** `PC-03` (ID `2`)
* **Datos de entrada registrados:**
  - Evento 4: Contraseña incorrecta
  - Evento 11: Usuario inexistente
  - Evento 16: Usuario inexistente
  - Evento 18: Acceso correcto
* **Cálculo de fallos:** $\text{Pass Incorr (1)} + \text{Usr Inexist (2)} = 3$ intentos fallidos.
* **Evaluación de la condición:** $3 > 3 \rightarrow \text{Falso}$.
* **Resultado esperado:** Clasificación **NORMAL** (la regla exige "más de $X$", por lo que alcanzar exactamente $X=3$ no debe detonar sospecha).
* **Resultado obtenido:** Clasificación **NORMAL**.
* **Observaciones:** Este caso valida que la condición lógica utiliza el operador estricto `>` y no `>=`. Si en el futuro se requiriera clasificar a partir de 3 inclusive, se documentaría el cambio del operador a `>=`.

---

## 4. Evidencia de Ejecución en Consola

```text
==========================================================================
                DIAGNOSTICO DE SEGURIDAD (Umbral X = 3)                   
==========================================================================
Equipo   | Intentos Fall.  | Estado           | Justificacion
--------------------------------------------------------------------------
PC-01    | 0               | NORMAL           | Comportamiento seguro (<= 3 fallos)
PC-02    | 4               | SOSPECHOSO       | Supera el umbral (> 3 fallos)
PC-03    | 3               | NORMAL           | Comportamiento seguro (<= 3 fallos)
PC-04    | 4               | SOSPECHOSO       | Supera el umbral (> 3 fallos)
==========================================================================
