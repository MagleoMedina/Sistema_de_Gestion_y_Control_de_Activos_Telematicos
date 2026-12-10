# Sistema de Gestión y Control de Activos Telemáticos (FMO)

Plataforma para la Gerencia de Telemática de CVG Ferrominera Orinoco: documenta y controla el soporte técnico, el mantenimiento de equipos, el stock y la gestión de pasantes. Incluye mantenimientos programados, registro de intervenciones en lote, evidencia fotográfica, reportes exportables y una interfaz de escritorio.

## Funcionalidades

### Mantenimiento

- Programación por gerencia con analistas responsables.
- Registro en lote de varios equipos en una sola transacción.
- Evidencia fotográfica con compresión automática a JPEG.
- Historial y calendario de mantenimientos programados y completados.

### Reportes

- Exportación a CSV (UTF-8 con BOM) lista para Excel.
- Reporte detallado de equipos, componentes y observaciones.
- Reporte estadístico agrupado por gerencia y fecha.

### Pasantes

- Registro de datos personales y académicos y asignación departamental.
- Adjuntos de fotografía e informe final, con compresión de PDF (LZW, Apache PDFBox).

### Seguridad

- Autenticación con JWT.
- Roles: la eliminación de registros y fotos queda restringida a `ADMIN`.
- Interfaz responsiva con Bootstrap 5.

## Stack

**Backend**

- Java 21, Spring Boot 4.0.1
- Spring Data JPA / Hibernate
- SQLite
- Spring Security + JWT (jjwt)
- Apache PDFBox e `javax.imageio` para archivos
- Spring AI / cliente de IA para el módulo `IAController`

**Frontend**

- Aplicación de escritorio Electron 33
- Node.js + Express 5 + EJS
- Bootstrap Icons, html2canvas, html2pdf, jsPDF
- Empaquetado con electron-builder (NSIS / AppImage)

## Estructura

```
backendfmo/          # API Spring Boot (controllers, services, repositories, DTOs)
frontendfmo/         # app Electron + Express
bruno/               # colección de peticiones
ENTREGA FINAL/       # documentos de la entrega
```

## Requisitos

- JDK 21 y Maven (wrapper incluido)
- Node.js 18+
- Una base SQLite

## Ejecución

```bash
# backend
cd backendfmo
./mvnw spring-boot:run

# frontend
cd frontendfmo
npm install
npm start            # servidor Express
npm run start:electron
```

Generar el instalador:

```bash
cd frontendfmo
npm run build        # Linux AppImage y Windows NSIS
```

## Notas

- La base se configura en `backendfmo/src/main/resources/application.yml`; usa una copia local para desarrollo.
- Los logs de auditoría (`auditoria-sistema.log`) se rotan y comprimen; no se versionan los de producción.
- El repositorio incluye documentos académicos de la entrega en `ENTREGA FINAL/`.
