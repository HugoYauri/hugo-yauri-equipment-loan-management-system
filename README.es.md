# Sistema contenerizado de préstamos de equipos

[English version](README.md)

> **Estado:** `v0.1 — vista previa exclusivamente documental`. El código de la
> aplicación, Dockerfile y Compose se incorporarán posteriormente.

Proyecto académico que documenta la contenerización de una aplicación Flask
orientada al registro de préstamos de equipos tecnológicos.

## Capacidades previstas

- Registrar solicitante, equipo y cantidad de días autorizados.
- Ejecutar la aplicación en un entorno controlado y reproducible.
- Aislar dependencias respecto del sistema operativo anfitrión.
- Conservar los datos sin incrustar credenciales dentro de la imagen.
- Documentar puertos, volúmenes, redes, inicio y recuperación.

## Decisión técnica pendiente

El informe fuente contiene referencias contradictorias a SQLite y MySQL. La
versión con código seleccionará una sola arquitectura y hará coincidir la
aplicación, el archivo Compose, la persistencia y los diagramas.

## Criterios para publicar el código

- Recuperar o reconstruir la aplicación Flask.
- Declarar dependencias con versiones controladas.
- Crear Dockerfile sin ejecución privilegiada innecesaria.
- Validar `compose.yaml`, almacenamiento persistente y health checks.
- Añadir `.env.example` sin contraseñas reales.
- Incorporar instrucciones y pruebas básicas.

## Responsable del repositorio

**Hugo Matias Yauri Santaria** — líder de la edición de portafolio y mantenedor.

Desarrollado en el curso *Sistemas Operativos* de la Universidad de Lima, bajo
la supervisión del profesor George Romero. Consulta
[`PROVENANCE.md`](PROVENANCE.md).

