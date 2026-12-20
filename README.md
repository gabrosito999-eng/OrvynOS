# OrvynOS

![C](https://shields.io)
![Architecture](https://shields.io)
![Version](https://shields.io)
![Status](https://shields.io)

**OrvynOS** es un sistema operativo *bare-metal* de código abierto desarrollado desde cero en lenguaje **C**, con una estética retro inspirada en la computación clásica de 1999. 

Construido sin depender de kernels externos ni librerías estándar del sistema, OrvynOS ofrece un entorno gráfico y de consola ligero, directo al hardware y completamente funcional.

---

## Características Principales

* **Kernel Bare-Metal en C:** Arranque mediante GRUB con soporte para ratón PS/2 y ejecución directa sobre hardware x86.
* **OrvynFS (Sistema de Archivos Integrado):** Almacenamiento nativo para gestionar archivos en el sistema.
* **Aplicaciones y Herramientas:**
  * **Pzet Paint:** Editor gráfico integrado.
  * **Notepad:** Bloc de notas con soporte para saltos de línea.
  * **Lewis AI:** Asistente integrado en el sistema.
  * **GTG Browser & Wi-Fi Bridge:** Conectividad y navegación básica.
  * **Calculadora y Neofetch:** Utilidades de cálculo e información del sistema.
* **Gestor de Paquetes (`prmiss opkg`):** Soporte para gestión de paquetes en vivo.

---

## Comandos Disponibles

Dentro de la consola de OrvynOS puedes utilizar las siguientes instrucciones básicas:

| Comando | Descripción |
| :--- | :--- |
| `ls` | Lista todos los archivos almacenados en OrvynFS. |
| `cat <archivo>` | Muestra en pantalla el contenido de un archivo específico. |
| `neofetch` | Muestra la información técnica y versión del sistema. |

---

## Cómo Probar y Descargar (Imágenes `.iso`)

No necesitas compilar el código fuente para probar el sistema. Puedes descargar directamente las imágenes **`.iso` booteables** de todas las versiones desde el servidor oficial:

👉 **[Descargar OrvynOS Official Download Center](https://orvynos-download.netlify.app)**

### Ejecutar en Máquina Virtual (QEMU / VirtualBox)

Una vez descargado el archivo `.iso` (por ejemplo, `orvynos-v0.2.9.iso`), puedes iniciarlo fácilmente en **QEMU**:

```bash
qemu-system-i386 -cdrom orvynos-v0.2.9.iso -m 128M
```

*(También puedes montar la imagen `.iso` directamente en VirtualBox, VMware o grabarla en una unidad USB para probar en hardware real).*

---

## Historial de Versiones y Hoja de Ruta (Roadmap)

* [x] **v0.2.6 - v0.2.6.1:** Versión base con OrvynFS, Launcher, estabilización y soporte de ratón PS/2.
* [x] **v0.2.7 (Neural Edition):** Incorporación de Lewis AI, Calculadora y Neofetch.
* [x] **v0.2.8:** Arranque con GRUB Boot, GTG Browser y Wi-Fi Bridge.
* [x] **v0.2.9 (Actual):** Incorporación de Pzet Paint, Notepad con salto de línea y `prmiss opkg` en vivo.
* [ ] **OrvynOS Revolution (Próximamente):** Gran actualización de arquitectura y expansión de capacidades del sistema.

---

## Autor y Comunidad

Desarrollado por **Gabriel** (`@gabrosito999-eng`).

* **Web Oficial / Descargas:** [orvynos-download.netlify.app](https://orvynos-download.netlify.app)
* **TikTok:** [@_mnt_c_users_gabriel](https://www.tiktok.com/@_mnt_c_users_gabriel) — Sigue el desarrollo diario, pruebas en vivo y avances de la versión *Revolution*.
* **Contribuciones:** Las sugerencias, reportes de errores y *pull requests* son bienvenidos.
