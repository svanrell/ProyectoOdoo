<p align="center">
  <img src="docs/capturas/logo.png" alt="Logo de RetroFix" width="200">
</p>

<h1 align="center">RetroFix S.L.</h1>

<p align="center">
  Tienda y taller de consolas retro en Palma de Mallorca, gestionado con Odoo 19 y PostgreSQL 18 sobre Docker Compose.
</p>

- **Grupo:** Sergi Vanrell, Sergio Sans, Allandryio Santos
- **Modalidad:** Dual presencial
- **Stack:** Odoo 19.0, PostgreSQL 18, Docker

---

## 1. El negocio

**RetroFix S.L.** (`Carrer de Blanquerna, 42, 07003 Palma` · NIF `ESB12345678` · `+34 971 24 85 10` · `hola@retrofix.es`) (esta informacion es falsa) es una tienda y taller especializado en **consolas retro de segunda mano**.

Sin un ERP, el negocio tendría tres problemas clave: no saber qué unidad exacta se lleva cada cliente (garantías), no descontar del almacén las piezas usadas en taller y llevar web, pedidos y facturas por separado. Con Odoo 19 centralizamos todo el flujo en una sola plataforma: **web → CRM → ventas → inventario → compras → taller → facturación**.

---

## 2. Arquitectura y despliegue

Partimos de la base de `tonimorell/odoo-test` (eliminando `compose.old.yml` y creando un historial de Git propio). El despliegue consta de **dos contenedores** comunicados por la red interna de Docker Compose:

```text
Navegador (:8069) ──▶ web (odoo:19) ── :5432 ──▶ db (postgres:18)
                         │                              │
            odoo-web-data + ./filestore            odoo-db-data
```

Decisiones clave de configuración:

- **Arranque ordenado:** `web` depende de `db` con `condition: service_healthy` y `healthcheck` (`pg_isready`), evitando que Odoo arranque antes de que PostgreSQL acepte conexiones.
- **Seguridad y Git:** la contraseña de PostgreSQL se gestiona mediante Docker `secrets` (`secrets/odoo-db-password.txt`). En `config/odoo.conf` se configura `list_db = False` y una `admin_passwd` propia. Tanto `secrets/`, `config/odoo.conf`, `compose.override.yml` como `filestore/`, `sessions/` y `*.dump` están excluidos en `.gitignore`.
- **PostgreSQL 18:** el volumen `odoo-db-data` se monta en `/var/lib/postgresql` (no en `/var/lib/postgresql/data`) debido al cambio de estructura por versión en Postgres 18.
- **Entorno local (`compose.override.yml`):** Docker lo combina automáticamente con `compose.yml`. Monta `./filestore` y `./sessions` en local (para poder incluir las imágenes en los backups) y arranca con `--dev=all --workers=0 -d odoo`.

---

## 3. Instalación rápida

1. **Preparar carpetas, contraseña y configuración:**
   ```bash
   mkdir -p addons filestore sessions secrets backups
   echo "odoo" > secrets/odoo-db-password.txt        # En Windows, crear el archivo en texto plano
   cp config/odoo.conf.template config/odoo.conf     # Cambiar admin_passwd por una contraseña fuerte
   ```
2. **Crear `compose.override.yml` en la raíz:**
   ```yaml
   services:
     web:
       volumes:
         - ./filestore:/var/lib/odoo/filestore
         - ./sessions:/var/lib/odoo/sessions
       command: --dev=all --workers=0 -d odoo
   ```
3. _(Solo en Linux)_ Ajustar permisos de las carpetas montadas:
   ```bash
   docker compose run --rm --user root web chown -R odoo: /var/lib/odoo/filestore /var/lib/odoo/sessions
   ```
4. **Inicializar la base de datos (solo la primera vez) y arrancar:**
   ```bash
   docker compose run --rm web odoo -d odoo -i base --stop-after-init
   docker compose up -d
   ```
5. **Acceso:** `http://localhost:8069` (`admin` / `admin`).

> Arrancar siempre con `docker compose up -d` (sin `-f compose.yml`) para que se aplique `compose.override.yml` y `./filestore` sea consistente.

---

## 4. Persistencia, backup y restauración

La base de datos vive en el volumen `odoo-db-data` y las imágenes/adjuntos en `./filestore`. Solo `docker compose down -v` borraría los datos.

### Prueba de persistencia

Al ejecutar `docker compose down && docker compose up -d`, los contenedores se destruyen y recrean, pero tanto la base de datos (empresa, usuarios, módulos y orden de reparación `WH/RO/00001`) como las imágenes en `./filestore` permanecen intactas al volver a entrar en `http://localhost:8069`.

