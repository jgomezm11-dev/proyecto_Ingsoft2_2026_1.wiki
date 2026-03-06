# Requisitos del Sistema

## Tabla de Requisitos

## Requisitos de Registro y Servicios
| Código | Descripción | Rol | Usuario Funcional |
|------|-------------|------|-------------------|
| RQ-01 | El sistema debe permitir registrar clientes almacenando su información básica: nombre completo, teléfono, cédula y dirección. El usuario debe poder crear nuevos clientes y consultar su información posteriormente para asociarla a vehículos o servicios. | @Vinni | Lorenzo |
| RQ-02 | El sistema debe permitir actualizar la información de un cliente registrado en cualquier momento, incluyendo nombre, teléfono, cédula y dirección, en caso de cambios o correcciones. | @Vinni | Lorenzo |
| RQ-03 | El sistema debe permitir registrar vehículos asociados a un cliente. Para cada vehículo se debe almacenar: tipo de vehículo (moto o carro), propietario, placa, marca, modelo y cilindraje en caso de que aplique. | @Vinni | Lorenzo |
| RQ-04 | El sistema debe permitir consultar los vehículos registrados y visualizar la información del propietario y los datos del vehículo como placa, marca, modelo y tipo. | @Vinni | Lorenzo |
| RQ-05 | El sistema debe permitir registrar instaladores o técnicos que realizan los servicios. Para cada instalador se debe almacenar su nombre, teléfono y especialidad. | @Vinni | Lorenzo |
| RQ-06 | El sistema debe permitir actualizar la información de los instaladores registrados, incluyendo su especialidad o número de contacto cuando sea necesario. | @Vinni | Lorenzo |
| RQ-07 | El sistema debe permitir registrar servicios dentro de un catálogo de servicios disponibles. Para cada servicio se debe almacenar su nombre y costo base. Algunos ejemplos de servicios son: diseño para motos, PPF brillante, PPF mate, grab wrap parcial y kits PPF. | @Vinni | Lorenzo |
| RQ-08 | El sistema debe permitir consultar el catálogo de servicios disponibles con su nombre y costo base para ser utilizados al momento de registrar un servicio realizado. | @Vinni | Lorenzo |
| RQ-09 | El sistema debe permitir registrar un servicio realizado a un vehículo especificando el tipo de servicio, el precio cobrado al cliente y el costo del material utilizado. | @Vinni | Lorenzo |
| RQ-10 | Al registrar un servicio, el sistema debe calcular automáticamente la utilidad bruta del servicio restando el costo del material al precio del servicio. | @Vinni | Lorenzo |
| RQ-11 | El sistema debe calcular automáticamente la comisión del instalador basándose en un porcentaje definido (por defecto 25%), el cual puede variar dependiendo del tipo de servicio. | @Vinni | Lorenzo |
| RQ-12 | El sistema debe calcular automáticamente la utilidad neta del servicio restando la comisión del instalador a la utilidad bruta. | @Vinni | Lorenzo |


## Requisitos de Reportes y Control del Negocio

| Código | Descripción | Rol | Usuario Funcional |
|------|-------------|------|-------------------|
| RQ-13 | El sistema debe permitir visualizar la ganancia obtenida por cada servicio realizado a una moto o vehículo, mostrando el precio del servicio, el costo de materiales, la comisión del instalador y la utilidad neta obtenida. | @Vinni | Lorenzo |
| RQ-14 | El sistema debe permitir generar un reporte que muestre qué tipo de servicio genera mayor utilidad para el negocio, considerando la suma de utilidades obtenidas por cada tipo de servicio registrado. | @Vinni | Lorenzo |
| RQ-15 | El sistema debe calcular automáticamente la comisión del instalador correspondiente al 25% de la utilidad generada por cada servicio realizado, permitiendo consultar el total acumulado para el pago semanal de cada instalador. | @Vinni | Lorenzo |
| RQ-16 | El sistema debe permitir visualizar el total de ingresos generados por día, mostrando los servicios realizados y el monto total recibido para facilitar el control diario del flujo de caja. | @Vinni | Lorenzo |