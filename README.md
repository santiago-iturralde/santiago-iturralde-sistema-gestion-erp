# 🏭 Sistema de Gestión Integral (ERP SaaS) para Talleres y Comercios

> **Plataforma cloud-native de gestión de recursos empresariales con soporte bi-monetario (USD/VES) y sincronización en tiempo real.**

![Project Status](https://img.shields.io/badge/Status-Production%20%28Private%29-blue)
![Tech Stack](https://img.shields.io/badge/Stack-React%20%7C%20TypeScript%20%7C%20Node.js%20%7C%20PostgreSQL-007acc)
![Deployment](https://img.shields.io/badge/Deploy-Render-black)
![License](https://img.shields.io/badge/License-Proprietary-red)

## 📖 Sobre el Proyecto
Este sistema fue desarrollado como una solución a medida para la transformación digital de un comercio minorista/taller. El desafío principal fue migrar una operación manual a una arquitectura **100% en la nube**, eliminando la dependencia de servidores locales y permitiendo la gestión remota.

Se implementó una lógica de negocios robusta para manejar la inestabilidad cambiaria, permitiendo cobros y reportes en múltiples monedas.

**⚠️ Nota:** *Este es un software comercial activo y el código fuente es propiedad intelectual reservada. Este repositorio sirve como demostración técnica de la arquitectura, stack tecnológico y funcionalidades implementadas.*

## 🚀 Arquitectura y Stack Tecnológico

La solución utiliza una arquitectura desacoplada (Frontend separado del Backend) desplegada en **Render**, garantizando alta disponibilidad y CI/CD (Integración y Despliegue Continuo).

| Componente | Tecnología | Descripción |
|------------|------------|-------------|
| **Frontend** | **React + Vite (TypeScript)** | SPA (Single Page Application) optimizada para rendimiento. Uso de `Axios` con interceptores para manejo de APIs. |
| **Backend** | **Node.js / Express** | API RESTful con arquitectura de capas (Controllers, Services, Models). |
| **Database** | **PostgreSQL (Cloud)** | Base de datos relacional alojada en la nube para persistencia segura y accesible desde cualquier ubicación. |
| **DevOps** | **Render & Git Flow** | Pipeline de despliegue automático desde rama `main`, con gestión estricta de variables de entorno (`.env`) para separar Producción de Desarrollo. |

## ✨ Principales Módulos Implementados

### 1. 💵 Sistema Financiero Bi-Monetario (Multi-Currency)
* **Conversión en Tiempo Real:** Cálculo dinámico de precios basado en la tasa de cambio del día (USD a Moneda Local).
* **Histórico de Tasas:** Registro de la cotización del dólar al momento exacto de cada transacción para garantizar integridad en los reportes contables.
* **Caja Chica y Arqueo:** Control de ingresos/egresos en ambas monedas.

### 2. 📦 Gestión de Inventario y Ventas
* **Control de Stock:** Altas, bajas y modificaciones con validaciones de seguridad.
* **Punto de Venta (POS):** Interfaz ágil para la carga de ventas, cálculo de totales y emisión de comprobantes.
* **Panel de Control:** Dashboard con métricas clave de rendimiento del negocio.

### 3. 🛡️ Seguridad y Arquitectura
* **Manejo de Entornos:** Configuración segura de variables de entorno para proteger credenciales de base de datos (evitando hardcoding).
* **Autenticación:** Sistema de Login seguro.
* **Protección de Datos:** Conexiones encriptadas a la base de datos PostgreSQL.

## 📸 Galería del Sistema

> *Capturas de pantalla del entorno de producción.*

**Dashboard Principal**
<img width="1919" height="1079" alt="ferreteria_cover" src="https://github.com/user-attachments/assets/53822516-51f0-4b75-ad3b-19e38aa5dc2f" />

**Punto de Venta (POS) con Conversión**
<img width="1919" height="1079" alt="seccion_ventas" src="https://github.com/user-attachments/assets/4ead6af8-01ed-4916-b1f4-90006ecab545" />

**Compras de mercaderia**
<img width="1919" height="1079" alt="seccion_compras" src="https://github.com/user-attachments/assets/e34249d1-73a1-4e18-82fa-884302985bb7" />

**Divisas**
<img width="1919" height="1079" alt="seccion_divisasERP" src="https://github.com/user-attachments/assets/a6b4362e-fd25-48f2-851c-0bba8c96aa7c" />


**Inventario**
<img width="1919" height="1079" alt="seccion_productos" src="https://github.com/user-attachments/assets/b61bc29b-1dd0-4263-b7a6-9f65b0666d0b" />



---
### 👨‍💻 Contacto para Demo Técnica
¿Te interesa conocer más sobre la arquitectura o ver una demo en vivo?

📧 [iturraldeariel61@gmail.com](mailto:iturraldeariel61@gmail.com)
🔗 [Mi LinkedIn](https://www.linkedin.com/in/santiago-iturralde-54969b189)
