# Referencia de la API

🇬🇧 [View in English](API-Reference)

## Descripción General

El Simulador de Distribución de Señal proporciona una API RESTful para interactuar con el sistema. Todos los endpoints devuelven respuestas JSON y aceptan cargas útiles JSON cuando corresponde.

## URL Base

- Desarrollo: `http://localhost:8082/BuildingSignalSimulator`
- Producción: `http://tu-servidor/BuildingSignalSimulator`

## Autenticación

Actualmente, la API no requiere autenticación. Esto puede cambiar en versiones futuras.

## Endpoints

### Tipos de Señal

#### Obtener Tipos de Señal
Recupera todos los tipos de señal disponibles y sus márgenes de calidad.

```http
GET /signal-types
```

**Respuesta**
```json
[
  {
    "type": "Nombre del Tipo de Señal",
    "min": valor_nivel_minimo,
    "max": valor_nivel_maximo
  }
]
```

### Componentes

#### Listar Componentes por Tipo
Obtiene una lista de modelos de componentes para un tipo específico.

```http
GET /components?type={type}
```

**Parámetros**
- `type` (requerido): Uno de `coaxial`, `derivador`, `distribuidor`, o `toma`

**Respuesta**
```json
["modelo1", "modelo2", "modelo3"]
```

#### Obtener Detalles de Componente
Obtiene información detallada sobre un componente específico.

```http
GET /components?type={type}&model={model}
```

**Parámetros**
- `type` (requerido): Uno de `coaxial`, `derivador`, `distribuidor`, o `toma`
- `model` (requerido): El nombre del modelo del componente

**Ejemplos de Respuesta**

*Cable Coaxial*
```json
{
    "costo": 0.0,
    "atenuacion_470mhz": 0.0,
    "atenuacion_694mhz": 0.0
}
```

*Derivador*
```json
{
    "costo": 0.0,
    "atenuacion_derivacion": 0.0,
    "atenuacion_paso": 0.0,
    "directividad": 0.0,
    "desacoplo": 0.0,
    "perdidas_retorno": 0.0
}
```

*Distribuidor*
```json
{
    "costo": 0.0,
    "numero_salidas": 0,
    "atenuacion_distribucion": 0.0,
    "desacoplo": 0.0,
    "perdidas_retorno": 0.0
}
```

*Toma*
```json
{
    "costo": 0.0,
    "atenuacion": 0.0,
    "desacoplo": 0.0
}
```

#### Agregar Nuevo Componente
Agrega un nuevo componente al sistema.

```http
POST /components
```

**Cuerpo de la Solicitud**
```json
{
    "type": "tipo_componente",
    "modelo": "nombre_modelo",
    "costo": 0.0,
    "properties": {
        // Propiedades específicas del componente
    }
}
```

**Respuesta**
```json
{
    "success": "Componente agregado exitosamente"
}
```

### Configuraciones

#### Listar Configuraciones
Obtiene todas las configuraciones disponibles.

```http
GET /configurations
```

**Respuesta**
```json
[
    {
        "id_configuraciones": "id_config",
        "nombre": "Nombre de la Configuración",
        "nivel_cabecera": 95.0,
        "num_pisos": 5,
        "costo_total": 0.0,
        "fecha_creacion": "2024-03-20 12:00:00",
        "usuario_creacion": "admin",
        "fecha_modificacion": "2024-03-20 12:00:00",
        "usuario_modificacion": "admin"
    }
]
```

#### Agregar Nueva Configuración
Crea una nueva configuración.

```http
POST /configurations
```

**Cuerpo de la Solicitud**
```json
{
    "nombre": "Nombre de la Configuración",
    "nivel_cabecera": 95.0,
    "num_pisos": 5
}
```

**Respuesta**
```json
{
    "success": "Configuración agregada exitosamente",
    "id": "id_configuracion"
}
```

#### Actualizar Configuración
Actualiza una configuración existente.

```http
PUT /configurations
```

**Cuerpo de la Solicitud**
```json
{
    "id_configuraciones": "id_config",
    "nombre": "Nuevo Nombre",
    "nivel_cabecera": 95.0,
    "num_pisos": 5
}
```

**Respuesta**
```json
{
    "success": "Configuración actualizada exitosamente"
}
```

#### Eliminar Configuración
Elimina una configuración existente.

```http
DELETE /configurations
```

**Cuerpo de la Solicitud**
```json
{
    "id_configuraciones": "id_config"
}
```

**Respuesta**
```json
{
    "success": "Configuración eliminada exitosamente"
}
```

### Cálculo de Señal

#### Calcular Niveles de Señal
Calcula y valida los niveles de señal para cada piso.

```http
POST /calculate
```

**Cuerpo de la Solicitud**
```json
{
    "num_pisos": 5,
    "nivel_cabecera": 95.0,
    "tipo_senal": "tipo_senal",
    "components": [
        {
            "type": "derivador",
            "model": "DER-2",
            "floor": 1
        },
        {
            "type": "coaxial",
            "model": "RG-6",
            "floor": 1
        },
        {
            "type": "toma",
            "model": "TOMA-1",
            "floor": 1
        }
    ]
}
```

**Respuesta**
```json
{
    "levels": [
        {
            "floor": 1,
            "level": 85.5,
            "status": "OK"
        }
    ],
    "total_cost": 150.75,
    "is_valid": true
}
```

## Manejo de Errores

Todos los endpoints siguen un formato de respuesta de error consistente:

```json
{
    "error": true,
    "message": "Descripción del error",
    "code": "CODIGO_ERROR"
}
```

Códigos de error comunes:
- `INVALID_PARAMETER`: Parámetro de solicitud inválido
- `COMPONENT_NOT_FOUND`: Componente no encontrado
- `CONFIGURATION_NOT_FOUND`: Configuración no encontrada
- `DATABASE_ERROR`: Error en la operación de base de datos
- `VALIDATION_ERROR`: Error en la validación de entrada

## Límites de Tasa

Actualmente, no hay límites de tasa implementados. Esto puede cambiar en versiones futuras.

## Versionado

La API está actualmente en v1. La versión no está incluida en la ruta URL pero puede estarlo en futuras versiones.

## Mejores Prácticas

1. Siempre especificar el tipo de contenido en las solicitudes:
   ```
   Content-Type: application/json
   ```

2. Manejar errores apropiadamente verificando el código de estado de la respuesta y el mensaje de error.

3. Usar métodos HTTP apropiados para diferentes operaciones:
   - GET para recuperar datos
   - POST para crear nuevos recursos
   - PUT para actualizar recursos existentes
   - DELETE para eliminar recursos

4. Incluir todos los parámetros requeridos en las solicitudes para evitar errores de validación.

## Ejemplos

### Flujo Completo de Configuración

1. Crear una nueva configuración:
```bash
curl -X POST http://localhost:8082/BuildingSignalSimulator/configurations \
  -H "Content-Type: application/json" \
  -d '{
    "nombre": "Edificio A",
    "nivel_cabecera": 95.0,
    "num_pisos": 5
  }'
```

2. Agregar componentes a los pisos:
```bash
curl -X POST http://localhost:8082/BuildingSignalSimulator/calculate \
  -H "Content-Type: application/json" \
  -d '{
    "num_pisos": 5,
    "nivel_cabecera": 95.0,
    "tipo_senal": "TDT",
    "components": [
      {
        "type": "derivador",
        "model": "DER-2",
        "floor": 1
      }
    ]
  }'
``` 