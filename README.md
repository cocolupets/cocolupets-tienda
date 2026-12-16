# 🐾 Cocolupets Cloud — Plataforma E-Commerce & Gestión Comercial Omnicanal

Solución web en la nube desarrollada como proyecto productivo para el programa **Técnico en Programación de Aplicaciones y Servicios para la Nube (SENA)**. Digitaliza el catálogo comercial, la captación de pedidos por WhatsApp y el control financiero de inventario y ventas de una Pyme del sector mascotas en Bogotá, Colombia.

---

## 🌐 Enlaces de Producción
- **Tienda Pública (Vitrina Comercial):** `https://github.io`
- **Panel Administrativo (Gestión Privada):** `https://github.io`
- **Manual de Operación:** Ver [`MANUAL_USUARIO.md`](./MANUAL_USUARIO.md)

---

## 🏗️ Arquitectura Cloud (Serverless)
El sistema implementa una arquitectura desacoplada sin servidores dedicados (*Serverless*), logrando **costo operativo $0**, alta disponibilidad y despliegue continuo:

- **Frontend & Hosting Estático (GitHub Pages):** Aplicaciones Single-Page responsivas (`index.html` y `admin.html`) desarrolladas en HTML5, CSS3 y JavaScript moderno (ES6+), alojadas bajo organización corporativa en GitHub.
- **Backend as a Service & Base de Datos (Supabase / PostgreSQL):**
  - **PostgreSQL Relacional:** Tablas `productos`, `ventas` y `detalle_ventas` con integridad referencial (`ON DELETE CASCADE`).
  - **Seguridad Row Level Security (RLS):** Políticas granulares que permiten lectura pública del catálogo activo y restringen escritura, edición y consulta financiera únicamente a usuarios autenticados.
  - **Autenticación (Supabase Auth):** Control de acceso mediante tokens JWT (`Bearer`) para el módulo administrativo.
  - **Almacenamiento Multimedia (Supabase Storage):** Bucket público `productos` para alojamiento optimizado de fotografías de artículos.
- **Integración Omnicanal (Social Commerce):** Conexión directa mediante APIs de URL hacia **WhatsApp Business**, **Instagram**, **Facebook** y **TikTok**.

---

## 🚀 Funcionalidades Principales

### 1. Vitrina Pública (`index.html`)
- Catálogo dinámico conectado en tiempo real a PostgreSQL (oculta automáticamente productos agotados).
- Filtrado instantáneo por categorías y buscador predictivo por nombre o descripción.
- Insignias promocionales automáticas (`🔥 OFERTA` con precio comparativo tachado) y alertas de stock bajo (`🔥 ¡Últimas unidades!`).
- Carrito de compras interactivo con controles de cantidad (`+` / `-`), botón vaciar carrito, notificaciones emergentes (*Toast*), calculadora de tarifas de domicilio por zona y botón de respaldo para copiar el resumen al portapapeles.
- Generación automática de pedidos estructurados hacia WhatsApp Business y botón flotante de asesoría rápida (`💬 ¿Ayuda?`).

### 2. Panel Administrativo (`admin.html`)
- Tablero ejecutivo con 4 KPIs en tiempo real: **Ventas Hoy**, **Ventas del Mes**, **Total de Productos** y **Alerta de Stock Bajo (`<3`)** con banner preventivo de reposición.
- Gestión integral de inventario (CRUD): creación de productos con subida directa de fotografías a la nube, edición rápida de precio y descripción (`PATCH`), ajuste unitario (`+1`), buscador interno en tiempo real y cálculo de **Capital en Bodega (COP)**.
- Módulo transaccional de ventas con descuento automático de inventario y función de **Anulación (`↩️ Anular`)** con reversión automática de unidades al stock.
- Analítica comercial: **Gráfica de Rendimiento por Canal** (*Instagram, Facebook, WhatsApp, Punto físico*), **Ranking Top 5 Productos Más Vendidos**, filtros multicriterio por fecha/canal y exportación contable en formato **Excel/CSV (`UTF-8 BOM`)**.

---

## 👨‍💻 Autoría y Formación
- **Desarrollador:** Carlos Vargas (`@ingcarlosvar`)
- **Programa:** Técnico en Programación de Aplicaciones y Servicios para la Nube — **SENA**
- **Año:** 2026
