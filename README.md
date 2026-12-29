# 🇦🇷 OpenArgentOS (Cinnamon & Xfce)

**OpenArgentOS** es una distribución de Linux personalizada basada en **Debian Trixie estable**, optimizada para ofrecer un Sistema Operativo liviano, elegante y listo para usar en el trabajo diario, producción de codigo, en la oficina, en la escuela, juegos o donde sea...., OpenArgentOS se adapta a tu ritmo.

Combinando la estética cuidada y moderna de **Cinnamon** con la eficiencia extrema de **Xfce**, OpenArgentOS está diseñada tanto para maximizar el rendimiento en equipos con recursos moderados como para brindar fluidez total en sistemas modernos.

* Edicion Cinnamon
<img width="1440" height="900" alt="wallpaper cinnamon" src="https://github.com/user-attachments/assets/28c363dc-2680-4c41-bbf2-8c6f537b02c3" />

<img width="1440" height="900" alt="wallpaper3" src="https://github.com/user-attachments/assets/2a90d712-9d1c-4030-ab70-60fbe2a9a945" />

<img width="1440" height="900" alt="wallpaper2" src="https://github.com/user-attachments/assets/3b9d999d-fe31-4314-90b5-6a1bd7952d16" />

* Edicion Xfce

<img width="1440" height="900" alt="wallpaper-xfce2-1 3 0 png" src="https://github.com/user-attachments/assets/9405ddc9-377e-4e43-ac10-81c244814305" />
<img width="1440" height="900" alt="wallpaper-xfce3-1 3 0 png png" src="https://github.com/user-attachments/assets/40de735c-19e4-4138-8dbb-b2b2465359ea" />
<img width="1440" height="900" alt="wallpaper-xfce-1 3 0" src="https://github.com/user-attachments/assets/b1897935-b925-4322-a827-9e6bea046547" />

---

## ✨ Características Principales

- **Dos Entorno de Escritorio:**
  - **Cinnamon:** Configurado con paneles semitransparentes y un diseño cuidado fuera de la caja.
  - **Xfce:** Ajustado para un consumo mínimo de RAM y respuesta ultra rápida.
- **Instalador Gráfico Calamares:** Proceso de instalación guiado, fluido y adaptado al sistema, con branding propio.
- **Aplicaciones propias:** Argent OpenDash (GTK4/Libadwaita),Argent Extrepo Manager, Argent Muscic Player, y mucho mas.... desarrolladas específicamente para este proyecto.
- **Configuración Out-of-the-Box:** Widget de clima integrado, pantalla de bienvenida y perfiles de usuario preconfigurados en `/etc/skel`, listos desde el primer inicio de sesión.
- **WineHQ preinstalado** y todo lo necesario para instalar y usar aplicaciones de Windows.

---

## 💻 Requisitos del Sistema

| Componente         | Requisito Mínimo | Recomendado      |
| ------------------ | ----------------- | ------------------ |
| **Procesador**     | 64-bit Dual Core  | 64-bit Quad Core  |
| **Memoria RAM**    | 2 GB               | 4 GB o superior   |
| **Almacenamiento** | 15 GB HDD          | 20 GB SSD          |
| **Pantalla**       | 1024 x 768         | 1920 x 1080        |

---

## 🛠️ Estructura del Repositorio

- `OpenArgentOS-Wallpapers/` — Fondos de pantalla oficiales del proyecto.
- `argentos-optimize.sh` — Optimizador de sistema para el usuario final: ajusta `swappiness` y `vfs_cache_pressure`, instala y activa `preload`, configura ZRAM (lz4, 50% de la RAM) y crea un swapfile de 4 GB si no existe.
- `limpiar-y-compilar.sh` — Script de build para desarrollo: sanitiza el equipo (historial de bash, cachés de navegador, archivos recientes, logs de journald) para que no viaje ningún rastro personal a la ISO, y encadena `coa destroy` → `coa tools skel` → `coa remaster` para dejar la imagen final en `/home/eggs/`.
- `LICENSE` — Licencia GPLv3.

