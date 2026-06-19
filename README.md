# IVP · El Reflejo de Medusa

Prototipo conceptual interactivo para presentar el minijuego final de **Ilerda Viaje al Pasado** al Museu de Lleida.

La demo representa un enfrentamiento narrativo contra Medusa dentro de una arena ritual de Explora Ilerda. El jugador debe evitar la mirada petrificante, activar tres puntos de reflejo y usar el **Mirall de la Veritat** para romper la maldición.

## Stack

- React
- Vite
- Tailwind CSS
- Lucide React
- Web Audio API, sin archivos de audio externos
- SVG y CSS autocontenidos, sin imágenes remotas

## Funcionalidades incluidas

- Pantalla modal de bienvenida para presentación a cliente.
- Modo presentación con avance de estado, reinicio, repetición de fase final y pantalla completa.
- Máquina de estados completa del prototipo.
- Movimiento con WASD, flechas y controles táctiles.
- Detección simplificada de cono de mirada y cobertura por estatuas.
- Activación de tres reflejos.
- Fase final con timing para levantar el espejo.
- Derrota, petrificación y respawn por fase.
- Asistencia adaptativa tras varios fallos.
- Sonido sintetizado opcional, sin reproducción antes de interacción del usuario.
- Preferencia de movimiento reducido y control manual de animaciones.
- Panel cultural y panel de concepto para cliente.
- Diseño responsive para móvil, tablet y escritorio.

## Instalación

```bash
npm install
npm run dev
```

## Build de producción

```bash
npm run build
npm run preview
```

## Subir a GitHub

```bash
git init
git add .
git commit -m "Initial IVP Medusa prototype"
git branch -M main
git remote add origin <URL_DEL_REPOSITORIO>
git push -u origin main
```

## Créditos

Diseño y desarrollo conceptual por **Marcel Carrera · MarkleMake**.
