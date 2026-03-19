# Reporte de Auditoría Heurística UX: ARQ (antes DolarApp)

## 1. Resumen ejecutivo

El presente reporte detalla la evaluación heurística de usabilidad realizada a la aplicación financiera ARQ (anteriormente DolarApp) con fecha del 18 de marzo de 2026. Durante la auditoría, se identificaron un total de 10 hallazgos de usabilidad distribuidos en los flujos principales de Inicio, Transferencias y Ahorro. El problema más crítico detectado reside en la sección de Transferencias (H4-B y H5-A, severidad 3), donde la falta de claridad en el flujo para añadir destinatarios y la ambigüedad en la iconografía del estado de las transacciones pueden generar ansiedad y desconfianza, factores de alto riesgo para una aplicación Fintech. Asimismo, se observó que el sistema permite iniciar flujos de retiro sin fondos disponibles, violando la heurística de prevención de errores. 

La recomendación principal es priorizar la implementación de guías contextuales (onboarding) para el flujo de envío de dinero, estandarizar los indicadores visuales (*affordance*) para denotar interactividad y clarificar el estado del sistema en el historial de movimientos para garantizar una experiencia confiable y libre de fricciones.

---

## 2. Metodología

* **Proceso:** Inspección de usabilidad basada en las 10 Heurísticas de Diseño de Interfaz de Jakob Nielsen. Se recorrieron las rutas críticas de la aplicación asumiendo el rol de un usuario estándar que busca gestionar sus fondos.
* **Herramientas:** Revisión experta manual en dispositivo móvil (iOS), captura de pantallas para documentación de evidencias y matriz de severidad (escala 1-4).
* **Alcance evaluado:** La auditoría se centró en tres flujos principales de la versión actual de la app:
    1.  Pantalla de Inicio e Historial de Movimientos.
    2.  Flujo de Transferencias (Enviar dinero y añadir destinatarios).
    3.  Sección de Ahorro / Inversión (Cuenta remunerada).

---

## 3. Hallazgos por flujo

### Flujo: Inicio e Historial de Movimientos

* **H1-A | Control y libertad del usuario (Severidad: 1)**
    * *Descripción:* La aplicación bloquea la rotación de pantalla, limitando la preferencia de visualización del usuario.
    * *Evidencia:* `![Pantalla2](./evidencias/cap3.jpeg)`
* **H5-A | Visibilidad del estado del sistema (Severidad: 3)**
    * *Descripción:* En los movimientos, no se reconoce claramente el significado de la iconografía de estado (ej. transacción realizada, fallida o rechazada).
    * *Evidencia:* `![Pantalla1](./evidencias/cap6.jpeg)`
* **H6-A | Consistencia y estándares (Severidad: 2)**
    * *Descripción:* Los elementos de la lista de movimientos carecen de *affordance*; no es evidente si son interactivos (botones/enlaces) o texto estático.
    * *Evidencia:* `![Pantalla1](./evidencias/cap6.jpeg)`
* **H10-A | Consistencia y estándares (Severidad: 1)**
    * *Descripción:* Problemas de internacionalización (Spanglish). El agrupador de fechas dice "This month" mientras el resto del contenido está en español.
    * *Evidencia:* `![Pantalla1](./evidencias/cap6.jpeg)`

### Flujo: Transferencias (Enviar)

* **H2-B | Reconocer en lugar de recordar (Severidad: 2)**
    * *Descripción:* En la pantalla inicial de envío, el flujo a seguir no es intuitivo ni predictivo.
    * *Evidencia:* `![Pantalla1](./evidencias/cap4.jpeg)`
* **H3-B | Ayuda y documentación (Severidad: 2)**
    * *Descripción:* Ausencia total de guías o textos de ayuda que expliquen a un usuario nuevo cómo funciona el proceso de envío dentro del ecosistema ARQ.
    * *Evidencia:* `![Pantalla1](./evidencias/cap4.jpeg)`
* **H4-B | Ayuda y documentación (Severidad: 3)**
    * *Descripción:* Al añadir un destinatario, se exige primero elegir una moneda sin explicar el porqué de esta restricción, rompiendo el modelo mental común de "elegir contacto -> elegir monto".
    * *Evidencia:* `![Pantalla1](./evidencias/cap5.jpeg)`

