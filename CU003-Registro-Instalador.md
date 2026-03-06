## Caso de Uso: Registro Instalador

| Campo              | Información                                                                                       |
| ------------------ | ------------------------------------------------------------------------------------------------- |
| Autor              | Johan Gomez – 06/03/2026                                                                          |
| Nombre             | Registrar instalador                                                                              |
| Descripción        | El sistema permite registrar instaladores o técnicos almacenando nombre, teléfono y especialidad. |
| Datos entrada      | Nombre, teléfono, especialidad                                                                    |
| Datos salida       | Confirmación de registro                                                                          |
| Actor              | Usuario                                                                                           |
| Requerimiento base | RQ-05, RQ-06                                                                                      |
| Precondiciones     | Usuario autenticado                                                                               |
| Postcondiciones    | El instalador queda registrado en el sistema                                                      |
| Mockup             | N/A                                                                                               |


## Flujo

| Actor                                             | Sistema                                     |
| ------------------------------------------------- | ------------------------------------------- |
| 1. El usuario selecciona **Registrar instalador** |                                             |
| 2. Ingresa nombre, teléfono y especialidad        |                                             |
|                                                   | 3. El sistema valida los datos              |
|                                                   | 4. Guarda el instalador en la base de datos |
|                                                   | 5. Muestra confirmación de registro         |## Excepciones

| Paso               | Solución                                          |
| ------------------ | ------------------------------------------------- |
| 1. Datos inválidos | Mostrar mensaje indicando error en la información |