# Gestor de Contraseñas Seguro (CLI)

Este proyecto consiste en una aplicación de línea de comandos (CLI) para gestionar contraseñas de manera segura. Incluye funcionalidades para almacenar, recuperar y eliminar contraseñas, todo ello cifrado y protegido por una clave maestra.

## Características principales

- Autenticación con clave maestra.
- Guardado de contraseñas cifradas (AES, Fernet, etc.).
- Recuperación y visualización segura por terminal.
- Eliminación de registros.

## Seguridad implementada

- Cifrado simétrico
- Almacenamiento seguro en archivo local (base de datos encriptada)
- Hash de clave maestra con salt
- Manejo de errores y protección frente a accesos indebidos
- Carga y descarga de base de datos en la nube (Google Drive)

## Código fuente

[`Ciberseguridad/GestorClaves/`](../tree/main/Ciberseguridad/GestorClaves)

## Tecnologías

- Lenguaje Python
- Librería `cryptography`
- CLI personalizada