### Copia de seguridad y restauración

El backup empaqueta el volcado de PostgreSQL **y** `./filestore` para poder trasladar el entorno completo entre los miembros del equipo:

```bash
# Crear backup (backups/backup-final.tar.gz)
docker compose stop web
docker compose exec db pg_dump -U odoo -Fc -f /tmp/odoo.dump odoo
docker compose cp db:/tmp/odoo.dump backups/odoo.dump
docker compose exec db rm -f /tmp/odoo.dump
tar czf backups/backup-final.tar.gz backups/odoo.dump filestore
docker compose start web
```

```bash
# Restaurar en otro equipo (tras los pasos 1–3 de instalación)
tar xzf backups/backup-final.tar.gz
docker compose stop web
docker compose up -d --wait db
docker compose cp backups/odoo.dump db:/tmp/odoo.dump
docker compose exec db dropdb -U odoo --if-exists --force odoo
docker compose exec db createdb -U odoo odoo
docker compose exec db pg_restore -U odoo -d odoo --no-owner /tmp/odoo.dump
docker compose exec db rm -f /tmp/odoo.dump
docker compose up -d
```

_(Usamos `--no-owner` para evitar conflictos de propietario al restaurar en otra máquina)._

---

## 5. Configuración base, módulos y roles

### 5.1 Empresa, idioma y localización fiscal

Activamos **Español (España)** (`es_ES`) y configuramos la ficha de **RetroFix S.L.** con país **España antes de instalar ningún módulo**. Al instalar **Facturación** en primer lugar, Odoo cargó automáticamente `l10n_es` con el paquete **España - Pymes (2008)** e IVA por defecto **21% B** (ventas y compras).

<table>
  <tr>
    <td><img src="docs/capturas/empresa.png" alt="Ficha de la empresa RetroFix S.L."></td>
    <td><img src="docs/capturas/fiscal.png" alt="Localización fiscal España - Pymes"></td>
  </tr>
  <tr>
    <td><em>Ficha de empresa con datos fiscales de Palma y logo propio.</em></td>
    <td><em>Localización España - Pymes (2008) con IVA 21% B.</em></td>
  </tr>
</table>

### 5.2 Módulos y ajustes avanzados

Instalamos **8 módulos** (11 aplicaciones visibles contando las dependencias automáticas `mail`, `contacts` y `calendar`):

| Módulo                        | Nombre técnico            | Rol en RetroFix                                                            |
| ----------------------------- | ------------------------- | -------------------------------------------------------------------------- |
| **Facturación**               | `account`                 | Instalado primero para cargar `l10n_es`; facturas con IVA 21 % y cobros    |
| **Ventas**                    | `sale_management`         | Presupuestos, pedidos, variantes, listas de precios y plantillas           |
| **Inventario**                | `stock`                   | Control de stock y trazabilidad por números de serie/lote                  |
| **Compra**                    | `purchase`                | Pedidos a proveedores                                                      |
| **CRM**                       | `crm`                     | Captación y seguimiento de oportunidades                                   |
| **Reparaciones**              | `repair`                  | **Módulo extra (no visto en clase):** taller conectado al almacén y ventas |
| **Sitio web** y **eCommerce** | `website`, `website_sale` | Web corporativa (saltando el asistente de plantilla) y tienda online       |

**Configuraciones avanzadas activadas:**

- **Variantes** (_Ventas_): diferenciar estado de segunda mano (_suelta_, _como nueva_, _en caja_).
- **Listas de precios** (_Ventas_): aplicar descuentos automáticos a clientes concretos (p. ej. socios coleccionistas).
- **Plantillas de presupuesto** (_Ventas_): agilizar presupuestos repetitivos.
- **Números de serie y lotes** (_Inventario_): trazabilidad individual de cada consola y su garantía.

![Aplicaciones instaladas](docs/capturas/modulos.png)

### 5.3 Usuarios y roles

Separamos permisos por puesto para que cada rol acceda solo a su área y el _chatter_ registre quién realiza cada acción:

