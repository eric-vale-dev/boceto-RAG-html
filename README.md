# RAG TeraBot - Boceto de Dashboard

Este repositorio contiene un boceto conceptual y visual para el dashboard de **RAG TeraBot**, una plataforma diseñada para el entrenamiento de modelos de IA con documentos propios de forma segura y eficiente para la organización TechnoKing. 

El objetivo principal de este proyecto es ilustrar la interfaz de usuario (UI) y sentar las bases para su futura implementación en un framework frontend moderno.

---

## 📌 Descripción General

El boceto actual simula el entorno de trabajo donde los usuarios pueden gestionar la ingesta de documentos para un motor RAG (Retrieval-Augmented Generation). Incluye la estructura visual para cargar archivos, monitorear su estado de vectorización y previsualizar la información fragmentada que será enviada al modelo de lenguaje (LLM).

### Características Principales del Prototipo
* **Carga de Documentos:** Interfaz (Drag & Drop simulado) para subir archivos fuente soportados (`.txt` y `.md`) con un límite de hasta 50MB.
* **Gestión de Archivos:** Listado de documentos cargados con indicadores visuales de estado, como "Indexado" o "Procesando".
* **Previsualización de Datos:** Un panel lateral interactivo (estilo *glassmorphism*) que permite inspeccionar el contenido del archivo y visualizar cómo el motor RAG estructura la información.

---

## 🛠️ Tecnologías y Estilos (Boceto Original)

El prototipo estático fue construido utilizando:
* **HTML5** semántico.
* **Tailwind CSS** (vía CDN) con una paleta de colores personalizada (modo oscuro por defecto).
* **Google Fonts:** Tipografías *Inter*, *Manrope* y *Outfit* para optimizar la legibilidad.
* **Material Symbols:** Íconos de Google para la interfaz gráfica.

---

## 🚀 Guía de Implementación a Angular

Aunque el boceto inicial es un archivo estático, se incluye una guía detallada (`guia_implementacion_angular.md`) para migrar esta interfaz a un entorno de **Angular** aplicando las mejores prácticas actuales.

### Pasos de la Migración
1. **Configuración de Tailwind CSS:** Traslado de la configuración de colores (`theme.extend`) del CDN al archivo `tailwind.config.js` del proyecto.
2. **Modularización de Componentes:** División del layout monolítico en componentes Standalone como `sidebar`, `topbar`, `upload-zone`, `file-list` y `preview-panel`.
3. **Gestión de Estado Moderno:** Utilización de **Signals (Angular 16+)** para manejar reactivamente la lista central de archivos subidos y la selección del archivo activo en el panel de previsualización.

---

> **Nota:** Este repositorio es un punto de partida
