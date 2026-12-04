# Arquitectura del Proyecto "Nosotros"

## 1. Visión General
Este proyecto es un E-commerce (tienda online) para la marca de cuidado personal masculino "Nosotros". Se construirá bajo una arquitectura desacoplada (Frontend y Backend separados) utilizando un Monorepo para facilitar el mantenimiento.

## 2. Stack Tecnológico
- **Frontend:** React + Vite + Tailwind CSS.
- **Backend:** Node.js + Express.
- **Base de Datos:** PostgreSQL.
- **ORM:** Prisma (para interactuar con la BD sin escribir SQL a mano).
- **Autenticación:** JWT (JSON Web Tokens).
- **Emails Transaccionales:** Resend.

## 3. Estructura de Capas del Backend
El backend seguirá el patrón de arquitectura en capas para separar responsabilidades:
1. **Routes:** Define las URLs (ej. `GET /productos`).
2. **Controllers:** Maneja las peticiones HTTP y valida datos básicos.
3. **Services:** Contiene la lógica de negocio (ej. calcular total de compra).
4. **Repositories:** Única capa que habla con la base de datos.

## 4. Modelo de Datos
El proyecto cuenta con 9 tablas principales: Usuarios, Direcciones, Categorias, Productos, Carrito, Detalle_Carrito, Pedidos, Detalle_Pedido y Pagos.
*(Ver el archivo schema.sql para el detalle técnico).*