**Nueva Escala de Story Points**

Para las estimaciones, utilizaremos una escala de puntos de historia de 1 a 10:

* 1 punto: Tarea trivial, muy simple, sin riesgos significativos.

* 2 puntos: Tarea simple, con esfuerzo bajo y riesgo limitado.

* 3 puntos: Tarea moderada, con esfuerzo moderado y riesgos bajos.

* 5 puntos: Tarea compleja, requiere esfuerzo considerable y algunos riesgos.

* 8 puntos: Tarea muy compleja, con alto esfuerzo y riesgos significativos.

* 10 puntos: Tarea extremadamente compleja, con alto nivel de incertidumbre y riesgos elevados.

**Reestimación de las Historias de Usuario**

* **HU005: Visualización de volúmenes médicos en tres direcciones ortogonales**

* **Estimación:** 10 puntos.

* **Justificación:** Es la HU más compleja y crítica para el sistema, ya que establece la base para todas las demás funcionalidades. Involucra sincronización en tiempo real, manejo de múltiples vistas y ajustes dinámicos, con altos riesgos y gran esfuerzo técnico.


* **HU006: Guardar vistas personalizadas de volúmenes**

* **Estimación:** 5 puntos.

* **Justificación:** La funcionalidad requiere manejo de almacenamiento persistente y recuperación de configuraciones personalizadas. El esfuerzo técnico es considerable, pero los riesgos son manejables.


* **HU007: Ajuste de opacidad en visualización de volúmenes**

* **Estimación:** 3 puntos.

* **Justificación:** Tarea sencilla, enfocada en ajustes gráficos en la interfaz. Los riesgos son bajos y el esfuerzo es manejable.


* **HU008: Exportar capturas de pantalla de las vistas ortogonales**

* **Estimación:** 5 puntos.

* **Justificación:** Requiere manejo de generación de imágenes de alta calidad y configuración de formatos de exportación. Implica esfuerzo técnico moderado y riesgos gestionables.


***
**Justificación de Cambios y Análisis de Precisión**

* **HU005: Visualización de volúmenes médicos en tres direcciones ortogonales**

* **Cambio:** De 3 a 10 puntos.

* **Justificación del Cambio:** Inicialmente se subestimó su complejidad y criticidad. Requiere sincronización en tiempo real y ajustes dinámicos, lo que implica un esfuerzo significativo y riesgos altos.

* **Análisis:** La subestimación inicial se debió a una falta de análisis de las dependencias técnicas y la complejidad inherente a sincronizar vistas ortogonales en tiempo real. La escala revisada corrige esta subestimación al asignar 10 puntos, reflejando el esfuerzo y los riesgos reales.


* **HU006: Guardar vistas personalizadas de volúmenes**

* **Cambio:** De 4 a 5 puntos.

* **Justificación:** Se ajustó ligeramente para reflejar mejor el esfuerzo técnico necesario en almacenamiento persistente y recuperación de datos.

* **Análisis:** La complejidad del manejo de almacenamiento persistente fue ligeramente subestimada en Hito 2. El ajuste a 5 puntos refleja mejor la carga de trabajo necesaria para garantizar que las configuraciones personalizadas funcionen sin errores.


* **HU007: Ajuste de opacidad en visualización de volúmenes**

* **Cambio:** De 2 a 3 puntos.

* **Justificación:** La escala revisada permite diferenciar mejor esta tarea como de complejidad baja-moderada debido a los ajustes gráficos en tiempo real.

* **Análisis:** La estimación inicial fue precisa, pero la escala revisada mejora la diferenciación entre tareas simples y moderadas, justificando el ajuste a 3 puntos.


* **HU008: Exportar capturas de pantalla de las vistas ortogonales**

* **Cambio:** Se mantuvo en 5 puntos.

* **Justificación:** La estimación inicial ya reflejaba adecuadamente la complejidad técnica de generar imágenes de alta calidad y manejar formatos de exportación.

* **Análisis:** La estimación original fue adecuada, reflejando correctamente la complejidad técnica de la funcionalidad. La escala revisada confirma esta precisión al mantener el valor.
