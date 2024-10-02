# Resumen
Se ejecutó un plan de pruebas para los endpoints a los cuales se les agregó la funcionalidad de caché en Nest.js. Durante el proceso, se observaron resultados altamente positivos, destacando una notable mejora en los tiempos de respuesta de todos los endpoints evaluados. El plan de pruebas se estructuró en grupos de hilos, donde cada uno consistía en un request inicial de login para obtener el token de autenticación, seguido de entre 2 y 5 requests para acceder a los distintos recursos. Adicionalmente, cada tabla correspondiente a cada recurso fue poblada con 100 mil registros, lo que permitió simular un escenario de carga real. A pesar del volumen de datos, la implementación del caché optimizó significativamente la eficiencia del sistema.

# Capturas de pantalla
## Culturas
### 1) Captura de la tabla con datos para ejecutar el plan de pruebas.
![02CultureTabla](https://github.com/user-attachments/assets/f59cdc1d-7171-44be-a7bd-4408873f7d15)
### 2) Captura del request inicial.
![02CultureCacheAntes](https://github.com/user-attachments/assets/9215a17a-d582-467d-b3e8-06c2abb0517b)
### 3) Captura de mejora en los tiempos de respuesta del request.
![02CultureCacheDespues](https://github.com/user-attachments/assets/8b196ac0-bacc-4bec-be3b-9bc239e81ccd)

## Recetas
### 1) Captura de la tabla con datos para ejecutar el plan de pruebas.
![01RecipesTabla](https://github.com/user-attachments/assets/af500c4a-ee36-422e-8faf-e4561312fa24)
### 2) Captura del request inicial.
![01RecipesCacheAntes](https://github.com/user-attachments/assets/c64a4ee0-69ae-44bd-8203-4a3752ac81d5)
### 3) Captura de mejora en los tiempos de respuesta del request.
![01RecipesCacheDespues](https://github.com/user-attachments/assets/3ef9367d-3d8c-4831-a345-d957788ebd5b)

## Restaurantes
### 1) Captura de la tabla con datos para ejecutar el plan de pruebas.
![05RestaurantTabla](https://github.com/user-attachments/assets/85dcb89e-13af-4567-aa91-b2ce14e3065a)
### 2) Captura del request inicial.
![05RestaurantsCacheAntes](https://github.com/user-attachments/assets/6dd85750-1714-41f9-beea-ecad195b5e91)
### 3) Captura de mejora en los tiempos de respuesta del request.
![05RestaurantsCacheDespues](https://github.com/user-attachments/assets/e1b82464-7329-4b1c-ad8c-f4d8313ec668)

## Categorías
### 1) Captura de la tabla con datos para ejecutar el plan de pruebas.
![04CategoryTabla](https://github.com/user-attachments/assets/9da5d32a-5d4a-4f80-a74a-1a699927fcb9)
### 2) Captura del request inicial.
![04CategoryCacheAntes](https://github.com/user-attachments/assets/19cadeed-df89-4bcf-93a9-2a97b33a1f9b)
### 3) Captura de mejora en los tiempos de respuesta del request.
![04CategoryCacheDespues](https://github.com/user-attachments/assets/dfec8bbe-caa7-4aa8-975e-96095ee4e7c8)

## Ciudades
### 1) Captura de la tabla con datos para ejecutar el plan de pruebas.
![03CityTabla](https://github.com/user-attachments/assets/f63cb6e1-44f6-4f77-8cb3-cd235b550759)
### 2) Captura del request inicial.
![03CityCacheAntes](https://github.com/user-attachments/assets/42430f40-165a-40f3-bd2e-c4b49f933f86)
### 3) Captura de mejora en los tiempos de respuesta del request.
![03CityCacheDespues](https://github.com/user-attachments/assets/13e3f530-53d4-491f-9a31-3617dc834b9b)

## Países
### 1) Captura de la tabla con datos para ejecutar el plan de pruebas.
![06CountryTabla](https://github.com/user-attachments/assets/8a2364f9-f072-49e3-8c36-766e4b35e398)
### 2) Captura del request inicial.
![06CountryCacheAntes](https://github.com/user-attachments/assets/ca4d883d-50c0-477a-a552-774b48c47eab)
### 3) Captura de mejora en los tiempos de respuesta del request.
![06CountryCacheDespues](https://github.com/user-attachments/assets/e4d66dc7-96e6-4433-ad04-2d90c99b10de)

## Productos
### 1) Captura de la tabla con datos para ejecutar el plan de pruebas.
![07ProductTabla](https://github.com/user-attachments/assets/b6f8d7c8-63ad-4836-9a56-754e1d61d26e)
### 2) Captura del request inicial.
![07ProductCacheAntes](https://github.com/user-attachments/assets/908a02d5-0a7a-46e5-bc9d-9c76993ad7f0)
### 3) Captura de mejora en los tiempos de respuesta del request.
![07ProductCacheDespues](https://github.com/user-attachments/assets/319adb18-e173-43c1-982d-56891d2bcc83)
