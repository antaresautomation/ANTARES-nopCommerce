# Guía para agentes de IA — Antares Tienda (nopCommerce)

Esta guía es para cualquier agente de IA (Claude Code, opencode, Codex, Cursor, etc.) que trabaje en este repositorio. Explica cómo levantar el sistema y cómo acompañar a un desarrollador nuevo. Para el contexto general del proyecto, ver [`README.md`](README.md); para el despliegue en QA, [`dev/DEPLOY.md`](dev/DEPLOY.md).

Respondé siempre en **español**.

---

## 1. Cuando un desarrollador nuevo pide levantar el sistema

No ejecutes nada todavía. Seguí estos pasos en orden:

1. **Preguntá qué modo quiere usar** (ver sección 2). Si no sabe, recomendá **Full Docker**: es el que menos requisitos tiene y el mismo que usa QA.
2. **Listale los requisitos de ese modo** (sección 3), como una lista para tildar.
3. **Verificá cada requisito** con los comandos de la sección 4 y mostrale qué tiene y qué le falta. Si falta algo, decile cómo instalarlo; **no lo instales sin que lo confirme**.
4. Cuando esté todo, **levantá el sistema** con los pasos del modo elegido (sección 5 o 6).
5. Guialo por la **instalación inicial** de nopCommerce (sección 7) y la **verificación** (sección 8).

---

## 2. Modos de trabajo

| | **Full Docker** (recomendado) | **Local normal** |
|---|---|---|
| Qué corre en Docker | La tienda **y** MySQL | Solo MySQL (o nada, si tiene MySQL instalado) |
| Qué corre en la máquina | Nada | La tienda con `dotnet run` |
| Necesita el SDK de .NET | No | Sí |
| Ideal para | Probar la tienda, revisar cambios, QA | Depurar con breakpoints, cambios frecuentes en C# |
| Cada cambio de código | Reconstruir la imagen (`dev start`) | Reiniciar `dotnet run` |
| URL | `http://localhost:8080` | `http://localhost:5000` |

---

## 3. Requisitos

### Comunes a los dos modos

- [ ] **Git**.
- [ ] **Acceso al repo** `antaresautomation/ANTARES-nopCommerce` en GitHub.
- [ ] **~10 GB libres** en disco (imágenes de Docker, build de .NET y base de datos).
- [ ] **8 GB de RAM** como mínimo (16 GB recomendado).

### Full Docker

- [ ] **Docker Desktop** (Windows/Mac) o **Docker Engine ≥ 24** (Linux), corriendo.
- [ ] **Docker Compose v2** (`docker compose`, no `docker-compose`).
- [ ] **PowerShell 7+** (`pwsh`) en Windows, para `dev.cmd` y `dev/dev-start.ps1`. En Linux/Mac alcanza con `bash`.
- [ ] **Puertos libres**: `8080` (tienda) y `3306` (MySQL). Se pueden cambiar con `APP_PORT` y `DB_PORT` en `.env`.

### Local normal

- [ ] **.NET SDK 10.0.401 o superior dentro de 10.0** (lo fija `global.json`, con `rollForward: latestFeature`).
- [ ] **MySQL 8.0**, de cualquiera de estas dos formas:
  - Docker (Docker Desktop + Compose v2) para levantar solo la base del compose de desarrollo, **o**
  - MySQL 8.0 instalado en la máquina, con una base y un usuario para la tienda.
