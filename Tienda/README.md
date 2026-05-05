# Trabajo Práctico Especial

## Integrantes

* Kevin Oviedo - [kevin@email.com](mailto:kevin@email.com)

---

## Temática del TPE

Sistema de gestión de productos organizados por categorías (e-commerce básico).

---

## Descripción

El sistema permite la visualización de productos agrupados por categorías.
El acceso al sitio es público para cualquier usuario que desee consultar los productos disponibles.

El usuario administrador posee permisos para:

* Crear productos
* Modificar productos
* Eliminar productos

---

## Modelo de Datos

Se definieron dos entidades principales:

### Categoría

* id_categoria (clave primaria)
* nombre
* descripcion

### Producto

* id_producto (clave primaria)
* nombre
* descripcion
* precio
* stock
* id_categoria (clave foránea)

---

## Relación entre entidades

Se establece una relación de tipo **1 a N**:

* Una categoría puede contener múltiples productos
* Un producto pertenece a una sola categoría

---

## Diagrama Entidad-Relación (DER)

El diagrama representa la relación entre las entidades Categoría y Producto.

Archivo adjunto en el repositorio: `der.png` o `der.pdf`

---

## Base de Datos

El código SQL que genera la base de datos fue exportado desde phpMyAdmin.

Archivo adjunto: `tienda.sql`

---