| Usuario                | Login                    | Contraseña     | Tipo    | Permisos principales                                                                |
| ---------------------- | ------------------------ | -------------- | ------- | ----------------------------------------------------------------------------------- |
| **Administrator**      | `admin`                  | `admin`        | Interno | Administrador total                                                                 |
| **Comercial RetroFix** | `comercial@retrofix.es`  | `retrofix2026` | Interno | Ventas (_Admin_, incluye CRM) · Sitio web (_Editor_) · Productos (_Crear_)          |
| **Técnico Taller**     | `tecnico@retrofix.es`    | `retrofix2026` | Interno | Inventario (_Admin_, incluye Reparaciones) · Compra (_Admin_) · Productos (_Crear_) |
| **Contable RetroFix**  | `contable@retrofix.es`   | `retrofix2026` | Interno | Contabilidad (_Facturación_) · Productos (solo ver)                                 |
| **Carlos Pons**        | `carlos.pons@ejemplo.es` | `retrofix2026` | Portal  | Solo _Mi cuenta_ en la web (sus pedidos y facturas)                                 |

_(Separación de funciones: el comercial puede crear borradores de factura, pero solo el contable valida y registra el cobro)._

![Listado de usuarios](docs/capturas/usuarios.png)

---

## 6. Módulo extra: Reparaciones

Con el módulo **Reparaciones** (`repair`) conectamos el taller con Inventario y Ventas mediante **3 productos internos** (no publicados en la tienda online):

- **Consola PlayStation 2 Slim (Taller)** (bienes, 0,00 €): representa el equipo que trae el cliente.
- **Lente láser KHM-430 PS2** (bienes, 24,90 € / coste 9,50 €, **10 uds** en `WH/Stock`): pieza de recambio.
- **Mano de obra taller RetroFix (1h)** (servicio, 35,00 €).

Creamos y confirmamos la orden **`WH/RO/00001`** para **Carlos Pons** (diagnóstico: _"La consola no lee discos. Sustitución de lente láser y limpieza interna completa"_), reservando **1 × Lente láser KHM-430 PS2** (_Disponible_).

**Flujo completo de la reparación:** _Confirmado → Iniciar reparación → Finalizar reparación_ (descuenta automáticamente la lente del stock) _→ Crear presupuesto_ (añade pieza y mano de obra) _→ Confirmar → Crear factura_.

![Orden de reparación confirmada](docs/capturas/reparacion.png)

---

## 7. Problemas técnicos y soluciones

| Problema                          | Causa                                                                                                                                      | Solución aplicada                                                                                                                                             |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Errores de WebSocket en logs**  | Con `workers = 2`, Odoo atiende `/websocket` en el puerto `8072` y requiere un proxy inverso (Nginx). En local entramos directo al `8069`. | Arrancar en local con `--workers=0` en `compose.override.yml` (un solo proceso sirve HTTP y WebSocket en `8069`).                                             |
| **Plan contable genérico**        | Al inicializar con `-i base`, la empresa no tiene país; si se instala Facturación antes, no carga el plan español.                         | Configurar primero la empresa con país **España** e instalar Facturación en primer lugar (`l10n_es`).                                                         |
| **Sin servidor SMTP en local**    | Odoo no puede enviar correos de invitación para definir contraseñas de usuarios.                                                           | Asignar contraseñas manualmente desde _Ajustes → Usuarios → Acción → Cambiar contraseña_ (quitando el filtro _Usuarios internos_ para ver al usuario Portal). |
| **Trabajo en grupo sobre una BD** | La configuración de Odoo vive en PostgreSQL, no en archivos fusionables con Git.                                                           | Trabajar sobre un servidor compartido en red local (`http://IP:8069`) y, en remoto, por turnos mediante el backup del apartado 4.                             |

---

## 8. Catálogo, inventario, compras y facturación

Ciclo comercial completo (**proveedores → catálogo → tarifa VIP → venta → entrega con nº de serie → reposición → factura y cobro**), ejecutando cada paso con su rol correspondiente para dejar trazabilidad en el _chatter_:

- **`tecnico@retrofix.es`:** proveedores, catálogo, stock inicial, números de serie, regla de reabastecimiento, albarán de salida y compra.
- **`comercial@retrofix.es`:** clientes, tarifa VIP, presupuesto, pedido de venta y borrador de factura.
- **`contable@retrofix.es`:** validación de la factura y registro del cobro.

### 8.1 Proveedores, catálogo y regla de reabastecimiento

Se dieron de alta **3 proveedores** españoles (con NIF válido para pasar la validación `base_vat`):

- **Recambios Electrónicos Baleares S.L.** (Palma, `ESB57001125`) — mandos, cables, memory cards y limpieza.
- **Distribuciones Videojuegos Levante S.L.** (Barcelona, `ESB08003345`) — Game Boy Color, PS2 Slim y Mega Drive II.
- **EuroConsole Parts S.L.** (Madrid, `ESB28005569`) — SNES, Nintendo 64 y fundas.

Catálogo de **10 productos** (tipo _Bienes_, con _Rastrear inventario_, foto, proveedor y coste):

