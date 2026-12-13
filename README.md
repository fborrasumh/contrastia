# ContrastIA

Mejora iterativa de manuscritos con un juez independiente que vigila la ley de Goodhart. Aplicación web de un solo fichero.

**Usar la app:** https://fborrasumh.github.io/contrastia/

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25168358.svg)](https://doi.org/10.5281/zenodo.25168358)

**Idiomas:** español (por defecto), inglés, portugués; selector en la barra superior (o `?lang=en` / `?lang=pt` en la URL).

## Qué hace

- Recibe el manuscrito (texto, Word o PDF), la revista de destino y de 3 a 5 artículos ya aceptados en ella (artículos ancla).
- En cada ronda, un **panel** de 2 a 4 revisores de IA, con perfiles que rotan (metodólogo, estadístico, editor, especialista, lector escéptico, revisor de redacción), puntúa seis dimensiones y señala debilidades con cita literal; el código marca las citas que no aparecen en el manuscrito.
- Un **optimizador** propone cambios puntuales (fragmento original → propuesta). Recibe solo las debilidades escritas, nunca las notas.
- El **código bloquea** los cambios cuyo fragmento original no está en el manuscrito o que introducen cifras o citas (autor-año, [n], DOI) ausentes del manuscrito; **avisa** si eliminan datos o citas, añaden lenguaje exagerado, quitan matices o borran un fragmento. Lo que exige datos nuevos queda como `[PENDIENTE: …]`.
- El autor acepta o rechaza cada cambio; se aplican los aceptados y se crea una versión nueva.
- Un **juez independiente**, de otro proveedor, ordena a ciegas el manuscrito entre los artículos ancla (anónimos, recortados al mismo tamaño, en dos órdenes distintos). No participa en el bucle: solo sirve para parar y para elegir la mejor versión.
- **Alarmas** calculadas por código: Goodhart (el panel sube ≥ 1 punto desde el inicio y el juez no mejora), divergencia en una ronda, deriva (> 35 % del texto cambiado), más exageración, menos matices y meseta del juez.
- Informe en Word (trayectoria, alarmas, decisiones, trabajo pendiente y registro de uso de la IA), manuscrito en Word de la versión elegida, CSV de cambios y proyecto JSON reimportable.
- Ejemplo ficticio que funciona sin clave, con respuestas simuladas, en los tres idiomas.

## Cómo se usa la IA

Con la propia clave de OpenAI, Google Gemini o Anthropic Claude. El panel y el optimizador usan un proveedor y el juez otro distinto (hacen falta dos claves). Las claves se guardan solo en el navegador. No hace falta servidor. Cada ronda hace una llamada por revisor, una del optimizador y dos del juez.

## Privacidad

El manuscrito, las anclas y todas las versiones se guardan en el navegador (IndexedDB). El manuscrito sale hacia los dos proveedores elegidos con correos, DNI/NIE y teléfonos enmascarados; los artículos ancla, solo hacia el proveedor del juez. Antes del primer envío se muestra lo que sale y se pide confirmación. Un manuscrito inédito es confidencial: conviene usar cuentas cuyo proveedor no entrene con los datos y revisar la política de la revista sobre el uso de IA. El JSON exportado no contiene claves.

## Límites

- La posición del juez («supera a 2 de 3 artículos aceptados») **no es una probabilidad de aceptación**: depende de las anclas, de la revista y del modelo.
- Ni el panel ni el juez sustituyen a revisores humanos; las salvaguardas reducen el riesgo de sobreajuste al evaluador, no lo eliminan (el juez también es un modelo).
- El código no detecta que un cambio invente un procedimiento sin cifras (p. ej. «muestreo aleatorio»): hay que leer cada cambio.
- Las citas se reconocen en formato autor-año, numérico [n] y DOI; otros estilos no se comprueban.
- Probada con IA simulada; no se ha probado con claves reales.

## Origen de la idea

Inspirada en el flujo «revisar, reescribir y volver a revisar» de [P-Accept](https://github.com/mikutyan4/P-Accept) (MIT), que compara a ciegas un artículo con artículos aceptados. ContrastIA no reutiliza su código y añade la separación entre optimizador, panel y juez, las comprobaciones por código y las alarmas de Goodhart.

## Autoría

Fernando Borrás Rocher (Universidad Miguel Hernández de Elche).

Inspirada en el flujo «revisar, reescribir y volver a revisar» de P-Accept (github.com/mikutyan4/P-Accept, licencia MIT), que compara a ciegas un artículo con artículos aceptados. ContrastIA no reutiliza su código.

ORCID: Fernando Borrás Rocher [0000-0002-5519-4573](https://orcid.org/0000-0002-5519-4573)

## Cómo citar

Borrás Rocher, F. (2026). *ContrastIA* (v1.0.0) [Software]. DOI: [10.5281/zenodo.25168358](https://doi.org/10.5281/zenodo.25168358)

## Licencia

MIT. Véase [LICENSE](LICENSE).
