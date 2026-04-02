# Guía de Implementación: Dashboard RAG en Angular

Esta guía detalla el paso a paso para replicar el archivo `boceto-modelo-rag.html` en un entorno de Angular utilizando sus mejores prácticas (Componentes Standalone, Signals, etc.) y manteniendo la estética intacta de Tailwind CSS.

---

## Paso 1: Configurar Tailwind CSS
Dado que el HTML original usa un script CDN con una configuración (`tailwind.config`) personalizada, debemos llevar esos valores al archivo `tailwind.config.js` de nuestro proyecto Angular.

1. Abre tu archivo `tailwind.config.js`.
2. Incluye los custom colors y tipografías en `theme.extend`:

```javascript
/** @type {import('tailwindcss').Config} */
module.exports = {
  darkMode: "class",
  content: [
    "./src/**/*.{html,ts}",
  ],
  theme: {
    extend: {
      colors: {
        "primary-fixed": "#d8e2ff",
        "primary-fixed-dim": "#adc6ff",
        "on-tertiary-fixed": "#351000",
        "primary": "#adc6ff",
        "on-surface-variant": "#c1c6d7",
        "secondary-container": "#26467d",
        "background": "#131313",
        "on-background": "#e5e2e1",
        "surface-container-highest": "#353534",
        "error": "#ffb4ab",
        "surface-container-high": "#2a2a2a",
        "surface-container-low": "#1c1b1b",
        "surface-container": "#201f1f",
        "surface": "#131313",
        "outline-variant": "#414755",
        "outline": "#8b90a0",
        "surface-bright": "#3a3939",
        // ... (Agrega el resto de colores definidos en el JSON del HTML original)
      },
      fontFamily: {
        "headline": ["Manrope", "sans-serif"],
        "body": ["Inter", "sans-serif"],
        "label": ["Inter", "sans-serif"]
      }
    },
  },
  plugins: [
    require('@tailwindcss/forms'),
    require('@tailwindcss/container-queries')
  ],
}
```

---

## Paso 2: Importar Dependencias de Fuentes e Íconos
Debes agregar las fuentes (Inter, Manrope, Outfit) y los íconos (Material Symbols Outlined) de forma global en tu archivo de entrada.

Edita el archivo `src/index.html` y coloca esto en el `<head>`:

```html
<!-- Google Fonts -->
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Manrope:wght@600;700;800&family=Outfit:wght@300;400;500;600;700;800&display=swap" rel="stylesheet" />

<!-- Material Symbols -->
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&display=swap" rel="stylesheet" />
```

Añade la clase `dark` a la etiqueta html:
```html
<html lang="en" class="dark">
```

---

## Paso 3: Estilos Globales
Mueve las etiquetas `<style>` que están en el HTML original a tu archivo de estilos principal (`src/styles.scss` o `src/styles.css`):

```scss
body {
  background-color: #000000;
  color: #e5e2e1;
  font-family: 'Inter', sans-serif;
  margin: 0;
}

.material-symbols-outlined {
  font-variation-settings: 'FILL' 0, 'wght' 400, 'GRAD' 0, 'opsz' 24;
  vertical-align: middle;
}

.glass-panel {
  background: rgba(28, 27, 27, 0.7);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
}

.no-scrollbar::-webkit-scrollbar {
  display: none;
}
```

---

## Paso 4: Arquitectura de Componentes
Para no tener un archivo con más de 300 líneas, es muy importante modularizar. Genera los siguientes componentes utilizando el CLI de Angular:

```bash
ng generate component layout/sidebar
ng generate component layout/topbar
ng generate component features/rag-dashboard
ng generate component features/rag-dashboard/components/upload-zone
ng generate component features/rag-dashboard/components/file-list
ng generate component features/rag-dashboard/components/preview-panel
```

---

## Paso 5: Descomponer el HTML

### 1. El contendor Principal (`app.component.html` o `rag-dashboard.component.html`)
Pega la estructura base y llama a los componentes internos:

```html
<div class="flex min-h-screen overflow-hidden">
  <!-- Sidebar Izquierdo -->
  <app-sidebar></app-sidebar>
  
  <!-- Contenido Principal -->
  <main class="flex-1 ml-64 flex flex-col min-h-screen bg-background relative overflow-hidden">
    <!-- Navbar Superior -->
    <app-topbar></app-topbar>
    
    <!-- Workspace de trabajo RAG -->
    <div class="flex flex-1 overflow-hidden p-6 gap-6 justify-between">
      <!-- Columna Izquierda (Subir archivo + Lista) -->
      <section class="flex-1 flex flex-col gap-8 max-w-4xl">
        <app-upload-zone></app-upload-zone>
        <app-file-list></app-file-list>
      </section>
      
      <!-- Columna Derecha (Preview) -->
      <app-preview-panel></app-preview-panel>
    </div>
    
    <!-- Background Decorative Elements -->
    <div class="absolute bottom-[-10%] right-[-5%] w-[600px] h-[600px] bg-primary/5 rounded-full blur-[120px] -z-10 pointer-events-none"></div>
    <div class="absolute top-[20%] left-[20%] w-[300px] h-[300px] bg-secondary-container/5 rounded-full blur-[80px] -z-10 pointer-events-none"></div>
  </main>
</div>
```

