![CodeIssue](https://github.com/user-attachments/assets/d3790046-f8ec-4bf5-8ec8-c73550b0e354)
Para el sonarqube decidimos utilizar la zona principal de la pagina, el dicomviewer, para analizar los posibles defectos de código que este pudiese tener.
![Isue1](https://github.com/user-attachments/assets/9c0bedeb-c7a1-499b-a914-7d34ae565d6a)
Para el primer problema tenemos como sugerencia de la aplicación, que los Non-interactive DOM elements no deberian tener un handler interactivo. 
Severidad:

-Reliability: MEDIUM

-Maintainability: LOW

De lo anterior tenemos un riesgo medio en la reliability que resalta el código y un riesgo bajo para Maintainability.
![why](https://github.com/user-attachments/assets/c09e0044-90b5-49ce-b110-16cc1d4ab2bf)
La sugerencia que nos hace la aplicación es la siguiente:
Evita el uso de elementos interactivos que no sean nativos. Si no es posible utilizar HTML nativo, asegúrate de agregar un rol adecuado y soportar la interacción con tabulador, ratón, teclado y pantallas táctiles en los elementos interactivos.
![how to](https://github.com/user-attachments/assets/343298b0-3fde-4300-8df2-76045bee3ce0)
Para solucionarlo se nos propone un ejemplo de lo que deberíamos fijarnos para corregirlo.
Como grupo decidimos que no es un problema tan significativo que merezca ser abordado, pues no es algo que afecte al uso pensado de este.
![isue2](https://github.com/user-attachments/assets/53888c51-093f-4f9c-a054-ca94dc398ce8)
Para el segundo problema tenemos como sugerencia de la aplicación, que JSX list components no deberían usar array indexes como key
Severidad:

-Maintainability: MEDIUM

De lo anterior tenemos un riesgo medio en Maintainability 
![image](https://github.com/user-attachments/assets/b03da8d2-c5ce-4381-a95d-0f8e86d857f4)
La sugerencia que nos hace la aplicación es la siguiente:
Evita el uso de índices de arreglo, ya que el orden de los elementos puede cambiar, lo que hará que las claves no coincidan entre renders, provocando la recreación del DOM. Esto puede afectar negativamente el rendimiento y generar problemas con el estado del componente.

![image](https://github.com/user-attachments/assets/e11b918d-204c-44b8-adfc-014a2cdd696f)
Para solucionarlo se nos propone un ejemplo de lo que deberíamos fijarnos para corregirlo.
Como grupo decidimos que no es un problema significativo que merezca ser abordado, pues no es algo que afecte actualmente a la pagina ni a sus métodos implementados.


