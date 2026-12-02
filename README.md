# Preentrega 11 – Blog Django

Aplicación web desarrollada con Django que permite administrar publicaciones mediante operaciones CRUD, incluyendo la carga y visualización de imágenes, autenticación de usuarios y un perfil privado para cada persona registrada.

Este proyecto continúa el desarrollo de las entregas anteriores y conserva funcionalidades como búsqueda, paginación, permisos por autor, estados de publicación y administración desde Django Admin.

## Tecnologías utilizadas

- Python 3.14.7
- Django 5.2.18
- SQLite
- Pillow 13.0.0
- python-decouple
- Bootstrap 5.3.3
- HTML, CSS y JavaScript
- Git y GitHub

## Funcionalidades

### Gestión de publicaciones (CRUD)

- **Crear:** registrar nuevas publicaciones.
- **Consultar:** visualizar el listado y el detalle de cada publicación.
- **Actualizar:** modificar la información y la imagen de una publicación existente.
- **Eliminar:** borrar publicaciones mediante una pantalla de confirmación.

Cada publicación contiene título, contenido, autor, estado, fecha de creación e imagen opcional.

### Gestión de imágenes

El modelo `Post` incorpora el campo:

```python
image = models.ImageField(
    upload_to="posts/",
    blank=True,
    null=True,
    verbose_name="Imagen"
)
```

El campo `image` permite adjuntar una imagen a cada publicación. Su carácter opcional (`blank=True` y `null=True`) permite crear y conservar publicaciones sin necesidad de cargar una imagen.

Las imágenes de las publicaciones se almacenan dentro de `media/posts/`.

### Autenticación y registro

- Registro de nuevos usuarios.
- Inicio y cierre de sesión.
- Logout exclusivamente por `POST` con protección CSRF.
- Mensajes de confirmación y retroalimentación.
- Validación de contraseñas mediante los validadores de Django.

### Perfil de usuario

Cada usuario dispone de un perfil privado. El modelo `Perfil` se relaciona con `User` mediante `OneToOneField` y contiene:

```python
class Perfil(models.Model):
    user = models.OneToOneField(
        settings.AUTH_USER_MODEL,
        on_delete=models.CASCADE,
        related_name="perfil",
        verbose_name="Usuario",
    )
    biografia = models.TextField(blank=True, verbose_name="Biografía")
    avatar = models.ImageField(
        upload_to="perfiles/",
        blank=True,
        null=True,
        verbose_name="Avatar",
    )
    link_web = models.URLField(blank=True, verbose_name="Sitio web")
```

Características del perfil:

- Solo el usuario autenticado puede consultar y editar su propio perfil.
- No existe una ruta pública para consultar perfiles de terceros.
- El registro crea el perfil explícitamente mediante `Perfil.objects.create(user=usuario)`.
- Los perfiles de usuarios creados fuera del registro se generan de forma segura con `get_or_create()` al acceder al perfil.
- Los avatares se almacenan en `media/perfiles/`.
- La biografía, el avatar y el enlace web son opcionales.

### Otras funcionalidades

- Permisos de edición y eliminación para autores y administradores.
- Gestión de publicaciones mediante estados: borrador, publicado y archivado.
- Búsqueda de publicaciones por título o contenido.
- Paginación del listado.
- Administración de los modelos `Post` y `Perfil` desde Django Admin.
- Páginas de inicio y acerca de.
- Mensajes de confirmación y retroalimentación al usuario.

## Rutas principales

| Ruta | Función | Acceso |
|---|---|---|
| `/` | Listado de publicaciones | Público |
| `/inicio` | Página de inicio | Público |
| `/acerca` | Página informativa | Público |
| `/posts/new/` | Crear publicación | Usuario autenticado |
| `/posts/<id>/` | Detalle de publicación | Público para publicadas |
| `/posts/<id>/edit/` | Editar publicación | Autor o staff |
| `/posts/<id>/delete/` | Eliminar publicación | Autor o staff |
| `/accounts/register/` | Registro | Público |
| `/accounts/login/` | Inicio de sesión | Público |
| `/accounts/logout/` | Cierre de sesión | POST autenticado |
| `/accounts/profile/` | Perfil del usuario | Usuario autenticado |
| `/accounts/profile/edit/` | Editar perfil | Usuario autenticado |

## Instalación y configuración

### 1. Clonar el repositorio

```bash
git clone <URL-DEL-REPOSITORIO>
cd <CARPETA-DEL-PROYECTO>
```

### 2. Crear y activar el entorno virtual

En Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 3. Instalar dependencias

```bash
pip install -r requirements.txt
```

Pillow se instala junto con las demás dependencias del proyecto.

### 4. Configurar las variables de entorno

Crear un archivo `.env` en la raíz del proyecto y configurar las variables necesarias, tomando como referencia `.env.example`.

Por ejemplo:

```env
SECRET_KEY=tu_clave_secreta
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
```

No se debe publicar el archivo `.env` ni compartir sus claves privadas.

### 5. Aplicar migraciones

Antes de aplicar migraciones sobre una base con datos reales, se recomienda respaldar `db.sqlite3`.

```bash
python manage.py migrate
```

Las migraciones incluyen:

- `0001_initial`: creación inicial del modelo `Post`.
- `0002_post_estado_renombres`: renombres de campos y estados.
- `0003_perfil`: creación del modelo `Perfil`.
- `0004_perfiles_iniciales`: creación de perfiles para usuarios existentes.

