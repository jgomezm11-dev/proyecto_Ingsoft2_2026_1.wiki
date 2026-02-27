GENERALIDADES

## Descripción

El proyecto **WRAP HOUSE – Sistema de Gestión Contable y Operativa** es una aplicación web desarrollada en red local, orientada al control financiero y organización operativa del negocio Wrap House, especializado en diseño y protección para motocicletas y vehículos.

Actualmente el negocio lleva la contabilidad de forma manual, lo que impide conocer con precisión:

* La utilidad real por servicio
* El flujo de dinero diario
* Las comisiones del instalador
* Los gastos generales
* El estado del inventario
* La organización de citas

El sistema permitirá centralizar toda la información financiera y operativa en una sola plataforma, optimizando la toma de decisiones y permitiendo el crecimiento estructurado del negocio.

### Objetivos del sistema

1. Control financiero completo.
2. Organización operativa del taller.
3. Automatización de cálculo de utilidades y comisiones.
4. Gestión de inventario por metros y centímetros.
5. Organización de citas en calendario visual.
6. Generación de reportes semanales y mensuales.

### Alcance

El sistema será de uso interno y funcionará en red local.
Inicialmente tendrá un único usuario principal: el administrador.

---

# 📊 ANÁLISIS

## Requisitos Funcionales

### 1. Gestión de Vehículos

El sistema debe permitir:

* Registrar tipo (Moto / Carro)
* Placa
* Marca
* Modelo
* Cilindraje (si aplica)
* Asociar el vehículo a un cliente
* Guardar historial completo de servicios realizados

---

### 2. Gestión de Clientes

Debe permitir registrar y almacenar:

* Nombre completo
* Teléfono
* Cédula
* Dirección

Un cliente puede tener múltiples vehículos.

---

### 3. Gestión de Servicios

Servicios principales:

* Diseño para motos
* PPF brillante
* PPF mate
* Grab Wrap parcial
* Kits PPF

El sistema debe:

* Registrar tipo de servicio
* Registrar precio
* Registrar costo de material
* Calcular utilidad bruta automáticamente
* Calcular utilidad neta automáticamente
* Calcular comisión del instalador (25% variable según servicio)

---

### 4. Gestión Financiera

El sistema debe:

* Registrar ingresos por servicio
* Diferenciar ingresos por tipo de servicio
* Registrar gastos generales:

  * Arriendo
  * Herramientas
  * Materiales
  * Servicios públicos
* Calcular utilidad bruta
* Calcular utilidad neta
* Generar reporte diario
* Generar reporte mensual
* Calcular automáticamente el pago semanal del instalador
* Permitir registrar adelantos de salario
* Mostrar cuánto se debe pagar a cada empleado

---

### 5. Sistema de Citas

Debe incluir:

* Calendario visual por días
* Capacidad de 5 a 7 motos por día
* Visualización de citas programadas
* Marcar como:

  * Agendada
  * Finalizada
  * No asistió
  * Reagendada
* Registro del motivo si no asistió

---

### 6. Inventario

Materiales controlados:

* Vinilo reflectivo
* Vinilo normal
* PPF brillante
* PPF mate
* Herramientas

Debe permitir:

* Registrar metros iniciales manualmente
* Registrar compra de nuevo material
* Descontar centímetros utilizados manualmente por servicio
* Generar alerta de inventario bajo
* Historial de movimientos de inventario

---

### 7. Roles

Se definen dos roles:

* Administrador (control total)
* Instalador (solo registro operativo, no acceso financiero)

---

### 8. Historial del Sistema

El sistema debe registrar:

* Fecha de modificación
* Última actualización realizada
* Registro de cambios en datos importantes

---

## Requisitos No Funcionales

* Desarrollo en Laravel.
* Funcionamiento en red local.
* Respaldo automático en la nube.
* Interfaz moderna con colores corporativos negro y verde.
* Dashboard analítico con gráficos.
* Sistema estable y de carga rápida.

---

# 👤 HISTORIAS DE USUARIO

### Historia 1 – Control de Ganancia

Como administrador
quiero ver cuánto gano por cada moto
para conocer la utilidad real del negocio.

---

### Historia 2 – Servicio Más Rentable

Como administrador
quiero visualizar qué servicio genera más utilidad
para enfocar el crecimiento en ese servicio.

---

### Historia 3 – Pago del Instalador

Como administrador
quiero que el sistema calcule automáticamente el 25% de comisión
para pagar correctamente al instalador cada semana.

---

### Historia 4 – Control Diario

Como administrador
quiero ver cuánto dinero entra cada día
para llevar control del flujo de caja.

---

### Historia 5 – Organización de Citas

Como administrador
quiero agendar motos en un calendario visual
para organizar el trabajo diario del taller.

---

### Historia 6 – Control de Inventario

Como administrador
quiero que el sistema descuente automáticamente los centímetros usados
para evitar pérdidas de material y controlar el stock.

---

# 🎨 DISEÑO

## Arquitectura

* Backend: Laravel
* Base de datos: MySQL
* Aplicación web en red local
* Respaldo automático en la nube

---

## Dashboard Principal

Debe mostrar:

* Total ventas del día
* Utilidad bruta del día
* Utilidad neta del día
* Trabajos en proceso
* Citas próximas
* Gráfico de ingresos mensuales
* Servicios más vendidos
* Alertas de inventario bajo
* Buscador por placa
* Botón rápido “Nueva Moto”

---

## Estilo Visual

* Colores: Negro y Verde
* Diseño moderno tipo taller automotriz
* Interfaz limpia y analítica
* Gráficos dinámicos

---

# 🔥 CONCLUSIÓN ESTRATÉGICA

Este sistema no es solo contable.
Es una herramienta de estructuración empresarial que permitirá:

* Saber exactamente cuánto gana Wrap House
* Saber cuánto produce cada servicio
* Saber cuánto produce cada empleado
* Organizar operaciones
* Preparar el negocio para crecimiento