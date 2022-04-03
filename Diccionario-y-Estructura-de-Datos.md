# Diccionario y Estructura de Datos

## Diccionario

### Empresa
| Empresa        | Fecha:                                                                                                     | 01/04/22     |
| --------------------- | ---------------------------------------------------------------------------------------------------------- | ------------ |
| Descripción:          | Tabla que define a la empresa                                                                              |
| Campo                 | Tamaño                                                                                                     | Tipo de dato | Clave | Descripción |
| idEmpresa             | 10                                                                                                         | Entero       | PK | Es el ID de la Empresa |
| Nombre de Empresa     | 45                                                                                                         | String       | NOT NULL | Nombre = String(45) |
    
### Cuenta
| Cuenta         | Fecha:                                                                                                     | 01/04/22     |
| --------------------- | ---------------------------------------------------------------------------------------------------------- | ------------ |
| Descripción:          | Tabla que representa a una cuenta de una empresa, la cuenta puede tener una cuenta padre y una cuenta hijo |
| Campo                 | Tamaño                                                                                                     | Tipo de dato | Clave | Descripción |
| idCuenta              | 10                                                                                                         | Entero       | PK | Es el ID de Cuenta |
| Código                | 7                                                                                                          | String       | NOT NULL | Código = String(7) |
| Saldo Inicial         | 8                                                                                                          | Float(8, 2)  | NOT NULL | Saldo Inicial = Float(8, 2) |
| Nombre de Cuenta      | 45                                                                                                         | String       | NOT NULL | Nombre = String(45) |
| Tipo                  | 1                                                                                                          | String       | NOT NULL | Tipo = String(1) |
| Cuenta Padre          | 1                                                                                                          | CUENTA       | FK | Cuenta Padre = \[CUENTA\] |
   
### Movimiento
| Movimiento     | Fecha:                                                                                                     | 01/04/22     |
| --------------------- | ---------------------------------------------------------------------------------------------------------- | ------------ |
| Descripción:          | Tabla que representa al movimiento de una cuenta                                                           |
| Campo                 | Tamaño                                                                                                     | Tipo de dato | Clave | Descripción |
| idMovimiento          | 10                                                                                                         | Entero       | PK | Es el ID de Movimiento |
| Fecha del Movimiento  | 1                                                                                                          | Date         | NOT NULL | Fecha del Movimiento = Date() |
| Tipo                  | 10                                                                                                         | String       | NOT NULL | Tipo = String(10) |
| Concepto              | 45                                                                                                         | String       | NOT NULL | Concepto = String(45) |
| Cargo                 | 8                                                                                                          | Float(8, 2)  |  | Cargo = \[Float(8, 2)\] |
| Abono                 | 8                                                                                                          | Float(8, 2)  |  | Abono = \[Float(8, 2)\] |
| Cuenta                | 1                                                                                                          | CUENTA       | FK | Cuenta = CUENTA |
   
### Usuario
| Usuario        | Fecha:                                                                                                     | 01/04/2022   |
| --------------------- | ---------------------------------------------------------------------------------------------------------- | ------------ |
| Descripción:          | Tabla que muestra las personas que an usado la cuenta y cuando                                             |
| Campo                 | Tamaño                                                                                                     | Tipo de dato | Clave | Descripción |
| idUsuario             | 10                                                                                                         | Entero       | PK | Es el ID de Usuario |
| Nombre de Usuario     | 45                                                                                                         | Nombre       |  | Nombre = String(45) |
| Contraseña Encriptada | 45                                                                                                         | Contraseña   |  | Contraseña= String(45) |
   
### Historial
| Historial      | Fecha:                                                                                                     | 01/04/2022   |
| --------------------- | ---------------------------------------------------------------------------------------------------------- | ------------ |
| Descripción:          | Tabla que muestra los cambios hechos por con los usuarios                                                  |
| Campo                 | Tamaño                                                                                                     | Tipo de dato | Clave | Descripción |
| idHistorial           | 10                                                                                                         | Entero       | PK | Es el ID del Historial |
| Fecha del Hecho       | 1                                                                                                          | Date         |  | Fecha del Hecho = Date |
| Usuario               | 10                                                                                                         | USUARIO      | FK | Es el Usuario |
| Tipo de Log           | 1                                                                                                          | TIPO DE LOG  |  | Tipo de Log = Cambio de base de datos | Generación de Balance General | Generación de Balanza de Comprobación | Generación de Estado de Resultados |
   

## Estructura de Datos (Modelo Entidad - Relación)
![Diccionario](https://drive.google.com/uc?export=view&id=1hSfDcJl82WQ8bpmPDXew5vk3gW2sa3Kb)