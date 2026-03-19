# Validación de Heuristicas

En este apartado pordrás revisar todas las violaciones a las heuristicas de la app ARQ (Antes DollarApp).

## Hallazgo 1

### ID del hallazgo

H1-A

### Heurística violada

Control y libertad de usuario.

### Pantalla/contexto

Pantalla de inicio.

### Descripción del problema

La aplicación no permite que el usuario la rote, evitando que el usuario se sienta cómodo en algunas situaciones.

### Evidencia

![Pantalla1](./evidencias/cap2.jpeg)
Aquí podemos evidenciar que la pantalla no gira por más que tengamos el dispositivo rotado, como evidencia:
![Pantalla2](./evidencias/cap3.jpeg)
Adjunto que el dispositivo estaba desbloqueado para rotación.

### Severidad tentativa

1.Problema cosmético: La mayoría de las aplicaciones financieras bloquean la rotación por seguridad y estabilidad del diseño. No impide completar tareas clave, aunque limita la preferencia del usuario.

---

## Hallazgo 2

### ID del hallazgo

H2-B

### Heurística violada

Reconocer en lugar de recordar

### Pantalla/contexto

Sección de Transferencias - Enviar

### Descripción del problema

No es clara o no se tiene la certeza del flujo a seguir dentro de la app para hacer un envío.

### Evidencia

![Pantalla1](./evidencias/cap4.jpeg)
No tenemos forma de saber qué sigue después de darle a enviar y por qué es obligatorio agregar un destinatario.

### Severidad tentativa

2.Problema menor: Genera fricción cognitiva inicial, pero el usuario puede superarlo interactuando con la interfaz para descubrir el siguiente paso.

---

## Hallazgo 3

### ID del hallazgo

H3-B

### Heurística violada

Ayuda y documentación

### Pantalla/contexto

Sección de Transferencias - Enviar

### Descripción del problema

No es clara o no se tiene la certeza del flujo a seguir dentro de la app para hacer un envío, y no hay forma de consultar correctamente cómo se hace el flujo o una guía para los nuevos o gente que no conoce.

### Evidencia

![Pantalla1](./evidencias/cap4.jpeg)
No tenemos forma de saber qué sigue después de darle a enviar y por qué es obligatorio agregar un destinatario.

### Severidad tentativa

2.Problema menor: La falta de un "onboarding" o guía rápida retrasa el aprendizaje de los usuarios nuevos, aunque la tarea sigue siendo realizable.

---

## Hallazgo 4

### ID del hallazgo

H4-B

### Heurística violada

Ayuda y documentación

### Pantalla/contexto

Sección de Transferencias - Enviar - Añadir destinatario

### Descripción del problema

No es clara o no se tiene la certeza del flujo a seguir dentro de la app para hacer un envío, y no hay forma de consultar correctamente cómo se hace el flujo o una guía para los nuevos o gente que no conoce y quiere añadir un destinatario.

### Evidencia

![Pantalla1](./evidencias/cap5.jpeg)
No tenemos forma de saber qué sigue después de darle a añadir nuevo destinatario y por qué primero hay que escoger la moneda y asociarla al destinatario.

### Severidad tentativa

3.Problema mayor: Rompe el modelo mental tradicional del usuario (primero el contacto, luego la moneda). Al ser un flujo crítico (mover dinero), esta confusión puede causar abandono del proceso por miedo a cometer un error.

---

## Hallazgo 5

### ID del hallazgo

H5-A

### Heurística violada

Visibilidad del estado del sistema

### Pantalla/contexto

Inicio - Movimientos

### Descripción del problema

No se reconoce la razón de los símbolos, si se realizó, si fue fallida o si fue rechazada.

### Evidencia

![Pantalla1](./evidencias/cap6.jpeg)
No tenemos forma de saber qué significa cada signo dentro del movimiento.

### Severidad tentativa

3.Problema mayor: En una aplicación financiera (Fintech), no tener certeza absoluta del estado del dinero o de las transacciones destruye la confianza del usuario y genera ansiedad. 

---

## Hallazgo 6

### ID del hallazgo

H6-A

### Heurística violada

Consistencia y estándares

### Pantalla/contexto

Inicio - Movimientos

### Descripción del problema

No se reconoce si los movimientos también son un botón o un enlace o si tienen una función adicional.

### Evidencia

![Pantalla1](./evidencias/cap6.jpeg)
No tenemos forma de saber que se le puede hacer tap a los movimientos.

### Severidad tentativa

2.Problema menor: Falta de "affordance" (pistas visuales de interacción). Los usuarios terminarán haciendo tap para explorar, pero el diseño no los guía intuitivamente.

---

## Hallazgo 7

