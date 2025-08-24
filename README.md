# 📄 Nest Report Generator

Una aplicación **NestJS** para generar reportes y documentos en formato PDF utilizando **PDFMake**. Ideal para crear facturas, reportes de ventas y otros documentos empresariales de forma dinámica.

## 🚀 Características

- ✅ Generación de PDFs dinámicos con **PDFMake**
- ✅ Plantillas personalizables para facturas y reportes
- ✅ API REST para obtener documentos
- ✅ Formateo automático de monedas y fechas
- ✅ Soporte para códigos QR e imágenes
- ✅ Fuentes personalizadas (Roboto)
- ✅ Tablas con cálculos automáticos (subtotal, impuestos, total)

## 📋 Descripción

Esta aplicación permite generar documentos PDF profesionales a través de endpoints REST. Actualmente incluye:

- **Facturas**: Generación de facturas con productos, precios, impuestos y totales calculados automáticamente
- **Formateo de moneda**: Conversión automática a formato USD
- **Elementos visuales**: Logos, códigos QR y tablas estructuradas

## 🛠️ Instalación del proyecto

```bash
$ pnpm install
```

## ▶️ Compilar y ejecutar el proyecto

```bash
# desarrollo
$ pnpm run start

# modo watch (desarrollo con recarga automática)
$ pnpm run start:dev

# modo producción
$ pnpm run start:prod
```

## 📝 Endpoints disponibles

### GET `/reports/bill`
Genera y descarga una factura en formato PDF con productos de ejemplo.

**Respuesta**: Archivo PDF con:
- Información de la empresa
- Datos del cliente
- Tabla de productos con precios
- Cálculo automático de subtotal, impuestos (15%) y total
- Código QR con enlace web

**Ejemplo de uso**:
```bash
curl -o factura.pdf http://localhost:3000/reports/bill
```

## 🏗️ Estructura del proyecto

```
src/
├── assets/              # Recursos (imágenes, logos)
├── helpers/             # Utilidades (formateo de monedas)
├── printer/             # Servicio de generación de PDFs
├── reports/             # Módulo de reportes
│   ├── documents/       # Plantillas de documentos PDF
│   ├── reports.controller.ts
│   ├── reports.service.ts
│   └── reports.module.ts
└── fonts/               # Fuentes personalizadas (Roboto)
```

## 🔧 Tecnologías utilizadas

- **NestJS**: Framework de Node.js para el backend
- **PDFMake**: Librería para generación de PDFs
- **TypeScript**: Lenguaje de programación tipado
- **Express**: Servidor web subyacente

## 🧪 Ejecutar pruebas

```bash
# pruebas unitarias
$ pnpm run test

# pruebas e2e
$ pnpm run test:e2e

# cobertura de pruebas
$ pnpm run test:cov
```

## 🚀 Despliegue

Para desplegar tu aplicación NestJS en producción, consulta la [documentación de despliegue](https://docs.nestjs.com/deployment) para obtener más información.

