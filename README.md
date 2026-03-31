# 🛠️ Unificador de PDFs para Google Colab

Este script proporciona una interfaz gráfica interactiva dentro de **Google Colab** para cargar, ordenar y combinar múltiples archivos PDF en un solo documento de forma rápida y sencilla.

## 🚀 Características

* **Interfaz Interactiva:** Utiliza `ipywidgets` para una experiencia de usuario fluida.
* **Carga Múltiple:** Sube varios archivos simultáneamente.
* **Reordenamiento dinámico:** Cambia el orden de los PDFs mediante botones de flechas (▲/▼) antes de unirlos.
* **Gestión de archivos:** Opción para eliminar archivos específicos de la lista o vaciarla por completo.
* **Descarga Automática:** Genera el archivo final `documento_unido.pdf` y lo descarga automáticamente al equipo local.

## 📋 Requisitos

El script está diseñado específicamente para ejecutarse en el entorno de **Google Colab**. Utiliza las siguientes librerías:

* `PyPDF2`: Para la manipulación y unión de los archivos PDF.
* `ipywidgets`: Para la creación de la interfaz de usuario.
* `google.colab`: Para la gestión de carga y descarga de archivos en la nube.

## 🛠️ Instalación y Uso

1.  **Abrir en Colab:** Sube el archivo `.py` o copia el código en una nueva libreta (`.ipynb`) de Google Colab.
2.  **Instalar Dependencias:** El script instalará automáticamente `PyPDF2` en la primera celda:
    ```python
    !pip install PyPDF2
    ```
3.  **Ejecutar el Script:** Ejecuta la celda principal para desplegar la interfaz.
4.  **Cargar Archivos:** Haz clic en el botón **"1. Cargar PDFs"** y selecciona tus documentos.
5.  **Organizar:** Utiliza las flechas para establecer el orden deseado de las páginas.
6.  **Unir:** Haz clic en **"2. Unir y Descargar PDF"**. El proceso comenzará y el archivo resultante se descargará en unos segundos.

## 📂 Estructura del Código

* **Lógica de Estado:** Mantiene una lista de nombres de archivos y sus contenidos en memoria (`BytesIO`).
* **Renderizado Dinámico:** La función `render_file_list()` actualiza la vista cada vez que se sube, mueve o borra un archivo.
* **Procesamiento:** Utiliza `PdfMerger` de la librería `PyPDF2` para realizar la unión técnica sin pérdida de calidad.

## ⚠️ Observaciones y Notas

* **Carga por lotes:** Si se desea trabajar con muchos archivos, suba por lote de 3 a 4 archivos siempre que estos no sean tan grandes de forma individual, ya que depende de la velocidad de la internet y conexión para la carga de estos.
* **Memoria Volátil:** Los archivos se procesan en la memoria temporal de la sesión de Colab. Al cerrar la pestaña o reiniciar el entorno, la lista de archivos cargados se borrará.
* **Navegador:** Asegúrate de permitir las ventanas emergentes (pop-ups) en tu navegador para que la descarga automática funcione correctamente.

---
*Desarrollado para facilitar la gestión de documentos PDF de forma gratuita y sin necesidad de instalar software local complejo.*
