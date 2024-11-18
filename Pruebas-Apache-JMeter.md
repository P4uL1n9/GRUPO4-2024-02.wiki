Se hicieron 3 sets de pruebas en Apache Jmeter.

La primera era para registro válido, el segundo para registro fallido, y el tercero para login fallido. Se bomberdearon 100 requests en un tiempo de 30 segundos, pero todos los requests fallaron.

En Apache salía que era un problema interno del server, y en el terminal salía que los valores de email o name estaban indefinidos.

Esto nos indica que debe haber un problema en la manera que están definidos dichos valores en el backend, por lo que no importa cómo escribiéramos el POST, el request siempre va a fallar.

Lamentablemente no es mucho el análisis que se puede hacer con estos resultados. Habría que revisar y cambiar cosas del backend antes de intentarlo de nuevo.