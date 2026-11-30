# Velia · Prototipo de Inicio (dirección)

Prototipo navegable del Inicio de la dirección de Velia. Es un solo `index.html`, sin dependencias: se abre con doble clic o con GitHub Pages.

- Origen: Figma «Residencias · Cambio flujos» (30/11/2026), pantalla «Dirección · Inicio (cta buscador Velia integrada)».
- Recoge los comentarios de Pablo, Antonio y Ana del 30/11 (tabla de abajo).
- Datos de ejemplo (Residencia Los Almendros). La IA está simulada y lleva la etiqueta «Ejemplo».

## Qué funciona
- «Busca o pregunta a Velia» (clic o ⌘K): respuesta de Velia, accesos directos y «Prueba a preguntar».
- «+ Crear»: menú con lo que se puede crear desde cualquier pantalla.
- «Velia ha priorizado 3 tareas»: se despliega sin salir del Inicio.
- «Velia sugiere» en cada aviso: abre la sugerencia con sus acciones.
- Turno: cada área abre un panel lateral con el detalle.
- «Cómo va tu residencia»: 7, 30 y 90 días. Al pasar el ratón por la gráfica se ve el dato de cada día.
- Tooltips de ayuda al pasar el ratón por las etiquetas.

## Comentarios aplicados (Figma, 30/11)
| Comentario | Cómo queda |
|---|---|
| Buscador visible, con la lupa con chispa (Pablo) | Barra «Busca o pregunta a Velia…» con micro y ⌘K |
| ¿Qué se puede crear? ¿En todas las secciones? (Pablo) | Menú «Crear» global: residente, persona del equipo, pregunta al turno, comunicación con una familia |
| Hero: optimizar espacio e integrar el saludo con lo que prioriza el asistente; sin nombre de residencia ni fecha (Pablo) | «Buenos días, Marta» + resumen en una frase + «Velia ha priorizado 3 tareas» desplegable |
| La bombilla sola no se entiende: icono con un texto breve; tooltips al pasar el ratón (Pablo, Ana) | Botón «Velia sugiere» con texto; tooltips en etiquetas |
| Acceso al detalle arriba a la derecha en todos los módulos (Pablo, Ana) | «Ver todas», «Ver calendario», «Ver todo el turno», «Ver indicadores» |
| Próximamente: sin selector en la miniatura; semana por defecto, configurable (Pablo, Ana) | Sin pestañas; «Cambiar horizonte» lleva a Ajustes |
| La auditoría, un ítem más de la planificación (Pablo) | Ítem «Auditoría UNE 158101» con su etiqueta |
| ¿Qué tipo de avisos? (Pablo) | El pie dice «2 planes, 1 resumen y la auditoría» |
| Etiquetas que parecen botones (Pablo) | Etiquetas planas, sin borde ni sombra; los botones, con borde o relleno |
| «Carga de trabajo elevada / Reorganizar» no se entiende; sin gestión de turnos en la v1 (Antonio) | Sustituido por «Planta 1 termina el turno con pendientes · Ver turnos» |
| Info confusa en las plantas (¿tareas? ¿hora?) (Pablo, Ana) | «8 de 8 registrados» con barra; enfermería y medicina con su texto («hasta las 08:00») |
| Más info útil en cada área; todo clicable al detalle (Pablo, Ana) | Estado de la planta (al día, incidencia) y panel lateral con residentes |
| «Últimos 7 días» sobra con las pestañas (Pablo) | Quitado |
| Gráficas pequeñas, con detalle al pasar el ratón (Pablo) | Gráfica de 96 px con tooltip por día |
| Integrar el valor de Velia dentro de cada cifra (Pablo) | Bajo cada cifra, una línea con lo que ha hecho Velia; desaparece el bloque aparte |

## Reglas del producto que se mantienen
- La IA propone y la persona decide; nada se envía sin aprobar.
- Sin medicación, constantes ni diagnósticos (se ha quitado «constantes normales» de la respuesta del buscador).
- Cifras de ejemplo marcadas como «Ejemplo».
- Español de España, tuteo, sin jerga.
