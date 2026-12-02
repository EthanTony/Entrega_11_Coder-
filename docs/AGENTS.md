# Instrucciones para agentes — Blog Django

Este archivo describe cómo trabajar en este repositorio. Está dirigido a agentes de IA y personas que colaboren en el proyecto. La documentación para usuarios finales está en `README.md`.

## Descripción del proyecto

Blog web desarrollado con Django para la **Preentrega 11** del curso de Python de Coderhouse. Permite registrarse, iniciar sesión, publicar contenido con imagen opcional, gestionar publicaciones y administrar un perfil privado. El listado público solo muestra publicaciones en estado **Publicado**.

## Stack

- Python 3.14.7
- Django 5.2.18 (LTS)
- SQLite
- Pillow 13.0.0 (imágenes y avatares)
- python-decouple 3.8 (`.env`)
- Bootstrap 5.3.3 vía CDN
- HTML5, CSS3 y JavaScript

## Comandos

Windows PowerShell (el entorno virtual ya existe en `.venv`):

```powershell
.\.venv\Scripts\Activate.ps1
python manage.py runserver
python manage.py check
python manage.py test
python manage.py makemigrations --check --dry-run
python manage.py migrate
```

Si no se activa el entorno, usar el intérprete directamente:

```powershell
.\.venv\Scripts\python.exe manage.py test
```

Linux/macOS:

```bash
source .venv/bin/activate
python manage.py test
```

## Mapa de arquitectura

```text
blog_django/
├── blog_project/        # Configuración del proyecto (settings, urls, wsgi/asgi)
├── posts/               # Aplicación principal del blog
│   ├── models.py        # Post + Perfil
│   ├── views.py         # Inicio, Acerca, CRUD, autenticación y perfil
│   ├── forms.py         # PostForm, PerfilForm, SearchForm, LoginForm, RegisterForm
│   ├── admin.py         # PostAdmin + PerfilAdmin
│   ├── urls.py          # Rutas de la app (namespace "posts")
│   ├── tests.py         # 58 pruebas en 9 clases
│   ├── migrations/      # 0001, 0002, 0003_perfil, 0004_perfiles_iniciales
│   ├── static/posts/css/estilos.css
│   └── templates/posts/ # base, inicio, acerca, post_list, post_detail, post_form, post_confirm_delete
├── templates/           # 403.html, accounts/, partials/, registration/
├── docs/                # Documentación interna (este archivo)
├── media/               # posts/ y perfiles/ (ignorados por Git)
├── README.md            # Documentación para usuarios
└── manage.py
```

## Convenciones del dominio

- Los campos del modelo de publicación están en español: `titulo`, `contenido`, `autor`, `fecha_creacion`, `estado`.
- Se conservan además `image` y `updated_at` por compatibilidad con funcionalidad existente.
- `fecha_creacion` usa `auto_now_add=True` y no se edita manualmente.
- `estado` usa `Post.Estado` (`TextChoices`): `borrador`, `publicado`, `archivado`. El default es **Borrador**.
- El listado público (`PostListView`) filtra con el ORM por `estado=Post.Estado.PUBLICADO`.
- El detalle (`PostDetailView`) es visible para: público solo publicadas; autor autenticado ve las suyas; staff ve todas.
- `Perfil` se relaciona con `settings.AUTH_USER_MODEL` mediante `OneToOneField` con `related_name="perfil"`.
- Los campos del perfil son `biografia`, `avatar` y `link_web`; todos son opcionales.
- El perfil es **privado**: solo el usuario autenticado consulta y edita el suyo.
- El registro crea el perfil explícitamente dentro de `transaction.atomic()`.
- Las vistas de perfil usan `get_or_create()` para cubrir usuarios creados fuera del registro.
- No se usan signals para crear perfiles.
- La interfaz, mensajes y textos de plantillas están en español.
- La plantilla base y las páginas del blog viven en `posts/templates/posts/`; el CSS en `posts/static/posts/css/estilos.css`.
- Las plantillas de autenticación viven en `templates/registration/` y las de perfil en `templates/accounts/`.
- La búsqueda usa `Q` + `icontains` sobre `titulo` y `contenido`.

## Reglas para cambios

- No crear un proyecto nuevo ni reemplazar la arquitectura existente.
- No eliminar funcionalidad existente sin autorización explícita.
- No duplicar modelos, campos ni lógica.
- No modificar ni borrar datos existentes de la base de datos.
- Antes de aplicar migraciones, respaldar `db.sqlite3` (por ejemplo, copiarlo a la carpeta temporal).
- Para renombrar campos, usar `migrations.RenameField` para preservar datos.
- Mantener el nombre de plantilla `post_list.html` (no inventar `lista_posts.html`).
- No ejecutar `git init`, `git reset --hard` ni force push.
- No tocar `.env` ni publicar secretos. `.env.example` sí se versiona.
- No cambiar `AUTH_USER_MODEL` sin una migración y autorización explícitas.
- No implementar perfiles públicos ni cambio/recuperación de contraseña sin autorización.

## Pruebas

Las pruebas viven en `posts/tests.py` y cubren modelo, estados, listado, detalle, búsqueda, CRUD, permisos, autenticación, imágenes, perfiles, avatar, páginas estáticas, herencia de plantillas y localización de la hoja de estilos. Antes de dar un cambio por terminado:

```powershell
.\.venv\Scripts\python.exe manage.py check
.\.venv\Scripts\python.exe manage.py makemigrations --check --dry-run
.\.venv\Scripts\python.exe manage.py test
```

Mantener las **58 pruebas** en verde y ampliar la cobertura cuando cambie el comportamiento.

## Advertencias

- Los archivos deben permanecer en **UTF-8**. Evitar `Set-Content` de PowerShell para reescribir plantillas o código, porque corrompe acentos (á, é, í, ó, ú, ñ, «»). Preferir las herramientas de edición del agente.
- `.env.example` tiene actualmente un cambio pendiente no relacionado con la Preentrega 11; no revertirlo sin pedir confirmación.
- La URL de clonado del `README.md` todavía apunta a `https://github.com/EthanTony/Preentrega_8_Coder.git`. Si el repositorio se renombra, actualizarla.
- `db.sqlite3` contiene datos reales (usuarios existentes y publicaciones). No recrear la base de datos.
- `media/posts/` contiene imágenes existentes; no borrarlas sin revisar la base.
- `docs/AGENTS.md` puede aparecer sin trackear en Git; no eliminarlo.