| Producto                                  | Venta    | Coste   | Stock inicial | Configuración avanzada                                                                    |
| ----------------------------------------- | -------- | ------- | ------------- | ----------------------------------------------------------------------------------------- |
| Nintendo Game Boy Color (CGB-001)         | 89,90 €  | 45,00 € | 4             | Variantes `Estado` (Suelta / Como nueva +20 € / En caja +40 €) + nº serie `CGB-001`…`004` |
| Sony PlayStation 2 Slim (SCPH-70004)      | 99,00 €  | 50,00 € | 5             | Nº serie `PS2-70004-01`…`05`                                                              |
| Super Nintendo (SNES PAL)                 | 129,00 € | 65,00 € | 3             | Variantes `Edición` (1 mando / Pack 2 mandos +25 €) + nº serie `SNES-PAL-01`…`03`         |
| Nintendo 64 (NUS-001 PAL)                 | 115,00 € | 60,00 € | 3             | Nº serie `N64-PAL-01`…`03`                                                                |
| Sega Mega Drive II (MK-1631-50)           | 85,00 €  | 40,00 € | 4             | Por cantidad                                                                              |
| Mando Sony DualShock 2 (SCPH-10010)       | 29,90 €  | 12,00 € | 3             | **Regla de reabastecimiento** (mín. 2 / máx. 6 → comprar a Recambios Baleares)            |
| Cable RGB Scart Blindado                  | 18,50 €  | 6,00 €  | 15            | Por cantidad                                                                              |
| Memory Card Sony PS2 8MB                  | 14,90 €  | 5,00 €  | 12            | Por cantidad                                                                              |
| Funda Rígida Game Boy / Color             | 12,90 €  | 4,00 €  | 20            | Por cantidad                                                                              |
| Alcohol Isopropílico 99,9% + Kit Limpieza | 9,90 €   | 3,00 €  | 25            | Por cantidad                                                                              |

![Catálogo de productos con fotos, variantes y stock](docs/capturas/catalogo.png)

### 8.2 Clientes, tarifa VIP y flujo de venta completo

Se crearon 4 clientes (`Laura Martorell`, `Marc Riera`, `Sofía Seguí` y `Associació Retro Mallorca`, NIF `ESG07123458`) y la lista de precios **`Socios Retro Mallorca (10% dto.)`**, asignada a la asociación.

1. **Venta (`comercial@retrofix.es`):** presupuesto para `Associació Retro Mallorca` con 1 × PS2 Slim (89,10 €) y 2 × DualShock 2 (26,91 €/ud). Base 142,92 € + IVA 21 % = **172,93 €** → confirmado como **`S00001`**.
2. **Entrega con trazabilidad (`tecnico@retrofix.es`):** se valida **`WH/OUT/00001`** asignando el número de serie **`PS2-70004-01`** a la PS2. El stock del mando baja de 3 a 1 (por debajo del mínimo de 2).
3. **Reposición automática (`tecnico@retrofix.es`):** desde _Reposición_ Odoo propone pedir 5 uds → se genera **`P00001`** (72,60 € con IVA) a Recambios Electrónicos Baleares y se valida la recepción **`WH/IN/00001`**, volviendo a 6 uds.
4. **Factura y cobro (`comercial@retrofix.es` → `contable@retrofix.es`):** el comercial crea el borrador y el contable valida **`INV/2026/00001`** (IVA 21% B) y registra el cobro de 172,93 € (_Pagada_, 0,00 € pendientes).

| Documento                    | Referencia               | Responsable                                          | Estado final       |
| ---------------------------- | ------------------------ | ---------------------------------------------------- | ------------------ |
| Pedido de venta              | `S00001`                 | Comercial                                            | Pedido de venta    |
| Albarán de salida            | `WH/OUT/00001`           | Técnico                                              | Hecho              |
| Pedido de compra / Recepción | `P00001` / `WH/IN/00001` | Técnico                                              | Confirmado / Hecho |
| Factura                      | `INV/2026/00001`         | Comercial (borrador) → Contable (validación y cobro) | Pagada             |

<table>
  <tr>
    <td><img src="docs/capturas/entrega.png" alt="Albarán validado con número de serie"></td>
    <td><img src="docs/capturas/compra.png" alt="Pedido de compra generado por reposición"></td>
  </tr>
  <tr>
    <td><em>Entrega WH/OUT/00001 con número de serie PS2-70004-01.</em></td>
    <td><em>Compra P00001 disparada por la regla de reabastecimiento.</em></td>
  </tr>
</table>