### Flujo: Ahorrar e Invertir

* **H7-C | Prevención de errores (Severidad: 3)**
    * *Descripción:* El botón "Retirar" luce activo visualmente a pesar de tener un saldo de $0.00, permitiendo iniciar un flujo abocado al error.
    * *Evidencia:* `![Pantalla1](./evidencias/cap7.jpeg)`
* **H8-C | Consistencia y estándares (Severidad: 2)**
    * *Descripción:* El desglose de saldo "USDc / Dólar digital" parece texto plano. Faltan flechas o íconos que indiquen que se puede interactuar para ver más detalles.
    * *Evidencia:* `![Pantalla1](./evidencias/cap7.jpeg)`
* **H9-C | Ayuda y documentación (Severidad: 2)**
    * *Descripción:* La etiqueta "2% anual" no ofrece ningún *tooltip*, enlace o ícono de información para conocer los términos y condiciones del rendimiento.
    * *Evidencia:* `![Pantalla1](./evidencias/cap7.jpeg)`

---

## 4. Tabla de priorización consolidada

A continuación se presentan los hallazgos ordenados de mayor a menor criticidad para facilitar la hoja de ruta de correcciones del equipo de desarrollo:

| ID | Flujo | Heurística Violada | Severidad (1-4) |
| :--- | :--- | :--- | :---: |
| **H5-A** | Inicio / Movimientos | Visibilidad del estado del sistema | **3** (Mayor) |
| **H4-B** | Transferencias | Ayuda y documentación | **3** (Mayor) |
| **H7-C** | Ahorrar | Prevención de errores | **3** (Mayor) |
| **H6-A** | Inicio / Movimientos | Consistencia y estándares | **2** (Menor) |
| **H2-B** | Transferencias | Reconocer en lugar de recordar | **2** (Menor) |
| **H3-B** | Transferencias | Ayuda y documentación | **2** (Menor) |
| **H8-C** | Ahorrar | Consistencia y estándares | **2** (Menor) |
| **H9-C** | Ahorrar | Ayuda y documentación | **2** (Menor) |
| **H1-A** | Inicio | Control y libertad del usuario | **1** (Cosmético) |
| **H10-A** | Inicio / Movimientos | Consistencia y estándares | **1** (Cosmético) |

---

## 5. Análisis de patrones

Al consolidar los 10 hallazgos, se identifican dos patrones recurrentes que afectan transversalmente la experiencia de la aplicación:

1.  **Carencia sistemática de retroalimentación visual interactiva (*Affordance*):** La aplicación tiende a presentar un diseño tan minimalista que sacrifica la usabilidad. Patrones observados en H6-A y H8-C demuestran que los elementos tocables parecen texto estático. Adicionalmente, el hallazgo H7-C muestra el problema inverso: botones que parecen activos cuando no deberían estarlo.
2.  **Ausencia generalizada de Ayuda Contextual:** La app asume que el usuario tiene un alto nivel de educación financiera y conocimiento de la plataforma. La violación recurrente de la heurística de "Ayuda y documentación" (H3-B, H4-B, H9-C) demuestra que faltan *tooltips*, pantallas de *onboarding* vacías (*empty states* informativos) y aclaraciones sobre términos clave (como rendimientos o selección obligatoria de red/moneda).

---

## 6. Conclusiones

La interfaz de ARQ presenta un diseño estéticamente atractivo y limpio (cumpliendo con la heurística de diseño minimalista), pero actualmente sacrifica la claridad operativa en favor de esta estética. En un producto financiero, la reducción de la incertidumbre es fundamental. Los usuarios enfrentan una carga cognitiva alta al intentar descifrar el significado de íconos de transacciones (H5-A) y los pasos requeridos para enviar dinero (H4-B).

**Recomendaciones prioritarias:**
* **Rediseñar los *Empty States*:** Las pantallas vacías (como la libreta de destinatarios) deben guiar al usuario educándolo sobre el flujo a seguir.
* **Revisión de estados de botones e íconos:** Implementar estados deshabilitados (*disabled states*) consistentes y usar íconos universalmente reconocidos (o acompañados de texto breve) para el estado de transacciones.
* **Micro-interacciones de ayuda:** Agregar íconos de información `( i )` cerca de términos financieros o promocionales para brindar contexto inmediato sin abandonar la pantalla.