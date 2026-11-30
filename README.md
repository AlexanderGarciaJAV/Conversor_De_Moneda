# Conversor de monedas en Java con API de tasas de cambio

![Java](https://img.shields.io/badge/Java-11%2B-ED8B00?logo=openjdk&logoColor=white)
![Gson](https://img.shields.io/badge/Gson-2.11.0-4285F4)
![IntelliJ IDEA](https://img.shields.io/badge/IntelliJ%20IDEA-Proyecto-000000?logo=intellijidea&logoColor=white)
![REST API](https://img.shields.io/badge/ExchangeRate--API-v6-0A66C2)

> Challenge de Oracle Next Education (ONE) - Alura Latam.

## Descripción

Aplicación de consola que convierte montos entre el dólar y otras monedas usando tasas de cambio obtenidas en tiempo de ejecución desde ExchangeRate-API. Al iniciar consulta las tasas más recientes con base USD y luego ofrece un menú interactivo.

## Funcionalidades

- Consumo de la API REST de ExchangeRate-API con `HttpURLConnection` y verificación del código de respuesta.
- Lectura de la respuesta JSON con Gson (`conversion_rates`).
- Menú con conversiones frecuentes entre dólar, peso argentino, real brasileño y peso colombiano.
- Conversión a o desde cualquier otra moneda ingresando su código (por ejemplo EUR o JPY).
- Historial de las conversiones realizadas durante la sesión.
- Excepción propia (`ExcepcionConvertidorDeMoneda`) y mensajes de error para entradas inválidas.

## Tecnologías

- Java 11 o superior
- Gson 2.11.0
- ExchangeRate-API (v6)
- IntelliJ IDEA (el repositorio incluye el archivo de módulo `.iml`)

## Estructura del proyecto

```text
src/
|-- Principal/Principal.java                           # Punto de entrada y menú
|-- Operaciones/ApiMonedas.java                        # Llamada HTTP a la API
|-- Operaciones/ConvertidorDeMoneda.java               # Lógica de conversión
|-- Operaciones/HistorialConversion.java               # Registro de conversiones
|-- Operaciones/ExcepcionConvertidorDeMoneda.java      # Excepción personalizada
|-- Presentaciones/Presentaciones.java                 # Menú y mensajes
|-- EntradaTexto/ManejadorDeTexto.java                 # Lectura por consola
```

## Cómo ejecutarlo

Requisitos: JDK 11 o superior, el JAR de Gson y una clave gratuita de [ExchangeRate-API](https://www.exchangerate-api.com).

- Clona el repositorio y ábrelo en IntelliJ IDEA, o compila desde la terminal.
- Añade `gson-2.11.0.jar` al classpath.
- En `src/Operaciones/ApiMonedas.java`, reemplaza el valor de `apiKey` por tu propia clave.

```bash
javac -cp gson-2.11.0.jar -d out src/*/*.java
java -cp "out;gson-2.11.0.jar" Principal.Principal
```

En Linux o macOS, usa `:` en lugar de `;` en el classpath.

## Menú de la aplicación

```text
1) Dólar =>> Peso argentino
2) Peso argentino =>> Dólar
3) Dólar =>> Real brasileño
4) Real brasileño =>> Dólar
5) Dólar =>> Peso colombiano
6) Peso colombiano =>> Dólar
7) Dólar =>> Moneda de otro país
8) Moneda de otro país =>> Dólar
9) Ver historial de conversiones
10) Salir
```

## Mejoras pendientes

- Mover la clave de la API a una variable de entorno en lugar de dejarla en el código.
- Revisar las opciones 2, 4 y 6, que hoy reutilizan la lógica de conversión desde dólares.
- Reemplazar el menú de consola por una interfaz gráfica o web.

## Lo que aprendí

- Consumir una API REST desde Java y procesar JSON con Gson.
- Organizar el código en paquetes con responsabilidades separadas.
- Manejar excepciones y validar entradas del usuario en una aplicación de consola.

## Licencia

El README original indica licencia MIT.

## Autor

**Javier Alexander García Mariño** - Desarrollador full-stack

- Portafolio: [alexandergarciajav.github.io/CVJavierGarcia](https://alexandergarciajav.github.io/CVJavierGarcia/)
- LinkedIn: [linkedin.com/in/javieralexandergarcia](https://www.linkedin.com/in/javieralexandergarcia)
- GitHub: [AlexanderGarciaJAV](https://github.com/AlexanderGarciaJAV)
- Correo: javiergarcia200418@gmail.com
