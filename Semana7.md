# Documentación del Panel de Administración de Joomla (Versión 5.4.10)

Este documento describe las funcionalidades principales visibles en el **Home Dashboard** (Panel de Inicio) de Joomla que se muestra en la imagen.

![alt text](image.png)

## 1. Barra Superior (Header)
![alt text](image-1.png)
* **Logo de Joomla / Home Dashboard:** Enlace rápido para regresar siempre a la vista principal del panel de administración.
* **Versión del Sistema (`5.4.10`):** Indica la versión exacta de Joomla que está instalada actualmente (nota: aunque se mencionó 4.10, la captura muestra Joomla 5.4.10).
* **Take a Tour (Hacer un recorrido):** Despliega guías interactivas paso a paso para ayudar a los usuarios nuevos a entender cómo usar las distintas funciones del panel.
* **Post Installation Messages (Mensajes post-instalación):** Muestra alertas o notificaciones importantes tras instalar o actualizar Joomla (en la imagen indica `2` mensajes pendientes).
* **Nombre del Sitio (`mi_webb1`):** Enlace directo con icono de ventana externa que abre la vista pública (Frontend) del sitio web en una nueva pestaña.
* **User Menu (Menú de Usuario):** Permite editar el perfil del administrador actual, cambiar la contraseña, configurar preferencias de accesibilidad o cerrar sesión.


## 2. Barra Lateral Izquierda (Menú de Navegación)
![alt text](image-3.png)

Contiene los accesos directos colapsados (iconos) a las secciones principales del CMS:
* **Toggle Menu (Botón superior):** Expande o contrae la barra lateral para mostrar los nombres completos de cada sección.
* **Home Dashboard (Icono de casa):** Vista principal del panel de control.
* **Content / Contenido (Icono de documento):** Acceso a la gestión de artículos, categorías, artículos destacados y gestor multimedia.
* **Menus / Menús (Icono de lista):** Creación y administración de los menús de navegación del sitio web.
* **Components / Componentes (Icono de pieza de rompecabezas):** Acceso a aplicaciones integradas y extensiones complejas (como contactos, banners, redirecciones, etiquetas, etc.).
* **Users / Usuarios (Icono de grupo de personas):** Gestión de cuentas de usuario, grupos, niveles de acceso y permisos.
* **System / Sistema (Icono de llave inglesa):** Configuración global, mantenimiento, plantillas, idiomas y gestión de extensiones.
* **Help / Ayuda (Icono de información `i`):** Acceso directo a la documentación oficial y recursos de soporte de Joomla.
# Home Dashboard
## 1. Módulo: Site (Sitio)

![alt text](image-5.png)


Proporciona accesos directos a las tareas de gestión de contenido más frecuentes (muchos incluyen un botón **`+`** para crear un elemento nuevo directamente):
* **Users (Usuarios):** Administrar los usuarios registrados en el sitio, sus roles y permisos.
* **Articles (Artículos):** Crear, editar, publicar o eliminar las páginas y entradas de contenido del sitio web.
* **Article Categories (Categorías de artículos):** Organizar y estructurar los artículos por temáticas o secciones.
* **Media (Medios):** Gestor de archivos para subir, organizar y eliminar imágenes, documentos y otros recursos multimedia.
* **Modules (Módulos):** Administrar los bloques de contenido o funcionalidades que se muestran alrededor del contenido principal (como menús, buscadores, pies de página, etc.).
* **Plugins:** Gestionar pequeños fragmentos de código que extienden las capacidades de Joomla y se ejecutan ante eventos específicos del sistema.


## 2. Módulo: System (Sistema)
![alt text](image-6.png)
Herramientas clave de mantenimiento y configuración técnica:
* **Global Checkin (Desbloqueo global):** Libera elementos (artículos, módulos, etc.) que quedaron bloqueados porque un usuario los estaba editando y cerró su navegador sin guardar o cancelar.
* **Cache (Caché):** Permite limpiar los archivos temporales almacenados para mejorar el rendimiento y asegurar que se muestren los cambios recientes del sitio.
* **Global Configuration (Configuración global):** Controla los ajustes maestros de todo el sitio web (nombre del sitio, estado en línea/fuera de línea, configuración de SEO/URLs amigables, base de datos, servidor de correo y permisos globales).


