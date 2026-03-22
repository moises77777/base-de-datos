# 🗄️ Base de Datos - Panadería Valencia

Base de datos completa del sistema de panadería con migraciones, seeders y estructura completa.

## 📋 Estructura de la Base de Datos

### 🏠 Tablas Principales

#### **users** - Usuarios del Sistema
- `id` - Identificador único
- `name` - Nombre completo del usuario
- `email` - Correo electrónico
- `username` - Nombre de usuario para login
- `password` - Contraseña encriptada
- `role` - Rol (jefe, cajera)
- `created_at`, `updated_at` - Timestamps

#### **empleados** - Información de Empleados
- `id_empleado` - ID primario
- `nombre_empleado` - Nombre completo
- `rol` - Puesto en la panadería
- `fecha_ingreso` - Fecha de contratación
- `user_id` - Relación con users
- `created_at`, `updated_at` - Timestamps

#### **info_empleados** - Datos Adicionales de Empleados
- `id_info` - ID primario
- `id_empleado` - Relación con empleados
- `salario` - Salario mensual
- `telefono` - Teléfono de contacto
- `direccion` - Dirección completa
- `fecha_contratacion` - Fecha oficial
- `estado` - Estado actual (activo, vacaciones, etc)
- `created_at`, `updated_at` - Timestamps

#### **clientes** - Clientes de la Panadería
- `id_cliente` - ID primario
- `nombre` - Nombre del cliente
- `telefono` - Teléfono (opcional)
- `direccion` - Dirección (opcional)
- `created_at`, `updated_at` - Timestamps

#### **producto** - Productos de Panadería
- `id_pan` - ID primario
- `nombre_pan` - Nombre del producto
- `precio` - Precio de venta
- `stock_disponible` - Unidades en inventario
- `imagen` - Foto del producto
- `created_at`, `updated_at` - Timestamps

#### **materia_prima** - Materias Primas
- `id_materia_prima` - ID primario
- `nombre_materia` - Nombre del ingrediente
- `unidad_fija` - Unidad de medida
- `stock_actual` - Cantidad disponible
- `fecha_ingreso` - Fecha de entrada al inventario
- `created_at`, `updated_at` - Timestamps

#### **compras** - Compras de Materias Primas
- `id_compra` - ID primario
- `fecha_compra` - Fecha de la compra
- `id_empleado` - Empleado que realizó la compra
- `total_compra` - Monto total
- `notas` - Observaciones
- `created_at`, `updated_at` - Timestamps

#### **ventas** - Ventas Realizadas
- `id_venta` - ID primario
- `fecha_venta` - Fecha y hora
- `id_cliente` - Cliente que compró
- `id_empleado` - Cajera que atendió (nullable)
- `total_venta` - Monto total
- `metodo_pago` - Forma de pago
- `created_at`, `updated_at` - Timestamps

#### **detalle_venta** - Detalles de cada Venta
- `id_detalle` - ID primario
- `id_venta` - Relación con ventas
- `id_pan` - Producto vendido
- `cantidad` - Unidades vendidas
- `precio_unitario` - Precio al momento de venta
- `subtotal` - Cantidad × Precio
- `created_at`, `updated_at` - Timestamps

## 🔗 Relaciones entre Tablas

```
users (1) → (1) empleados
empleados (1) → (1) info_empleados
empleados (N) → (N) ventas
clientes (N) → (N) ventas
ventas (1) → (N) detalle_venta
producto (N) → (N) detalle_venta
materia_prima (N) → (N) compras
empleados (N) → (N) compras
```

## 📊 Datos de Ejemplo (Seeders)

### Usuarios por Defecto
- **Jefe:** `jefe` / `jefe123`
- **Cajera:** `cajera` / `cajera123`

### Datos Iniciales
- 12+ Clientes de ejemplo
- 18+ Productos variados
- 22+ Materias primas
- 14+ Empleados con información completa
- 11+ Compras registradas

## 🚀 Instalación de la Base de Datos

### 1. Importar en MySQL
```sql
-- Crear base de datos
CREATE DATABASE panaderia CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- Usar la base de datos
USE panaderia;
```

### 2. Ejecutar Migraciones
Las migraciones están en el directorio `database/migrations/` y se ejecutan con:
```bash
php artisan migrate
```

### 3. Poblar Datos
```bash
php artisan db:seed
```

## 📁 Archivos de la Base de Datos

### Migraciones Principales
- `create_users_table.php` - Sistema de autenticación
- `create_empleados_table.php` - Datos de empleados
- `create_info_empleados_table.php` - Info adicional empleados
- `create_clientes_table.php` - Registro de clientes
- `create_producto_table.php` - Catálogo de productos
- `create_materia_prima_table.php` - Inventario de materias primas
- `create_compras_table.php` - Registro de compras
- `create_ventas_table.php` - Control de ventas
- `create_detalle_venta_table.php` - Detalles de ventas

### Seeders
- `UserSeeder.php` - Usuarios por defecto
- `DatabaseSeeder.php` - Todos los datos iniciales

## 🔧 Configuración Laravel

### Conexión (.env)
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=panaderia
DB_USERNAME=root
DB_PASSWORD=
```

### Modelo Eloquent - Ejemplo
```php
class Venta extends Model
{
    protected $table = 'ventas';
    protected $primaryKey = 'id_venta';
    
    public function cliente()
    {
        return $this->belongsTo(Cliente::class, 'id_cliente');
    }
    
    public function empleado()
    {
        return $this->belongsTo(Empleado::class, 'id_empleado');
    }
    
    public function detalles()
    {
        return $this->hasMany(DetalleVenta::class, 'id_venta');
    }
}
```

## 📈 Consultas Útiles

### Ventas del Día
```sql
SELECT COUNT(*) as total_ventas, SUM(total_venta) as monto_total
FROM ventas 
WHERE DATE(fecha_venta) = CURDATE();
```

### Productos con Bajo Stock
```sql
SELECT nombre_pan, stock_disponible 
FROM producto 
WHERE stock_disponible < 10;
```

### Clientes Frecuentes
```sql
SELECT c.nombre, COUNT(v.id_venta) as total_compras
FROM clientes c
LEFT JOIN ventas v ON c.id_cliente = v.id_cliente
GROUP BY c.id_cliente, c.nombre
ORDER BY total_compras DESC
LIMIT 10;
```

## 🔒 Seguridad de Datos

### Encriptación
- Contraseñas con `bcrypt`
- Tokens CSRF activados
- Validaciones de entrada

### Integridad Referencial
- Claves foráneas bien definidas
- Relaciones con `onDelete('cascade')`
- Índices optimizados

## 📊 Reportes Disponibles

### Reportes de Ventas
- Ventas diarias/semanales/mensuales
- Productos más vendidos
- Clientes frecuentes
- Métodos de pago populares

### Reportes de Inventario
- Stock actual de productos
- Materias primas por agotarse
- Valor total del inventario

### Reportes de Empleados
- Ventas por cajera
- Compras por empleado
- Horarios de trabajo

---

**🗄️ Esta base de datos está diseñada para soportar todas las operaciones de una panadería moderna, con escalabilidad y seguridad incorporadas.**
