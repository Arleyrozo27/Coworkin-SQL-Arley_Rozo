# 🏢 CoworkingDB - Base de Datos

## 🎯 Objetivo del Proyecto

Diseñar y desarrollar una base de datos que administre eficientemente
todas las operaciones relacionadas con un espacio de coworking.\
El sistema permitirá gestionar usuarios, membresías, reservas de
espacios de trabajo (salas privadas, escritorios, salas de reuniones),
pagos, accesos y reportes financieros.\
La solución está pensada para ser **robusta, escalable y realista**,
reflejando el funcionamiento de un coworking moderno.

------------------------------------------------------------------------

## 📌 Descripción del Proyecto

Este proyecto implementa la base de datos **CoworkingDB**, diseñada para
cubrir los siguientes módulos principales: - **Usuarios y Empresas** →
administración de clientes individuales y corporativos.\
- **Membresías** → control de planes, duración, precios y renovaciones.\
- **Espacios de trabajo** → escritorios, oficinas privadas, salas de
reuniones y eventos.\
- **Reservas** → registro de reservas de espacios con control de
horarios y estados.\
- **Servicios adicionales** → internet premium, lockers, impresión,
café, etc.\
- **Pagos y Facturación** → manejo de métodos de pago, facturas y
reportes financieros.\
- **Accesos y Asistencia** → registros de entrada/salida por QR, RFID y
control de asistencia.

------------------------------------------------------------------------

## 🖥️ Requisitos del Sistema

-   **MySQL Server 8.0+**\
-   **Cliente SQL**: DBeaver o MySQL Workbench.\
-   Sistema operativo: Windows / Linux / macOS.\
-   (Opcional) **Git** para clonar el repositorio.

------------------------------------------------------------------------

## ⚙️ Instalación y Configuración

1.  **Clonar o descargar el proyecto**

    ``` bash
    git clone https://github.com/usuario/coworkingdb.git
    cd coworkingdb
    ```

2.  **Crear la base de datos y estructura**

    ``` sql
    SOURCE ddl.sql;
    ```

3.  **Cargar los datos iniciales**

    ``` sql
    SOURCE dml.sql;
    ```

4.  **Ejecutar scripts avanzados**

    -   Consultas → `consultas.sql`\
    -   Procedimientos → `procedimientos.sql`\
    -   Funciones → `funciones.sql`\
    -   Triggers → `triggers.sql`\
    -   Eventos → `eventos.sql`

------------------------------------------------------------------------

## 🗂️ Estructura de la Base de Datos

-   **Empresas** → datos de empresas clientes.\
-   **Usuarios** → personas que usan el coworking (pueden estar ligadas
    a empresas).\
-   **TipoMembresia / Membresias** → planes, estados y vigencia.\
-   **TipoEspacio / Espacios** → clasificación y disponibilidad de
    espacios.\
-   **Reservas / Reserva_Asistencia** → gestión de reservas y asistencia
    a las mismas.\
-   **Servicios / Usuario_Servicios** → contratación de servicios
    adicionales.\
-   **Pagos / Facturas / MetodoPago** → transacciones, facturación y
    control contable.\
-   **Access_Logs / Identificadores** → accesos por RFID/QR y
    validaciones de membresía.\
-   **AlertasStock** → alertas generadas automáticamente por triggers.

Las relaciones clave son:\
**Usuario → Membresía → Reserva → Pago → Factura**, con enlaces hacia
**Servicios y Accesos**.

------------------------------------------------------------------------

## 🔎 Ejemplos de Consultas

``` sql
-- Usuarios con membresías activas
SELECT u.nombre, u.apellidos, m.fecha_inicio, m.fecha_fin
FROM Membresias m
JOIN Usuarios u ON u.id = m.usuario_id
WHERE m.estado = 'Activa';

-- Espacios más reservados en el último mes
SELECT e.nombre, COUNT(r.id) AS total_reservas
FROM Reservas r
JOIN Espacios e ON e.id = r.espacio_id
WHERE r.fecha_inicio >= DATE_SUB(CURDATE(), INTERVAL 1 MONTH)
GROUP BY e.id
ORDER BY total_reservas DESC
LIMIT 5;

-- Ingresos por método de pago
SELECT mp.nombre, SUM(p.monto) AS total
FROM Pagos p
JOIN MetodoPago mp ON mp.id = p.metodo_pago_id
WHERE p.estado='Pagado'
GROUP BY mp.nombre;
```

------------------------------------------------------------------------

## ⚡ Procedimientos, Funciones, Triggers y Eventos

-   **Procedimientos** → automatizan reservas, pagos y renovaciones.\
-   **Funciones** → ejemplo: `fn_membresia_activa(usuario_id)` devuelve
    si un usuario tiene membresía vigente.\
-   **Triggers** → ejemplo: `trg_alerta_espacio` crea una alerta cuando
    un espacio se desactiva.\
-   **Eventos programados** → ejemplo: `ev_membresias_vencidas` marca
    como vencidas todas las membresías caducadas cada día.

------------------------------------------------------------------------

## 👥 Roles de Usuario y Permisos

Se definieron 5 roles principales en MySQL:\
1. **Administrador** → control total de la base de datos.\
2. **Recepcionista** → gestión de reservas, accesos y pagos.\
3. **Usuario** → puede consultar espacios, membresías y hacer reservas.\
4. **Contador** → acceso a facturación y reportes de pagos.\
5. **Soporte Técnico** → monitoreo de accesos y mantenimiento de
usuarios/espacios.

### Ejemplo en SQL:

``` sql
-- Crear roles
CREATE ROLE rol_admin, rol_recepcionista, rol_usuario, rol_contador, rol_soporte;

-- Permisos principales
GRANT ALL PRIVILEGES ON CoworkingDB.* TO rol_admin;
GRANT SELECT, INSERT, UPDATE ON Reservas, Access_Logs, Pagos TO rol_recepcionista;
GRANT SELECT, INSERT ON Reservas TO rol_usuario;
GRANT SELECT ON Facturas, Pagos TO rol_contador;
GRANT SELECT, UPDATE ON Usuarios, Espacios, Access_Logs TO rol_soporte;
```

