# 🐾 Manual de Usuario y Operación - Cocolupets Cloud

## 1. Enlaces Oficiales de la Plataforma
- **Tienda Pública (Clientes):** `https://github.io`
- **Panel Administrativo (Privado):** `https://github.io`

## 2. Guía para la Tienda Pública (Experiencia del Cliente)
1. **Exploración y Búsqueda:** El cliente puede filtrar por categorías (*Alimento, Accesorios, Higiene, Ofertas y Snacks*) o escribir en el buscador superior.
2. **Etiquetas de Oferta y Stock:** Los productos promocionales muestran la insignia `🔥 OFERTA` con precio comparativo, y los artículos con 3 o menos unidades muestran alerta de últimas unidades.
3. **Carrito y Cálculo de Domicilio:** Al agregar productos, el cliente ajusta cantidades (`+` / `-`), selecciona modalidad de entrega (*Recoger en tienda* o *Domicilio por zona*) y envía su pedido desglosado directo al WhatsApp comercial.

## 3. Guía del Panel Administrativo (`admin.html`)
1. **Inicio de Sesión Seguro:** Ingresar con el correo y contraseña autorizados en Supabase Auth.
2. **Registro de Ventas (`💰 Registrar Venta`):** Seleccionar producto, cantidad, canal de origen (*Instagram, Facebook, WhatsApp, Punto físico*) y cliente. El sistema descuenta automáticamente el stock y actualiza las métricas del día, del mes y la gráfica por canal.
3. **Anulación de Ventas (`↩️ Anular`):** En el historial de ventas, al anular una transacción errónea, el sistema devuelve automáticamente las unidades al inventario.
4. **Gestión de Inventario (`📦 Nuevo Producto`):** Permite subir productos con fotografía real, editar precio y descripción (`✏️`), sumar unidades (`+1`), filtrar el inventario en tiempo real y exportar reportes a Excel/CSV (`📥`).
