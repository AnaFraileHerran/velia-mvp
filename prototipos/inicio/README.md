# Velia · Prototipo de Inicio (dirección)

Prototipo navegable del Inicio de la dirección de Velia. Es un solo `index.html`, sin dependencias: se abre con doble clic o con GitHub Pages.

- Origen: Figma «Residencias · Cambio flujos», pantalla «Dirección · Inicio (cta buscador Velia integrada)» (nodo 68:21396) y buscador (76:23052).
- **v2 (30/11/2026):** copia el diseño de Figma tal cual (cabecera, avisos, Próximamente, turno, «Cómo va») y solo cambia lo que se acordó en los hilos de comentarios de Inicio. Los comentarios de la pantalla Equipo no se aplican aquí.
- Datos de ejemplo (Residencia Los Almendros). La IA está simulada y lleva la etiqueta «Ejemplo».

## Qué funciona
- «Busca o pregunta a Velia» (clic o ⌘K): respuesta, accesos directos y «Prueba a preguntar», como en Figma.
- «+ Crear»: lo que sugiere Velia arriba y, debajo, lo que se puede crear.
- «Velia ha priorizado · Desplegar»: se despliega sin salir del Inicio.
- Bombilla en cada aviso: texto al pasar el ratón y, al pulsarla, la sugerencia con sus acciones.
- Turno: cada área abre un panel lateral con el detalle.
- «Cómo va tu residencia»: 7, 30 y 90 días; dato de cada punto al pasar el ratón por la gráfica.

## Comentarios de Inicio
| Comentario | Respuesta en el hilo | Estado en el prototipo |
|---|---|---|
| Auditoría como un ítem más de Próximamente (Pablo) | Ana: «lo meto» | Aplicado: ítem «Auditoría UNE 158101 · 94 días» |
| Próximamente sin selector; semana por defecto (Pablo) | Acordado | Aplicado: sin pestañas; pie «Esta semana» |
| Acceso al detalle arriba a la derecha en todos los módulos (Pablo) | Acordado | Aplicado: «Ver todas», «Ver todos» |
| La bombilla sola no se entiende (Pablo) | Tooltip al pasar el ratón | Aplicado: se mantiene el icono, con tooltip |
| «Últimos 7 días» sobra con las pestañas (Pablo) | Acordado | Aplicado: quitado del título |
| Gráficas demasiado pequeñas; detalle al pasar el ratón (Pablo) | Acordado | Aplicado: gráfica a todo el ancho de la tarjeta, con tooltip |
| Integrar el valor de Velia dentro de cada cifra (Pablo) | Ana: «lo planteo» | Planteado: el bloque lila se reparte bajo cada cifra. Pendiente de validar |
| ¿Qué se puede crear? (Pablo) | Ana: sugerencias y acciones | Aplicado: menú «Crear» con «Velia sugiere» arriba |
| Info confusa en las áreas del turno (Pablo) | Ana lo explica | Aplicado: «0/2 registros» con tooltip; cada área abre su detalle |
| Optimizar la cabecera (Pablo) | Sin acuerdo | Sin cambios: se mantiene como en Figma |
| ¿Qué tipo de avisos? (pie de Próximamente) | Sin respuesta | Abierto |

## Reglas del producto
- Regla 9 (sin constantes): la respuesta del buscador en Figma decía «constantes normales»; aquí pone «ha descansado bien». Hay que cambiarlo también en Figma.
- La IA propone y la persona decide. Cifras de ejemplo marcadas como «Ejemplo».

## Opciones de cabecera (01/12)
Respuesta al comentario de Pablo sobre la cabecera: integrar el saludo con lo que prioriza Velia, sin nombre de residencia ni fecha. Abajo a la izquierda del prototipo hay un selector para cambiar la cabecera (Figma, A, B, C) y el estado del ejemplo (todo normal o algo urgente). Muestra cuántos píxeles ocupa cada opción.

| Opción | Widget de Filament | Alto aprox. (1440 px) |
|---|---|---|
| Figma | Diseño actual | 142 px |
| A · Section colapsable (recomendada) | `Section::make()` con heading, description, headerActions, `->collapsible()->collapsed()` | 103 px |
| B · Saludo + estadísticas | Widget de una línea + `StatsOverviewWidget` con 4 `Stat::make()` | 189 px |
| C · Una línea + panel lateral | Widget de una línea + `Action::make()->slideOver()` | 64 px |

Enlace directo a cada opción: `#cabecera-A`, `#cabecera-B`, `#cabecera-C`, `#cabecera-F`.
