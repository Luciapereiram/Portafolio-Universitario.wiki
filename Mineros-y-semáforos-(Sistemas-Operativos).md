# Sistema de Minería

Este proyecto implementa un sistema de "mineros" donde múltiples procesos compiten por resolver tareas específicas. Al completarla, reciben una recompensa. El sistema simula una dinámica tipo proof-of-work.

## Características principales

- Sincronización de procesos con semáforos.
- Asignación de tareas en zona crítica protegida.
- Control de concurrencia y condiciones de carrera.

## Código fuente

[`SistemasOperativos/SistemaMineria/`](../tree/main/SistemasOperativos/SistemaMineria)

## Tecnologías utilizadas

- Lenguaje C
- Procesos fork
- Semáforos POSIX