> Este repositorio funciona como vidriera y documentación del proyecto. La receta completa de armado del sistema (branding de Calamares, configuración de `coa`, apps ArgentOS) vive en repos separados de cada herramienta.

---

## 🚀 Compilación de la Imagen ISO

OpenArgentOS se construye con **[coa](https://github.com/pieroproietti/penguins-eggs)**, la herramienta de remasterizado de Piero Proietti — no es una herramienta propia de este proyecto, y no queda instalada en el sistema final (se purga automáticamente durante la instalación).

Para generar tu propia ISO a partir de un sistema OpenArgentOS ya configurado:

```bash
sudo coa destroy
sudo coa tools skel
sudo coa remaster
```

O usá directamente `limpiar-y-compilar.sh` de este repo, que además sanitiza el equipo (borra historial, cachés de navegador y logs) antes de encadenar los tres pasos, para que no viaje ningún rastro personal del desarrollador a la ISO final.

La ISO resultante queda en `/home/eggs/`.

---

## 📥 Descarga de la ISO

Las imágenes ISO oficiales, listas para grabar en un pendrive (con Ventoy, Rufus o el comando `dd`), están alojadas en Mediafire:

| Edición  | Descarga | SHA256 |
| -------- | -------- | ------ |
| Cinnamon | [Descarger](https://www.mediafire.com/file/02xok8dpe4aqyzw/openargentos-cinnamon-v1.3.0.iso/file) | `a07af2cd89cbc72095045fa2b99bfb9fc74476a35905ca2ae9985d396153a49e` |
| Xfce     | [Descargar](https://www.mediafire.com/file/sccaxyhzjh40u3d/openargentos-xfce-V1.3.0.iso/file) | `21c86b4e688ee83b6c0228eb60d6608cb9dea2ed9fa46c0cf0bd0383124995e1` |

## Nuevo: 

* Enlaces torrent en la sección de release, para una descarga más rápida y segura

* Kernel 6.12.122 LTS para una mayor compatibilidad y estabilidad, pudiendo actualizar a uno más moderno con OpenArgentOS kernel Mánager 

* Argent Opendash Gtk4 Libadwaita, un monitor y administrador del sistema con muchas funciones 

* Argent Music Player ahora no se olvida del tema elegido

* Argent Multimedia Player, un centro multimedia para reproducir musica o video local, IPTV para cargar tus listas m3u8, YouTube, para ver y descargar videos de YouTube ya sea la música 🎵 o el video completo 

* Argen Code: un editor de código para trabajar con tu código 

* OpenArgentOS kernel Mánager: una aplicación muy completa para gestionar todo lo relacionado al kernel, pudiendo gestionar el instalado, descargar uno más reciente, y muchas funciones más....

* Argent Store: una tienda alternativa para ver las Argent Apps, aplicaciones más conocidas, flatpack y la posibilidad de instalar appimages

### 💡 Tip de seguridad

Después de descargar la ISO, verificá su integridad antes de usarla, comparando el resultado con el hash publicado en la tabla de arriba — si no coincide, no la uses, volvé a descargarla.

---

## ☕ Apoyá el desarrollo de OpenArgentOS

OpenArgentOS es un proyecto independiente y de código abierto. Si la distro te sirve para trabajar en tu taller, te ahorra tiempo o simplemente querés colaborar para mantener el desarrollo activo, podés apoyar el proyecto:

**🇦🇷 Desde Argentina (Mercado Pago):**
- 💳 Alias MP: `tavo.78.ok`
- 🔗 CVU: `0000003100099682904311`

**🌎 Desde el exterior (PayPal):**
- 💙 [paypal.me/GustavoCuevas582](https://paypal.me/GustavoCuevas582)

¡Cada aporte ayuda un montón a seguir puliendo el sistema, mantener los repositorios y probar las ISOs en más equipamiento! 🙌

---

## 📄 Licencia

Este proyecto es de código abierto y está distribuido bajo la licencia **GPLv3**.