### 6. Crear un superusuario

```bash
python manage.py createsuperuser
```

### 7. Iniciar el servidor

```bash
python manage.py runserver
```

La aplicación estará disponible en:

`http://127.0.0.1:8000/`

## Uso de la aplicación

### Registro e inicio de sesión

1. Acceder a “Registrarse” desde la navegación.
2. Completar usuario, correo opcional y contraseña.
3. Al guardar, se crea el usuario y su perfil asociado.
4. Iniciar sesión con las credenciales registradas.
5. Al autenticarse, la navegación muestra “Mi perfil” y “Cerrar sesión”.

### Consultar y editar el perfil

1. Iniciar sesión.
2. Seleccionar “Mi perfil” en la navegación.
3. Revisar el nombre de usuario, correo, fecha de registro, biografía, sitio web y publicaciones propias.
4. Seleccionar “Editar perfil”.
5. Modificar la biografía, el avatar o el enlace web.
6. Guardar los cambios.

El avatar es opcional. Si el usuario no tiene avatar, la interfaz muestra un placeholder con la inicial de su nombre de usuario.

### Crear una publicación con imagen

1. Iniciar sesión con una cuenta registrada.
2. Acceder a la opción para crear una publicación.
3. Completar el título y el contenido.
4. Seleccionar el estado de la publicación.
5. Elegir una imagen desde el equipo, si se desea.
6. Guardar el formulario.

El formulario utiliza `enctype="multipart/form-data"` para permitir el envío de archivos al servidor.

También es posible crear una publicación sin imagen, ya que el campo `image` es opcional.

### Visualizar publicaciones e imágenes

1. Acceder al listado de publicaciones.
2. Seleccionar una publicación para consultar su detalle.
3. Cuando existe una imagen asociada, esta se muestra en la página de detalle.

Las publicaciones sin imagen pueden consultarse normalmente.

### Editar una publicación

1. Iniciar sesión con la cuenta propietaria de la publicación o con una cuenta administradora.
2. Acceder al detalle de la publicación.
3. Seleccionar la opción de edición.
4. Modificar los campos necesarios.
5. Cargar una imagen nueva si se desea reemplazar la anterior.
6. Guardar los cambios.

### Eliminar una publicación

1. Acceder al detalle de la publicación.
2. Seleccionar la opción de eliminar.
3. Revisar la pantalla de confirmación.
4. Confirmar la eliminación.

### Búsqueda y paginación

El listado permite buscar publicaciones por título o contenido. Los resultados se presentan de manera paginada para facilitar su consulta. El listado público solo muestra publicaciones en estado **Publicado**.

### Administración

Django Admin permite administrar los modelos `Post` y `Perfil` desde el panel administrativo.

Para acceder:

`http://127.0.0.1:8000/admin/`

Se requiere una cuenta con permisos administrativos.

## Pruebas

Para verificar la configuración del proyecto:

```bash
python manage.py check
```

Para ejecutar las pruebas automatizadas:

```bash
python manage.py test
```

El proyecto cuenta actualmente con **58 pruebas** que cubren:

- Modelo `Post`, estados, orden y permisos.
- CRUD de publicaciones y protección de rutas.
- Búsqueda, paginación y páginas estáticas.
- Imágenes de publicaciones.
- Registro, login y logout.
- Modelo `Perfil`, creación explícita al registrarse y creación segura para usuarios existentes.
- Consulta y edición del perfil propio.
- Aislamiento entre perfiles de distintos usuarios.
- Avatar opcional y carga de archivos.
- Navegación según autenticación.

Se recomienda comprobar manualmente los siguientes escenarios:

- Registrar un usuario y verificar que se cree su perfil.
- Iniciar y cerrar sesión.
- Consultar y editar el perfil propio.
- Subir, conservar o quitar el avatar.
- Verificar que un usuario no pueda acceder al perfil de otro.
- Crear una publicación con imagen.
- Crear una publicación sin imagen.
- Consultar una publicación con imagen.
- Consultar una publicación sin imagen.
- Editar una publicación y reemplazar su imagen.
- Eliminar una publicación mediante la confirmación correspondiente.
- Verificar la búsqueda y paginación.
- Comprobar los permisos de edición y eliminación.

## Estructura general del proyecto

```text
blog_django/
│
├── blog_project/
│   ├── settings.py
│   └── urls.py
│
├── posts/
│   ├── migrations/
│   │   ├── 0001_initial.py
│   │   ├── 0002_post_estado_renombres.py
│   │   ├── 0003_perfil.py
│   │   └── 0004_perfiles_iniciales.py
│   ├── static/
│   │   └── posts/css/estilos.css
│   ├── templates/
│   │   └── posts/
│   │       ├── base.html
│   │       ├── inicio.html
│   │       ├── acerca.html
│   │       ├── post_list.html
│   │       ├── post_detail.html
│   │       ├── post_form.html
│   │       └── post_confirm_delete.html
│   ├── forms.py
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
│
├── templates/
│   ├── 403.html
│   ├── accounts/
│   │   ├── profile.html
│   │   └── profile_form.html
│   ├── partials/
│   │   ├── form_fields.html
│   │   └── pagination.html
│   └── registration/
│       ├── login.html
│       └── register.html
│
├── media/
│   ├── perfiles/
│   └── posts/
│
├── manage.py
├── requirements.txt
├── .env.example
└── README.md
```

## Autor

Proyecto desarrollado como parte del curso de Python – Preentrega 11.
