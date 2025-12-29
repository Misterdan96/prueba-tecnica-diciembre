# Gestión de sucursales

Aplicación web  que permite **crear, listar, editar y eliminar sucursales**, desarrollada como prueba técnica utilizando **React (TypeScript)**, **Node.js (Express)** y **MySQL**.

---

## Tecnologías utilizadas

### Frontend
- React
- TypeScript

- CSS

### Backend
- Node.js
- Express
- MySQL
- dotenv
- cors

---

## Requisitos

- Node.js (LTS)
- MySQL
- npm

---

## Base de datos

Crear la base de datos y la tabla:

```sql
CREATE DATABASE prueba_tecnica;
USE prueba_tecnica;

CREATE TABLE sucursales (
  id_sucursal INT AUTO_INCREMENT PRIMARY KEY,
  direccion VARCHAR(150) NOT NULL,
  telefono VARCHAR(20) NOT NULL,
  estado TINYINT(1) DEFAULT 1;
);

```
## Backend

Creación de proyecto node.js

El backend se ejecuta en:
http://localhost:3000
```
cd backend
npm install
node index.js

```
## Frontend

El frontend se ejecuta en: http://localhost:5173

```
cd frontend
npm install
npm run dev

```
Endpoints disponibles

GET  	/api/sucursales	        Listar sucursales

POST	/api/sucursales  	    Crear sucursal

PUT	    /api/sucursales/:id	    Editar sucursal

DELETE	/api/sucursales/:id 	Eliminar sucursal
