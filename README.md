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
3. *(Solo en Linux)* Ajustar permisos de las carpetas montadas:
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

*(Usamos `--no-owner` para evitar conflictos de propietario al restaurar en otra máquina).*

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

| Módulo | Nombre técnico | Rol en RetroFix |
|---|---|---|
| **Facturación** | `account` | Instalado primero para cargar `l10n_es`; facturas con IVA 21 % y cobros |
| **Ventas** | `sale_management` | Presupuestos, pedidos, variantes, listas de precios y plantillas |
| **Inventario** | `stock` | Control de stock y trazabilidad por números de serie/lote |
| **Compra** | `purchase` | Pedidos a proveedores |
| **CRM** | `crm` | Captación y seguimiento de oportunidades |
| **Reparaciones** | `repair` | **Módulo extra (no visto en clase):** taller conectado al almacén y ventas |
| **Sitio web** y **eCommerce** | `website`, `website_sale` | Web corporativa (saltando el asistente de plantilla) y tienda online |

**Configuraciones avanzadas activadas:**
- **Variantes** (*Ventas*): diferenciar estado de segunda mano (*suelta*, *como nueva*, *en caja*).
- **Listas de precios** (*Ventas*): aplicar descuentos automáticos a clientes concretos (p. ej. socios coleccionistas).
- **Plantillas de presupuesto** (*Ventas*): agilizar presupuestos repetitivos.
- **Números de serie y lotes** (*Inventario*): trazabilidad individual de cada consola y su garantía.

![Aplicaciones instaladas](docs/capturas/modulos.png)

### 5.3 Usuarios y roles
Separamos permisos por puesto para que cada rol acceda solo a su área y el *chatter* registre quién realiza cada acción:

| Usuario | Login | Contraseña | Tipo | Permisos principales |
|---|---|---|---|---|
| **Administrator** | `admin` | `admin` | Interno | Administrador total |
| **Comercial RetroFix** | `comercial@retrofix.es` | `retrofix2026` | Interno | Ventas (*Admin*, incluye CRM) · Sitio web (*Editor*) · Productos (*Crear*) |
| **Técnico Taller** | `tecnico@retrofix.es` | `retrofix2026` | Interno | Inventario (*Admin*, incluye Reparaciones) · Compra (*Admin*) · Productos (*Crear*) |
| **Contable RetroFix** | `contable@retrofix.es` | `retrofix2026` | Interno | Contabilidad (*Facturación*) · Productos (solo ver) |
| **Carlos Pons** | `carlos.pons@ejemplo.es` | `retrofix2026` | Portal | Solo *Mi cuenta* en la web (sus pedidos y facturas) |

*(Separación de funciones: el comercial puede crear borradores de factura, pero solo el contable valida y registra el cobro).*

![Listado de usuarios](docs/capturas/usuarios.png)

---

## 6. Módulo extra: Reparaciones

Con el módulo **Reparaciones** (`repair`) conectamos el taller con Inventario y Ventas mediante **3 productos internos** (no publicados en la tienda online):
- **Consola PlayStation 2 Slim (Taller)** (bienes, 0,00 €): representa el equipo que trae el cliente.
- **Lente láser KHM-430 PS2** (bienes, 24,90 € / coste 9,50 €, **10 uds** en `WH/Stock`): pieza de recambio.
- **Mano de obra taller RetroFix (1h)** (servicio, 35,00 €).

Creamos y confirmamos la orden **`WH/RO/00001`** para **Carlos Pons** (diagnóstico: *"La consola no lee discos. Sustitución de lente láser y limpieza interna completa"*), reservando **1 × Lente láser KHM-430 PS2** (*Disponible*).

**Flujo completo de la reparación:** *Confirmado → Iniciar reparación → Finalizar reparación* (descuenta automáticamente la lente del stock) *→ Crear presupuesto* (añade pieza y mano de obra) *→ Confirmar → Crear factura*.

![Orden de reparación confirmada](docs/capturas/reparacion.png)

---

## 7. Problemas técnicos y soluciones

| Problema | Causa | Solución aplicada |
|---|---|---|
| **Errores de WebSocket en logs** | Con `workers = 2`, Odoo atiende `/websocket` en el puerto `8072` y requiere un proxy inverso (Nginx). En local entramos directo al `8069`. | Arrancar en local con `--workers=0` en `compose.override.yml` (un solo proceso sirve HTTP y WebSocket en `8069`). |
| **Plan contable genérico** | Al inicializar con `-i base`, la empresa no tiene país; si se instala Facturación antes, no carga el plan español. | Configurar primero la empresa con país **España** e instalar Facturación en primer lugar (`l10n_es`). |
| **Sin servidor SMTP en local** | Odoo no puede enviar correos de invitación para definir contraseñas de usuarios. | Asignar contraseñas manualmente desde *Ajustes → Usuarios → Acción → Cambiar contraseña* (quitando el filtro *Usuarios internos* para ver al usuario Portal). |
| **Trabajo en grupo sobre una BD** | La configuración de Odoo vive en PostgreSQL, no en archivos fusionables con Git. | Trabajar sobre un servidor compartido en red local (`http://IP:8069`) y, en remoto, por turnos mediante el backup del apartado 4. |