<table>
  <tr>
    <td><img src="docs/capturas/factura.png" alt="Factura con IVA 21 % pagada"></td>
    <td><img src="docs/capturas/historial-factura.png" alt="Historial de la factura con los dos roles"></td>
  </tr>
  <tr>
    <td><em>Factura INV/2026/00001 con IVA 21 % en estado Pagado.</em></td>
    <td><em>Chatter: borrador creado por Comercial, validado y cobrado por Contable.</em></td>
  </tr>
</table>

---

## 9. Sitio web e integración con el ERP

Web corporativa y tienda online implementadas con **Sitio web** y **Comercio electrónico**, sin textos de plantilla ni contenido en inglés. Toda la configuración web y revisión de CRM se realizó con **`comercial@retrofix.es`** (_Sitio web: Editor y diseñador_, _Ventas: Administrador_) y las pruebas de cliente con **`carlos.pons@ejemplo.es`** (_Portal_).

### 9.1 Estructura y diseño del sitio

- **Cabecera y pie propios:** logo de RetroFix, menú con 4 enlaces (`Inicio`, `Tienda`, `Taller`, `Contacto`), botón **Pedir cita** (`/contactus`), datos reales de Palma (`Carrer de Blanquerna, 42`, `+34 971 24 85 10`, `hola@retrofix.es`), horario comercial y copyright propio.
- **Páginas personalizadas:**

| Página                      | Contenido principal                                                                                                                                                             |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Inicio** (`/`)            | Portada con accesos a `/shop` y `/contactus`, 3 garantías (1 año, nº de serie, envío 24–48 h), bloque del taller en Palma, descuento de socios y preguntas frecuentes           |
| **Tienda** (`/shop`)        | Únicamente los **10 productos de venta** con fotos, stock real y filtros por variantes; los 3 artículos internos del taller quedan ocultos. Pago por **Transferencia bancaria** |
| **Taller** (`/taller`)      | 3 tarifas cerradas (limpieza térmica 35,00 €, cambio lente láser 59,90 €, mod IPS Game Boy 85,00 €) y proceso en 3 pasos                                                        |
| **Contacto** (`/contactus`) | Datos de Blanquerna, mapa embebido de Palma y formulario en español conectado al CRM (`Crear una oportunidad`)                                                                  |

_(La lista de precios `Socios Retro Mallorca (10% dto.)` queda desvinculada del sitio público para que los visitantes anónimos vean precios estándar y el descuento se aplique solo a socios)._

<table>
  <tr>
    <td><img src="docs/capturas/web-inicio.png" alt="Inicio de RetroFix Palma"></td>
    <td><img src="docs/capturas/web-tienda.png" alt="Tienda online /shop con catálogo real"></td>
  </tr>
  <tr>
    <td><em>Inicio (/): portada corporativa y accesos directos a tienda y taller.</em></td>
    <td><em>Tienda (/shop): catálogo real conectado a Inventario (10 productos).</em></td>
  </tr>
</table>

<table>
  <tr>
    <td><img src="docs/capturas/web-taller.png" alt="Página de Taller con tarifas reales"></td>
    <td><img src="docs/capturas/web-contacto.png" alt="Página de Contacto con mapa y formulario CRM"></td>
  </tr>
  <tr>
    <td><em>Taller (/taller): tarifas cerradas y flujo de servicio en 3 pasos.</em></td>
    <td><em>Contacto (/contactus): mapa de Palma y formulario conectado al CRM.</em></td>
  </tr>
</table>

### 9.2 Pruebas de integración Web ↔ ERP

1. **Formulario Web → CRM:** consulta real enviada desde `/contactus` (`Marc Valls`, asunto `PS2 Slim SCPH-70004 no lee discos`). Aparece automáticamente en la columna _Nuevo_ del CRM de `comercial@retrofix.es`.
2. **Tienda `/shop` → Ventas y Portal:** compra real como `carlos.pons@ejemplo.es` (1 × `Cable RGB Scart Blindado`) por **Transferencia bancaria** → genera el pedido **`S00002`** por **22,39 €** (IVA 21 % incluido), visible tanto en _Ventas_ como en su portal (`/my/quotes`).

<table>
  <tr>
    <td><img src="docs/capturas/web-crm.png" alt="Oportunidad creada en CRM"></td>
    <td><img src="docs/capturas/web-portal.png" alt="Portal de Carlos Pons con pedido S00002"></td>
  </tr>
  <tr>
    <td><em>CRM: oportunidad de Marc Valls recibida automáticamente desde /contactus.</em></td>
    <td><em>Portal de Carlos Pons mostrando su pedido online S00002.</em></td>
  </tr>
</table>
