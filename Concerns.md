1. **Concern 1: Visualización en 3D y manejo de MIP y MPR**

* **Impacto en atributos de calidad:** Modificabilidad y rendimiento.

* **Explicación:** La visualización en 3D, así como la generación de proyecciones de máxima intensidad (MIP) y reformateo multiplanar (MPR), requieren que el sistema maneje grandes volúmenes de datos y los procese rápidamente. Si el sistema no tiene un buen rendimiento, la experiencia del usuario será lenta, afectando su utilidad..

* **Impacto en decisiones de arquitectura:** Se requiere una arquitectura que soporte procesamiento intensivo en términos de capacidad de cálculo (posiblemente usando GPU), y que sea flexible para integrar diferentes métodos de visualización. Es necesario optimizar el manejo de imágenes y datos en tiempo real.

* **Análisis del diseño actual:** Nuestro sistema utiliza una arquitectura de microservicios basado en java, utilizando librerías públicas para la visualización de imágenes dicom, tales como Three, o dicomParser. En términos de rendimiento, las librerías implementadas realizan un trabajo suficiente, aunque se podría obtener mejor rendimiento implementando código y servicios de otros lenguajes de programación (como Python).

* **Trade-offs y riesgos:** Existe un trade-off entre la optimización del rendimiento y la simplicidad de la arquitectura. Si se enfoca demasiado en la optimización, el sistema podría volverse menos flexible, dificultando futuras modificaciones o la integración de nuevas funcionalidades. El riesgo asociado es que una arquitectura muy optimizada podría no adaptarse bien a los cambios futuros, requiriendo un rediseño completo.



2. **Concern 2: Incorporación de un buscador en la cabecera DICOM**

* **Impacto en atributos de calidad:** Interoperabilidad y usabilidad.

* **Explicación:** El cliente necesita que el sistema pueda buscar en la cabecera DICOM (datos adjuntos a cada imagen), lo cual requiere interoperabilidad para manejar diferentes formatos de archivos DICOM. Además, la búsqueda debe ser rápida y sencilla para el usuario, impactando directamente en la usabilidad del sistema.

* **Impacto en decisiones de arquitectura:** La arquitectura debe incluir un módulo de indexación que permita acceder rápidamente a la información DICOM. También debe ser capaz de integrar nuevas versiones del formato DICOM sin necesidad de grandes cambios.

* **Análisis del diseño actual:** Nuestro diseño soporta el formato DICOM entregado por el cliente, y, de ser necesario, puede llegar a adaptarse a diferentes formatos con un par de modificaciones.

* **Trade-offs y riesgos:** El trade-off aquí es entre interoperabilidad y complejidad. Aumentar la capacidad del sistema para manejar múltiples formatos puede hacer que el código sea más complejo, lo que podría aumentar la probabilidad de errores o problemas de compatibilidad en el futuro. Un riesgo potencial es que cada actualización de formato DICOM necesite ajustes importantes en el sistema, lo que aumenta el costo de mantenimiento.


3. **Concern 3: Medición anatómica y herramientas de manipulación de imagen**

* **Impacto en atributos de calidad:** Precisión y disponibilidad.

* **Explicación:** El cliente necesita herramientas que permitan medir y manipular las imágenes (cambiar contraste, usar diferentes mapas de color, etc.). La precisión es crucial, ya que los usuarios dependen de estos resultados para tomar decisiones basadas en los datos. La disponibilidad de estas herramientas debe ser constante para que el sistema sea confiable.

* **Impacto en decisiones de arquitectura:** La arquitectura debe permitir una integración robusta de estas herramientas sin afectar el rendimiento general del sistema. Además, debe asegurar que la manipulación de imágenes no genere errores que afecten la precisión de los datos mostrados.

* **Análisis del diseño actual:** Nuestro diseño hace uso de librerías para la manipulación de imágenes, por lo que es relativamente sencillo encontrar herramientas robustas que permitan realizar las acciones solicitadas con precisión suficiente, como lo sería el cambio de contraste y el cambio a colores negativos, que ya están implementados.

* **Trade-offs y riesgos:** El trade-off aquí es entre precisión y rendimiento. Garantizar una precisión extrema podría hacer que el sistema sea más lento si no se implementan medidas adecuadas para optimizar el procesamiento. Un riesgo asociado es que el sistema se vuelva inutilizable en casos de gran carga de trabajo, reduciendo su confiabilidad y disponibilidad.

***

**Conclusión de los Trade-offs y Riesgos Potenciales**

* **Modificabilidad vs. Rendimiento:** Mejorar el rendimiento en la visualización 3D y procesamiento de imágenes puede hacer que la arquitectura sea menos flexible, dificultando futuros cambios o ampliaciones.

* **Interoperabilidad vs. Complejidad:** Al aumentar la capacidad para manejar diferentes versiones de archivos DICOM, se incrementa la complejidad del sistema, lo que podría resultar en errores de compatibilidad o mayores costos de mantenimiento.

* **Precisión vs. Disponibilidad:**  Incrementar la precisión de las herramientas de medición y manipulación de imágenes podría afectar negativamente el rendimiento del sistema, especialmente bajo alta carga.