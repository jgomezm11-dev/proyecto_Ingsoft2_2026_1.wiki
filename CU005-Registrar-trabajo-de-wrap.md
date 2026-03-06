## Caso de Uso: Registrar Servicio de wrap

| Campo              | Información                                                                                                                                     |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Autor              | Johan Gomez – 06/03/2026                                                                                                                        |
| Nombre             | Registrar servicio realizado                                                                                                                    |
| Descripción        | El sistema permite registrar un servicio realizado a un vehículo especificando tipo de servicio, precio cobrado y costo del material utilizado. |
| Datos entrada      | Vehículo, tipo servicio, precio servicio, costo material                                                                                        |
| Datos salida       | Registro del servicio                                                                                                                           |
| Actor              | Usuario                                                                                                                                         |
| Requerimiento base | RQ-09, RQ-10                                                                                                                                    |
| Precondiciones     | Debe existir un vehículo y servicio registrado                                                                                                  |
| Postcondiciones    | El servicio queda registrado en el sistema                                                                                                      |
| Mockup             | N/A                                                                                                                                             |


## Flujo

| Actor                                                     | Sistema                                                 |
| --------------------------------------------------------- | ------------------------------------------------------- |
| 1. El usuario selecciona **Registrar servicio realizado** |                                                         |
| 2. Selecciona el vehículo                                 |                                                         |
| 3. Selecciona el tipo de servicio                         |                                                         |
| 4. Ingresa precio del servicio y costo del material       |                                                         |
|                                                           | 5. El sistema calcula automáticamente la utilidad bruta |
|                                                           | 6. Guarda el registro del servicio                      |


