# Korte POS — Sistema de Punto de Venta Offline-First & Suite Administrativa

Sistema integral de Punto de Venta (POS), administración en la nube y control biométrico de nómina diseñado para operar de forma continua en comercios reales, incluso sin conexión a internet.

> **Nota sobre el repositorio:** El código fuente se mantiene en repositorios privados por tratarse de un producto comercial en producción. Este repositorio documenta la arquitectura, decisiones técnicas y capturas del sistema. Con gusto puedo mostrar el código y explicar la implementación en una entrevista técnica.

---

## Capturas del Sistema

| Punto de Venta (Tablet) | Panel Administrativo (PWA) | Catálogo e Inventario |
| :---: | :---: | :---: |
| ![POS](./assets/pos-screen.png) | ![Admin](./assets/admin-screen.png) | ![Catalogo](./assets/catalog-screen.png) |

---

## El Problema y la Solución

Muchos comercios locales enfrentan cortes de internet, procesos manuales de cierre de caja y control de asistencia desconectado de la nómina. **Korte POS** resuelve esto combinando:

1. **Operación 100% Offline-First:** Las ventas, tickets y movimientos de caja se guardan localmente en SQLite y se sincronizan automáticamente al recuperar conexión.
2. **Integración Directa con Hardware:** Impresión térmica nativa (ESC/POS por Bluetooth/USB), apertura de cajón de dinero y lectura de relojes biométricos ZKTeco vía TCP/IP.
3. **Gestión Multi-Tenant Segura:** Arquitectura preparada para múltiples negocios y sucursales con aislamiento estricto de datos a nivel de base de datos.

---

## Arquitectura del Sistema

```mermaid
graph TD
    subgraph Hardware_Local ["Hardware y Punto de Venta (Local)"]
        A["App POS (Flutter / Dart)"] -->|"SQLite / Drift"| B[("Base de Datos Local")]
        A -->|"Módulos Nativos (Kotlin)"| C["Impresora Térmica ESC/POS"]
        D["Reloj Biométrico ZKTeco"] -->|"Protocolo TCP/IP"| E["Servicio de Sincronización"]
    end

    subgraph Web_Admin ["Administración (Web / PWA)"]
        F["Panel Admin & Nómina (Next.js / React)"] -->|"IndexedDB"| G["Caché Offline"]
    end

    subgraph Cloud_Backend ["Backend y Nube"]
        H["Supabase / PostgreSQL (RLS + RPC)"]
        I["Edge Functions (Pagos / OAuth)"]
        J["Workers (Redis + BullMQ / Docker)"]
        K["Mercado Pago API (Point / OAuth)"]
    end

    A <-->|"Sync Bidireccional"| H
    E -->|"Asistencias"| H
    F <-->|"API REST / RPC"| H
    A -->|"Cobros"| I
    I <--> K
    H <--> J
```

---

## Stack Tecnológico

- **App POS (Multiplataforma):** Flutter (Dart), Riverpod, GoRouter, Drift (SQLite), módulos nativos en Kotlin (impresión ESC/POS y actualizaciones OTA), `flutter_test`.
- **Panel Administrativo y Nómina (PWA):** Next.js, React, TypeScript, Tailwind CSS, IndexedDB.
- **Backend y Datos:** PostgreSQL, Supabase (Row Level Security multi-tenant, funciones RPC, Edge Functions), Node.js, Python (automatización).
- **Procesamiento y Despliegue:** Redis, BullMQ, Docker / Docker Compose, Vercel.
- **Integraciones:** Mercado Pago (OAuth / Point), Protocolo ZKTeco (TCP/IP), Impresión térmica ESC/POS.

---

## Retos Técnicos Resueltos

- **Consistencia Offline-First:** Diseño de un esquema de sincronización con llaves idempotentes en SQLite/Drift para evitar ventas duplicadas o pérdida de datos al reconectar dispositivos.
- **Seguridad Multi-Tenant:** Implementación de políticas **Row Level Security (RLS)** y funciones **RPC** en PostgreSQL para garantizar que cada negocio acceda únicamente a su propia información.
- **Comunicación con Hardware:** Desarrollo de puentes nativos en Kotlin para enviar comandos crudos ESC/POS a impresoras térmicas (Bluetooth/USB) y conexión TCP/IP para extraer registros de asistencia de dispositivos ZKTeco.
- **Pagos y Tareas en Segundo Plano:** Orquestación de cobros con Mercado Pago mediante Edge Functions y procesamiento asíncrono con colas de Redis/BullMQ.

---

## Contacto

- **Ian Zaid Rodriguez Azoños** — Desarrollador de Software Junior (Full-Stack & Multiplataforma)
- **Email:** ianzaid1234@gmail.com