### ID del hallazgo

H7-C

### Heurística violada

Prevención de errores

### Pantalla/contexto

Ahorrar - Acciones principales

### Descripción del problema

El botón principal de "Retirar" se muestra visualmente activo y disponible para interactuar, a pesar de que el "Valor total" de la cuenta es de $0.00. Al no existir un estado deshabilitado (disabled) o atenuado, se le permite al usuario iniciar un flujo de retiro que inevitablemente terminará en un bloqueo o un mensaje de error por falta de fondos.

### Evidencia

![Pantalla1](./evidencias/cap7.jpeg)
El botón "Retirar" tiene el mismo peso visual de un estado activo, a pesar de no haber saldo disponible para ejecutar la acción.

### Severidad tentativa

3.Problema mayor: Genera frustración al permitir que el usuario inicie un flujo de tarea que el sistema sabe de antemano que no se puede completar.

---

## Hallazgo 8

### ID del hallazgo

H8-C

### Heurística violada

Consistencia y estándares

### Pantalla/contexto

Ahorrar - Cuenta remunerada

### Descripción del problema

El elemento que detalla el saldo específico ("USDc / Dólar digital") carece de *affordance* (señales visuales de interacción). Al estar diseñado como texto plano y sin indicadores comunes de interfaz (como una flecha o *chevron* `>` a la derecha, o un diseño claro de tarjeta interactiva), el usuario no tiene forma intuitiva de saber si al tocar esa fila entrará a ver el historial de movimientos de esa moneda específica o si es solo información estática.

### Evidencia

![Pantalla1](./evidencias/cap7.jpeg)
La fila de "USDc" bajo "Cuenta remunerada" no cuenta con ningún elemento gráfico que indique que es interactiva o navegable.

### Severidad tentativa

2.Problema menor: Obliga al usuario a experimentar haciendo "tap" a ciegas para descubrir si hay más información disponible.

---

## Hallazgo 9

### ID del hallazgo

H9-C

### Heurística violada

Ayuda y documentación

### Pantalla/contexto

Ahorrar - Información de rendimientos

### Descripción del problema

Se presenta un "badge" o etiqueta que indica "2% anual" junto al tipo de moneda, pero no se proporciona ningún enlace, tooltip, ni un ícono de ayuda (como un símbolo de `?` o `i`) que le explique al usuario las condiciones de este beneficio. No es evidente cómo se calcula este rendimiento, si se paga diario o mensual, o si requiere mantener un saldo mínimo.

### Evidencia

![Pantalla1](./evidencias/cap7.jpeg)
La etiqueta "2% anual" se muestra de forma aislada sin acceso a contexto o términos explicativos en la misma pantalla.

### Severidad tentativa

2.Problema menor: Resta confianza y transparencia al usuario, obligándolo a abandonar la pantalla principal para buscar las condiciones en la sección general de ajustes o en la web.

---

## Hallazgo 10

### ID del hallazgo

H10-A

### Heurística violada

Consistencia y estándares

### Pantalla/contexto

Transacciones - Historial de movimientos

### Descripción del problema

La interfaz presenta un problema de internacionalización (i18n) al mezclar idiomas en la misma pantalla (Spanglish). El encabezado que agrupa temporalmente las transacciones dice "**This month**" (en inglés), mientras que la fecha y los estados individuales de cada movimiento están en español (ej. "11 mar 2026", "Fallida"). Los usuarios no deberían tener que preguntarse si la app está configurada en un idioma o en otro.

### Evidencia

![Pantalla1](./evidencias/cap6.jpeg)
En la parte superior de la lista se lee el agrupador temporal en inglés ("This month"), pero los detalles de la lista están localizados al español.

### Severidad tentativa

1.Problema cosmético: No impide que el usuario entienda su historial ni bloquea ninguna tarea, pero proyecta una imagen descuidada o de falta de control de calidad (QA) en el diseño final de la interfaz.

---

## Tabla de cumplimiento

| HEURÍSTICA | CUMPLE | CUMPLE PARCIALMENTE | NO CUMPLE |
| :--- | :---: | :---: | :---: |
| **Visibilidad del estado del sistema** | | X | |
| **Coincidencia entre el sistema y el mundo real** | X | | |
| **Dale al usuario el control y la libertad** | | X | |
| **Consistencia y estándares** | | X | |
| **Prevención de errores** | | X | |
| **Reconocer en lugar de recordar** | | X | |
| **Flexibilidad y eficiencia de uso** | X | | |
| **Estética y diseño minimalista** | X | | |
| **Ayuda al usuario a reconocer, diagnosticar y recuperarse de los errores** | X | | |
| **Ayuda y documentación** | | | X |