## 3. Módulo: Notifications (Notificaciones)
![alt text](image-7.png)

Panel de estado y salud del sistema mediante tarjetas de colores:
* **Automated Updates unavailable (Naranja):** Advierte que las actualizaciones automáticas no están disponibles o configuradas en este entorno.
* **Joomla is up to date (Verde):** Confirma que el núcleo de Joomla está actualizado a su última versión estable.
* **Extensions are up to date (Verde):** Indica que todos los componentes, módulos y plugins instalados tienen sus últimas versiones.
* **Tarjetas inferiores (Verdes):** Muestran el estado de solicitudes de privacidad pendientes (`No urgent privacy requests`) y comprobaciones adicionales del sistema sin alertas críticas.


## 4. Módulo: Sample Data (Datos de Ejemplo)
![alt text](image-8.png)
* **Blog Sample Data:** Permite instalar con un clic (`Install`) contenido de demostración preconfigurado (artículos de ejemplo, etiquetas, campos personalizados y flujos de trabajo) ideal para aprender cómo funciona la estructura de un blog en Joomla o para realizar pruebas de diseño.

## Content
![alt text](image-9.png)

Este menú despliega todas las herramientas destinadas a la creación, organización y gestión del contenido principal y los bloques visuales del sitio web en Joomla:

* **Content Dashboard (Icono de cuadrícula a la derecha):** Abre un panel resumen dedicado exclusivamente a las estadísticas y accesos rápidos de la sección de contenido.
* **Articles (Artículos) [`+`]:** Permite gestionar todas las páginas y publicaciones del sitio (crear, editar, publicar, archivar o eliminar). El botón **`+`** crea un nuevo artículo directamente.
* **Categories (Categorías) [`+`]:** Sirve para estructurar y agrupar los artículos en secciones o temáticas jerárquicas. El botón **`+`** permite crear una categoría nueva al instante.
* **Featured Articles (Artículos destacados):** Muestra y administra únicamente los artículos marcados como "destacados", los cuales suelen aparecer en la página principal del sitio
* **Fields (Campos personalizados):** Permite crear atributos o datos adicionales (como fechas, precios, ubicaciones o listas desplegables) que se añaden a los formularios de los artículos
* **Field Groups (Grupos de campos):** Sirve para organizar y agrupar varios campos personalizados dentro de una misma pestaña al momento de editar un artículo
* **Media (Medios):** Abre el gestor de archivos multimedia para subir, organizar en carpetas o eliminar imágenes, documentos PDF y otros recursos del servidor
* **Site Modules (Módulos del sitio) [`+`]:** Administra los bloques de contenido o funciones que se muestran en la parte pública (Frontend) del sitio web, como menús, banners, buscadores o pies de página. El botón **`+`** crea un módulo público nuevo
* **Administrator Modules (Módulos de administración) [`+`]:** Gestiona los bloques y paneles informativos que aparecen dentro del propio panel de control (Backend) para los administradores. El botón **`+`** permite añadir un nuevo módulo interno

## Menus
![alt text](image-10.png)

Este menú permite crear, organizar y administrar la estructura de navegación del sitio web en Joomla[cite: 3]:

* **Menus Dashboard (Icono de cuadrícula a la derecha):** Abre un panel de resumen con accesos directos y estadísticas relacionadas con los menús del sitio[cite: 3].
* **Manage (Administrar):** Permite crear nuevos menús, editar títulos y tipos de menú, reconstruir el árbol de navegación o eliminar menús existentes[cite: 3].
* **All Menu Items (Todos los elementos de menú):** Muestra una vista consolidada de todos los enlaces o ítems creados en los distintos menús para filtrarlos, ordenarlos o editarlos en conjunto[cite: 3].
* **Site (Subencabezado de sitio):** Agrupa los menús activos que pertenecen a la parte pública (Frontend) del sitio web[cite: 3].
* **Main Menu (Menú principal) [Icono de casa] [`+`]:** Administra los enlaces del menú principal del sitio (el icono de casa indica que contiene la página de inicio o *Home* predeterminada)[cite: 3]. El botón **`+`** permite agregar un nuevo elemento de menú directamente[cite: 3].


## Components

![alt text](image-11.png)

Este menú agrupa las aplicaciones integradas y extensiones principales que añaden funcionalidades específicas al sitio web en Joomla:

* **Components Dashboard (Icono de cuadrícula a la derecha):** Abre un panel resumen con accesos directos y vistas generales de los componentes instalados.
* **Banners:** Permite crear, gestionar y programar anuncios publicitarios o gráficos promocionales, además de registrar impresiones, clics y clientes asociados.
* **Contacts (Contactos):** Administra directorios de personas o departamentos y permite generar formularios de contacto individuales para los usuarios del sitio.
* **News Feeds (Canales de noticias):** Sirve para importar y mostrar contenido externo en formato RSS o Atom proveniente de otros sitios web.
* **Smart Search (Búsqueda inteligente):** Gestiona el motor de búsqueda avanzado del sitio, permitiendo indexar el contenido, revisar términos buscados y configurar filtros de resultados.
* **Tags (Etiquetas):** Permite crear y administrar palabras clave transversales para clasificar y relacionar artículos, contactos o categorías sin depender de su jerarquía.


## Users
![alt text](image-12.png)

Este menú reúne las opciones para administrar cuentas de usuario, roles, permisos de acceso, privacidad, auditoría y comunicación interna en Joomla:

* **Users Dashboard (Icono de cuadrícula a la derecha):** Abre un panel resumen con accesos directos y vistas generales relacionadas con la gestión de usuarios.
* **Manage (Administrar) [`+`]:** Permite crear, editar, bloquear, activar o eliminar cuentas de usuario y asignarlas a grupos. El botón **`+`** abre directamente el formulario para crear un usuario nuevo.
* **Groups (Grupos):** Permite definir y organizar grupos de usuarios (por ejemplo, *Registered*, *Author*, *Editor*, *Manager*, *Administrator*) con jerarquías de permisos.
* **Access Levels (Niveles de acceso):** Configura qué grupos de usuarios pueden ver determinados contenidos, módulos, menús o elementos del sitio (como *Public*, *Guest*, *Registered* o *Special*).
* **Fields (Campos personalizados):** Añade campos adicionales a los perfiles de usuario (como teléfono, cargo, empresa o enlaces) para recopilar información extra.
* **Field Groups (Grupos de campos):** Agrupa varios campos personalizados de usuario en pestañas ordenadas dentro del formulario de perfil.
* **User Notes (Notas de usuario):** Permite registrar observaciones o avisos internos asociados a un usuario específico para seguimiento administrativo.
* **User Note Categories (Categorías de notas de usuario):** Organiza las notas de usuario en categorías temáticas para filtrarlas y clasificarlas mejor.
* **Privacy (Privacidad) [Icono de cuadrícula a la derecha]:** Gestiona solicitudes de privacidad, consentimientos y exportación o eliminación de datos personales; el icono de cuadrícula abre su panel propio de privacidad.
* **User Actions Log (Registro de acciones de usuario):** Muestra un historial de auditoría con las acciones realizadas en el panel (como inicios de sesión, creación o edición de artículos y cambios de configuración).
* **Mass Mail Users (Correo masivo a usuarios):** Permite enviar un correo electrónico masivo a uno o varios grupos de usuarios seleccionados desde la administración.
* **Messaging (Mensajería):** Gestiona el sistema de mensajería privada interna entre usuarios administradores del sitio.