### 2. Sidebar (`sidebar.component.html`)
Copia todo el bloque correspondiente al `<aside class="fixed left-0 top-0...">` hasta cerrarlo `</aside>` y pégalo aquí. Extrae la lógica si usas un router (con `routerLink` en lugar de `href="#"`).

### 3. File List (`file-list.component.html`)
Separa los elementos de las tarjetas en un bucle `*ngFor` o `@for` de Angular. Ejemplo:

```html
<div class="overflow-y-auto no-scrollbar space-y-3">
  @for(file of files(); track file.id) {
    <div class="group flex items-center justify-between p-4 bg-surface-container-low hover:bg-surface-container-highest rounded-xl transition-all duration-300 border border-transparent hover:border-outline-variant/20">
      <!-- Icono y Nombre -->
      <div class="flex items-center gap-4">
        <div class="w-10 h-10 bg-surface-container flex items-center justify-center rounded-lg">
          <span class="material-symbols-outlined text-primary">description</span>
        </div>
        <div>
          <p class="font-body font-medium text-sm">{{ file.name }}</p>
          <p class="text-[10px] font-bold text-on-surface-variant uppercase tracking-widest">{{ file.size }} • {{ file.type }}</p>
        </div>
      </div>
      
      <!-- Estados y Acciones -->
      <div class="flex items-center gap-8">
        <!-- Estado HTML (Indexado/Procesando dinámico) -->
        <div class="flex items-center gap-2 px-3 py-1 bg-primary/10 border border-primary/20 rounded-full" *ngIf="file.status === 'indexed'">
          <span class="w-1.5 h-1.5 bg-primary rounded-full animate-pulse"></span>
          <span class="text-[10px] font-bold text-primary uppercase">Indexado</span>
        </div>
        
        <!-- Acciones Hover -->
        <div class="flex gap-2 opacity-0 group-hover:opacity-100 transition-opacity">
          <button (click)="previewFile(file)" class="p-2 hover:text-primary transition-colors">
            <span class="material-symbols-outlined text-lg">visibility</span>
          </button>
          <button (click)="deleteFile(file)" class="p-2 hover:text-error transition-colors">
            <span class="material-symbols-outlined text-lg">delete</span>
          </button>
        </div>
      </div>
    </div>
  }
</div>
```

---

## Paso 6: Lógica TypeScript recomendada (Usando Signals Angular 16+)
Para hacer interactivo el panel y conectar la lista de archivos con el panel de la derecha (Previsualización).

En tu servicio centralizado o en el componente padre (`rag-dashboard.component.ts`):

```typescript
import { Component, signal } from '@angular/core';

export interface RagFile {
  id: string;
  name: string;
  size: string;
  type: string;
  status: 'indexed' | 'processing';
  contentPreview?: string;
}

@Component({
  selector: 'app-rag-dashboard',
  standalone: true,
  // imports de app-upload-zone, app-file-list, app-preview-panel
  templateUrl: './rag-dashboard.component.html'
})
export class RagDashboardComponent {
  // Lista central de archivos subidos
  files = signal<RagFile[]>([
    { id: '1', name: 'datos_ventas_mensuales.txt', size: '12.4 KB', type: 'Texto Plano', status: 'indexed' },
    { id: '2', name: 'estrategia_comercial_2024.md', size: '8.2 KB', type: 'Markdown', status: 'processing' }
  ]);

  // Archivo seleccionado a visualizar en el aside derecho
  selectedPreview = signal<RagFile | null>(null);

  handleFileClick(file: RagFile) {
    this.selectedPreview.set(file);
  }

  handleDeleteRequest(fileId: string) {
    if(confirm('¿Estás seguro de borrar este archivo?')) {
        this.files.update(currentFiles => currentFiles.filter(f => f.id !== fileId));
        if(this.selectedPreview()?.id === fileId) {
            this.selectedPreview.set(null); // Borra el preview si era el seleccionado
        }
    }
  }
}
```

De esta manera el "Click" en el ojo dentro del `file-list` enviará un Output al padre y este le pasará por Input (Signal Input) la información correspondiente al componente `preview-panel`.
