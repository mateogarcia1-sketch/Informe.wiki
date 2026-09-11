| Crear y verificar cuenta de usuario |
| ----------------------------------- |
| Como nuevo usuario quiero crear una cuenta con mis datos personales y verificar mi email para acceder a la aplicación y proteger mis datos |
| **Criterios de Aceptación:** |
|El usuario puede registrarse con email y contraseña |
| Se debe enviar un correo de verificación |
|La cuenta no está activa hasta verificar el email |
|Se valida que la contraseña cumpla requisitos de seguridad (mínimo 8 caracteres, mayúscula, número)|
|El email debe ser único en el sistema|

| Vincular una cuenta bancaria |
| ---------------------------- |
| Como usuario de la aplicación, quiero vincular mis cuentas bancarias existentes para centralizar mis movimientos financieros en un solo lugar |
| **Criterios de Aceptación:** |
| El usuario puede seleccionar su banco de una lista |
| Se proporciona un flujo de autenticación seguro (OAuth o credenciales encriptadas) |
| Se verifica correctamente la identidad del usuario en el banco |
| Después de vincular, se sincronizan automáticamente los últimos movimientos (últimos 90 días) |
| El usuario puede vincular múltiples cuentas |
| Se muestra un estado de conexión para cada cuenta vinculada |

| Registrar un gasto manualmente |
| ------------------------------ |
| Como usuario quiero registrar un gasto que realicé para mantener un registro completo de mis movimientos |
| **Criterios de Aceptación:** |
| El usuario puede ingresar monto, fecha, descripción y categoría |
| Las categorías disponibles son: Alimentación, Transporte, Entretenimiento, Servicios, Compras, Salud, Educación, Otros |
| Se puede agregar una descripción opcional |
| El gasto se registra inmediatamente y se refleja en el dashboard |
| El usuario puede editar o eliminar gastos registrados hace menos de 7 días |
| Se valida que el monto sea un número positivo |

| Registrar un ingreso manualmente |
| -------------------------------- |
| Como usuario quiero registrar un ingreso que recibí para tener un registro completo de mi flujo de dinero |
| **Criterios de Aceptación:** |
| El usuario puede ingresar monto, fecha, descripción y tipo de ingreso |
| Los tipos disponibles son: Salario, Freelance, Inversión, Transferencia, Otros |
| Se puede agregar una descripción opcional |
| El ingreso se registra inmediatamente |
| El usuario puede editar o eliminar ingresos registrados hace menos de 7 días |
| Se valida que el monto sea un número positivo |

| Ver dashboard con resumen financiero |
| ------------------------------------ |
| Como usuario quiero ver un resumen de mis finanzas en la pantalla principal para entender rápidamente mi situación financiera actual |
| **Criterios de Aceptación:** |
| Se muestra el saldo total consolidado de todas las cuentas |
| Se visualiza el ingreso total del mes actual |
| Se visualiza el gasto total del mes actual |
| Se muestra el saldo neto (ingresos - gastos) del mes |
| Se muestra un gráfico de distribución de gastos por categoría |
| Los datos se actualizan en tiempo real cuando se agregan nuevas transacciones |
| Se puede seleccionar el período a visualizar (última semana, mes, trimestre, año) |

| Filtrar y buscar transacciones |
| ------------------------------ |
| Como usuario quiero filtrar mis transacciones por fecha, categoría, tipo y monto para encontrar movimientos específicos rápidamente |
| **Criterios de Aceptación:** |
| El usuario puede buscar por descripción usando un buscador de texto |
| Se pueden aplicar múltiples filtros simultáneamente |
| Se puede filtrar por rango de fechas |
| Se puede filtrar por categoría (solo para gastos) |
| Se puede filtrar por tipo de ingreso |
| Se puede filtrar por rango de monto |
| Los resultados se actualizan en tiempo real |
| Se muestra el total de coincidencias encontradas |

| Usar el bot para registrar transacciones |
| ---------------------------------------- |
| Como usuario quiero usar un bot de IA para registrar mis gastos e ingresos con comandos de voz o texto para agilizar el registro sin necesidad de navegar por formularios |
| **Criterios de Aceptación:** |
| El bot entiende comandos como "Registra un gasto de $50 en alimentación" o "Anota que recibí $2000 de salario" |
| El bot puede aclarar información faltante mediante preguntas |
| Después de confirmar, el registro se crea automáticamente |
| El bot mantiene historial de la conversación en la sesión actual |
| El bot puede ejecutar búsquedas ("¿Cuánto gasté en transporte este mes?") |
| El bot puede generar resúmenes ("Dame un resumen de mis gastos") |

| Generar reportes mensuales |
| -------------------------- |
| Como usuario quiero generar un reporte de mis transacciones mensuales para hacer un análisis detallado de mis finanzas |
| **Criterios de Aceptación:** |
| Se puede descargar un PDF con el reporte del mes |
| El reporte incluye ingreso total, gasto total, saldo neto |
| Se incluye un desglose por categoría de gasto |
| Se incluye una comparación con el mes anterior |
| Se incluye un listado de las 10 mayores transacciones |
| Se puede generar reporte para cualquier mes anterior |
| El reporte incluye fecha de generación |

| Establecer límite de gasto |
| -------------------------- |
| Como usuario quiero establecer un límite de gasto mensual por categoría para controlar mis gastos y evitar excederme |
| **Criterios de Aceptación:** |
| El usuario puede establecer límites para cada categoría |
| Se muestra el porcentaje de gasto consumido para cada categoría |
| Cuando se alcanza el 80% del límite se envía una notificación |
| Cuando se supera el límite se envía una alerta |
| El usuario puede modificar los límites en cualquier momento |
| Los límites se resetean automáticamente cada mes |

| Visualizar notificaciones |
| ------------------------- |
| Como usuario quiero recibir notificaciones de eventos importantes en mis finanzas para estar siempre informado de cambios significativos |
| **Criterios de Aceptación:** |
| Se reciben notificaciones cuando se supera un límite de gasto |
| Se reciben notificaciones de nuevas transacciones en cuentas vinculadas |
| Se pueden configurar preferencias de notificación por tipo de evento |
| Las notificaciones se pueden recibir por email o en la aplicación |
| Se muestra un ícono de notificaciones no leídas |
| Las notificaciones antiguas (más de 30 días) se archivan automáticamente |