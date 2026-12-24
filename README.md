# Misión 120 — Español

Entrenador oral para el control administrativo (8.º, 10.º y 11.º grados).
Funciona como sitio estático, sin dependencias externas ni servidor.

## Publicación
En GitHub, Settings → Pages → Deploy from a branch → main / (root) → Save.
Abrir index.html directamente también funciona (la grabación requiere un contexto seguro).

## Contenido
92 preguntas y 510 expresiones del material de preparación. Las rutas de repaso usan la numeración impresa de los libros de 10.º y 11.º de N. A. Kondrashova y S. V. Kostyleva (ed. 2023). Los mapas y las traducciones son apoyos originales; las lecturas y temas no localizados se marcan como ampliación o lectura de clase.

- data.js: preguntas, grado, tema, vocabulario español/ruso, plan y referencias.
- app.js: interfaz, ejercicios, cronómetro, síntesis de voz, grabación opcional y estadísticas.
- style.css: diseño adaptativo.

El 8.º grado incluye 42 preguntas en cuatro temas; 4 están marcadas como complementarias y no se seleccionan en Simulacro. El 10.º y el 11.º mantienen 25 preguntas cada uno.

## Privacidad
El progreso se guarda localmente en localStorage. La grabación de audio es opcional, temporal y nunca se sube desde la aplicación. La síntesis de voz depende del navegador/sistema. No hay reconocimiento de voz ni evaluación automática de gramática, pronunciación o contenido.