- [ ] **Puertos libres**: `5000` (tienda) y `3306` (MySQL).
- [ ] Opcional: un IDE con depurador de .NET (Visual Studio 2022 17.14+, Rider o VS Code con C# Dev Kit).

No hace falta **Node.js**: las librerías de front (`wwwroot/lib_npm`) ya están en el repo.

### Opcional (cualquier modo)

- [ ] **Login con Google**: un Client ID y Client Secret de OAuth de Google Cloud, cargados desde el admin en *Configuración → Autenticación externa → Google*. Sin eso, la tienda funciona igual con usuario y contraseña.

---

## 4. Cómo verificar los requisitos

Corré estos comandos y mostrale al desarrollador el resultado en una tabla (✅ / ❌ / ⚠️).

```bash
git --version
docker version --format '{{.Server.Version}}'   # falla si Docker no está corriendo
docker compose version                           # tiene que decir v2.x
pwsh --version                                   # solo Windows, modo Full Docker
dotnet --list-sdks                               # solo modo local: tiene que haber un 10.0.4xx o superior
```

Puertos ocupados:

```powershell
# Windows
Get-NetTCPConnection -State Listen | Where-Object LocalPort -in 8080,5000,3306
```

```bash
# Linux / Mac
lsof -iTCP -sTCP:LISTEN -P | grep -E ':(8080|5000|3306)\b'
```

Si `dotnet --list-sdks` no muestra un 10.0, el build falla con un error de `global.json`: hay que instalar el SDK de .NET 10 desde https://dotnet.microsoft.com/download/dotnet/10.0.

---

## 5. Levantar en modo Full Docker

```powershell
dev start                       # Windows (desde la raíz del repo)
.\dev\dev-start.ps1             # Windows, equivalente
bash dev/dev-start.sh           # Linux / Mac
```

El script usa `docker/docker-compose.dev.yml`:

1. Baja los contenedores anteriores. **Pregunta si borrar los volúmenes**: contestá **N** salvo que el desarrollador quiera empezar de cero (se pierde la base y hay que reinstalar).
2. Construye la imagen desde el código del repo (tarda varios minutos la primera vez).
3. Levanta MySQL, espera a que esté *healthy*, y después la tienda.
4. Al final muestra la URL y, si la tienda no está instalada, los datos para `/install`.

Variables opcionales en un `.env` en la raíz (no se commitea):

```env
APP_PORT=8080
DB_PORT=3306
DB_ROOT_PASSWORD=nopcommerce_root_dev
DB_NAME=nopcommerce
DB_USER=nopcommerce
DB_PASSWORD=nopcommerce_dev
```

Comandos útiles:

```bash
docker compose -f docker/docker-compose.dev.yml logs -f web    # logs de la tienda
docker compose -f docker/docker-compose.dev.yml down           # apagar (conserva datos)
docker compose -f docker/docker-compose.dev.yml down -v        # apagar y BORRAR datos (confirmar antes)
```

---

## 6. Levantar en modo local normal

### 6.1 Base de datos

**Con Docker** (recomendado), solo el servicio de MySQL del compose de desarrollo:

```bash
docker compose -f docker/docker-compose.dev.yml up -d db
```

Queda en `127.0.0.1:3306` con base `nopcommerce`, usuario `nopcommerce` y contraseña `nopcommerce_dev` (o los valores del `.env`).

**Con MySQL instalado**: crear la base y el usuario.

```sql
CREATE DATABASE nopcommerce CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'nopcommerce'@'localhost' IDENTIFIED BY 'nopcommerce_dev';
GRANT ALL PRIVILEGES ON nopcommerce.* TO 'nopcommerce'@'localhost';
```

### 6.2 Compilar y correr la tienda

```bash
dotnet build src/NopCommerce.sln                    # compila también los plugins a Nop.Web/Plugins
dotnet run --project src/Presentation/Nop.Web --no-build
```

- **Compilá la solución completa** antes de correr: si solo compilás `Nop.Web`, los plugins (por ejemplo, el login con Google) no se actualizan.
- La tienda queda en `http://localhost:5000`.
- La configuración local (conexión a la base) se guarda en `src/Presentation/Nop.Web/App_Data/appsettings.json`, que está en el `.gitignore`. **Nunca lo commitees.**

---

## 7. Instalación inicial de nopCommerce (solo la primera vez)

Con la base vacía, nopCommerce redirige todo a `/install`. Completar:

| Campo | Full Docker | Local normal |
|---|---|---|
| Base de datos | MySQL | MySQL |
| Servidor | `db` | `localhost` (o `127.0.0.1`) |
| Base / usuario / contraseña | Los del `.env` (por defecto `nopcommerce` / `nopcommerce` / `nopcommerce_dev`) | Los de la sección 6.1 |
| *Create database if it doesn't exist* | **Sin marcar** (ya existe) | **Sin marcar** si la creaste a mano |
| Email y contraseña del administrador | Los que elija el desarrollador | Ídem |

Después de instalar:

- Las **migraciones de Antares** (`src/Presentation/Nop.Web.Framework/Migrations/Antares/`) se aplican solas en el siguiente arranque. Reiniciá la tienda una vez para que se vean todas (textos, checkout simplificado, favicon).
- Elegí uno de los temas Antares en *Configuración → Ajustes generales → Tema* (`AntaresClasico`, `AntaresNoche`, `AntaresIndustrial` o `AntaresDigital`).

---

## 8. Verificación

El sistema está levantado cuando:

1. `GET /` responde **200** (o **302 a `/install`** antes de instalar).
2. El login de `/admin` funciona con el administrador creado.
3. La pestaña del navegador muestra el **ícono de Antares**.
4. En Full Docker, `docker compose -f docker/docker-compose.dev.yml ps` muestra `web` y `db` como `healthy`.

---

## 9. Problemas frecuentes

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| `A compatible .NET SDK was not found` / error de `global.json` | Falta el SDK 10 | Instalar .NET SDK 10.0.4xx o superior. |
| `port is already allocated` / `address already in use` | Puerto 8080, 5000 o 3306 ocupado | Cambiar `APP_PORT` / `DB_PORT` en `.env`, o cerrar lo que lo usa (por ejemplo, otro MySQL). |
| `Cannot connect to the Docker daemon` | Docker Desktop no está abierto | Abrir Docker Desktop y esperar a que diga *running*. |
| `pwsh` no se reconoce (Windows) | Falta PowerShell 7 | `winget install Microsoft.PowerShell`. |
| Redirige a `/install` cuando ya estaba instalada | Se borraron los volúmenes (`down -v`) o falta `App_Data/appsettings.json` | Reinstalar sobre la base vacía. En QA, **nunca**: ver `dev/DEPLOY.md`. |
| Un cambio de C# no aparece en Full Docker | La imagen no se reconstruyó | Volver a correr `dev start`. |
| Un plugin no aparece o falla en local | Se compiló solo `Nop.Web` | `dotnet build src/NopCommerce.sln`. |
| Textos nuevos no aparecen después de una migración | Caché de configuración | Reiniciar la tienda o *Admin → Sistema → Mantenimiento → Limpiar caché*. |

---

## 10. Reglas para el agente

1. **Nunca** commitees `.env`, `.mcp.json`, `client_secret*.json`, `App_Data/appsettings.json`, `release/`, `backup/` ni `temp/`.
2. **Nunca** borres volúmenes ni bases (`down -v`, `DROP DATABASE`) sin confirmación explícita del desarrollador.
3. **Nunca** reinstales desde `/install` sobre una base con datos reales (QA o producción).
4. Los **pull requests** van a `antaresautomation/ANTARES-nopCommerce`, rama base `develop`. El repo es un fork de `nopSolutions/nopCommerce` y GitHub propone el original por defecto: **no abras PR contra nopSolutions**. Con `gh`: `gh pr create --repo antaresautomation/ANTARES-nopCommerce --base develop`.
5. No commitees directo en `develop`: trabajá en ramas `antares/<tema>`.
6. Los cambios de datos (settings, textos, topics) van como **migración nueva** en `Migrations/Antares/`. Una migración ya aplicada no vuelve a correr: para corregirla, creá otra.
7. `antares-core.css` es **idéntico en los 4 temas Antares**: si lo cambiás, cambialo en los 4.
8. Lo que se sube desde el admin fuera de los volúmenes (plugins, favicon en `wwwroot/icons`) **se pierde en cada deploy**: esos cambios van en el repo.
