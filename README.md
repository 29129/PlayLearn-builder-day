# PlayLearn

Si puedes estudiarlo, puedes jugarlo. Genera misiones educativas 3D a partir de apuntes o temas. Las decisiones cambian las métricas de un sistema: no son cuestionarios. La demo de la reserva natural se puede jugar sin consumir la API.

## Configuración rápida
1. En un proyecto Supabase nuevo, ejecutar `supabase/schema.sql` en SQL Editor.
2. Importar este repositorio a Vercel (framework Vite).
3. Configurar las variables **del servidor** SUPABASE_URL, SUPABASE_SERVICE_ROLE_KEY, OPENAI_API_KEY y, opcionalmente, OPENAI_MODEL.
4. Desplegar y probar una generación real. Verificar un registro en learning_games y un archivo en playlearn-sources. No publicar claves.
5. Para desarrollo local: npm install, npm run dev (solo frontend demo); usar vercel dev para API y variables locales.

## Cómo jugar
- Muévete con WASD, flechas o el control táctil. El minimapa muestra tu posición y destaca la próxima estación de la ruta.
- Cuando estés cerca de una estación, pulsa E, toca el botón de interacción o selecciona la estación en el mundo.
- Sigue la ruta en orden y cumple las metas antes de agotar los turnos. Explorar es gratis. Activar una estación consume un turno, incluso si está fuera de orden.

## Alcance
Motor 3D con cuatro escenarios procedurales, tres métricas, cuatro estaciones y rutas de objetivos ordenados. El modelo genera reglas JSON verificadas por el servidor, no código arbitrario. La simulación es didáctica y no una predicción científica. Acepta texto y archivos TXT/MD; PDF no implementado. Sin registro. Archivos privados, RLS y cuota global de 60 generaciones/hora. No introducir datos personales en apuntes. Para producción, añadir controles de abuso y política de retención.

## Verificación
`npm test` comprueba la validación del motor; `npm run build` compila el frontend. No se debe afirmar integración real con Supabase hasta verificarla con credenciales del proyecto.
