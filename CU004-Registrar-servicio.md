## Caso de Uso: Registrar servicio

| Campo              | Información                                                                                                               |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| Autor              | Johan Gomez – 06/03/2026                                                                                                  |
| Nombre             | Registrar servicio en catálogo                                                                                            |
| Descripción        | El sistema permite registrar servicios dentro de un catálogo de servicios disponibles almacenando su nombre y costo base. |
| Datos entrada      | Nombre del servicio, costo base                                                                                           |
| Datos salida       | Confirmación de registro                                                                                                  |
| Actor              | Usuario                                                                                                                   |
| Requerimiento base | RQ-07, RQ-08                                                                                                              |
| Precondiciones     | Usuario autenticado                                                                                                       |
| Postcondiciones    | El servicio queda registrado en el catálogo                                                                               |
| Mockup             | N/A                                                                                                                       |


## Flujo

| Actor                                           | Sistema                              |
| ----------------------------------------------- | ------------------------------------ |
| 1. El usuario selecciona **Registrar servicio** |                                      |
| 2. Ingresa nombre del servicio y costo base     |                                      |
|                                                 | 3. El sistema valida los datos       |
|                                                 | 4. Guarda el servicio en el catálogo |
|                                                 | 5. Muestra confirmación de registro  |


## Excepciones

| Paso             | Solución                                                  |
| ---------------- | --------------------------------------------------------- |
| 3. Campos vacíos | Mostrar mensaje indicando que los campos son obligatorios |