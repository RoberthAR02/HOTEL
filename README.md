# Hotel Terra - Guia Rapida (Nivel Principiante)

## 1) Que es este proyecto
Este proyecto es una pagina web de hotel hecha con PHP, HTML, CSS y Bootstrap.

Objetivo:
- Mostrar informacion del hotel.
- Navegar entre secciones.
- Tener un panel de administrador basico para practica.

## 2) Estructura MVC usada (simple)
- `Vista/`: pantallas que ve el usuario.
- `Controlador/`: JavaScript para interacciones de la interfaz.
- `Modelo/`: reservado para datos y reglas futuras.

## 3) Rutas principales
- Inicio general: `index.php`
- Entrada auxiliar: `Inicio/index.php`
- Vistas:
  - `Vista/Views/inicio/index.php`
  - `Vista/Views/servicios/index.php`
  - `Vista/Views/habitaciones/index.php`
  - `Vista/Views/reservas/index.php`
  - `Vista/Views/ubicacion/index.php`
- Panel admin:
  - `Vista/Views/admin/index.php`

## 4) Panel de administrador (demo)
Credenciales de practica:
- Usuario: `admin`
- Clave: `1234`

Que permite:
- Iniciar sesion.
- Ver tarjetas de resumen.
- Ver una tabla de reservas recientes (ejemplo).
- Cerrar sesion.

## 5) Imagenes
Las carpetas de imagenes ya quedaron preparadas para cambiar solo archivos.

Principal:
- `Vista/assets/img/principal/hero/`
- `Vista/assets/img/principal/galeria/`
- `Vista/assets/img/principal/promociones/`
- `Vista/assets/img/principal/testimonios/`

## 6) Como ejecutar en XAMPP
1. Copiar la carpeta `Proyecto_Hotel_Progra_3_HTML` a `htdocs`.
2. Encender Apache en XAMPP.
3. Abrir en navegador:
   - `http://localhost/Proyecto_Hotel_Progra_3_HTML/index.php`

## 7) Guion corto para exponer (novato)
1. Explicar que usamos PHP para correr el sitio como servidor web.
2. Mostrar menu y navegacion entre secciones.
3. Mostrar formulario de reservas con envio POST.
4. Entrar al panel admin con `admin / 1234`.
5. Mostrar cierre de sesion y regreso al sitio publico.
6. Explicar que cada enlace y bloque tiene comentarios para facilitar aprendizaje.

## 8) Nota importante
Este proyecto es educativo. El login del admin es de demostracion (no es seguridad real de produccion).
