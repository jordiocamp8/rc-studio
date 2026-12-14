# RC Studio · 0.8.1 Beta

**Una nueva dimensión del hormigón armado.**

Jordi Ocampo · Ecuador · Edición educativa y experimental

RC Studio permite estudiar una viga de hormigón armado desde las cargas hasta la interpretación de su respuesta seccional. La ventana de inicio ofrece RC Beam y RC Academy. No se requiere una cuenta.

## Guía rápida

1. Abre **RC Beam**. Observa la viga inicial en servicio. Pulsa **Diagramas** y selecciona una estación del diagrama de momento. Comprueba que el momento se anula en los extremos.
2. En **Diseño resistente**, usa la referencia V-01 con recubrimiento de 40 mm. Guarda primero el trabajo propio. La viga inicial histórica tiene 35 mm. Comprueba la combinación U2 y abre el procedimiento de flexión y de cortante.
3. En **RC Academy**, abre el asistente. Calcula la carga U2 y contrasta las unidades. Practica antes de iniciar la evaluación. Descarga el progreso por separado.
4. En **Configuración** cambia el tema, el movimiento o la calidad gráfica. En **Acerca de RC Studio** se encuentran los avisos y las condiciones.

## Manual de usuario

| Espacio | Uso recomendado |
| --- | --- |
| Modelo | Introduce la geometría en mm y la longitud en m. En el modo manual, la carga muerta ya incluye peso propio. En automático deja ese peso solo en PP. Revisa la sección y las distancias libres. |
| Análisis | Declara casos y combinaciones. Distingue servicio de resistencia. Desplaza el escáner para leer cortante, momento, giro y flecha. Comprueba los dos lados de una carga puntual. El aumento gráfico es visual. |
| Diseño | Compara demanda y resistencia, inspecciona el mapa y lee los pendientes. Un filtro favorable no certifica la viga. |
| Laboratorio | Avanza el ensayo y consulta la curva momento–curvatura. Structural Battle permite comparar hipótesis. Las fisuras y los movimientos son didácticos. |
| Optimización | Define rangos, objetivos y pesos. Revisa descartes antes de usar el frente de Pareto. Guarda una copia del proyecto antes de aplicar cambios. El informe JSON de búsqueda no es un proyecto. |
| Documentos | Elige entre V-01 y el modelo activo. Revisa vistas, escala, rótulos y advertencias. Exporta la memoria, los planos, la planilla, el DXF o las figuras. S/E significa sin escala. |
| Academy | Recorre las ocho unidades, el asistente de 14 pasos, los experimentos, la evaluación y la presentación. Prueba una hipótesis distinta y explica la diferencia. |

En pantalla táctil, gira con un dedo y acerca o desplaza con dos. Usa el menú del visor para ampliar la escena y restablecer la cámara. Desliza las barras para acceder a sus opciones. Baja la pestaña del panel para plegarlo o usa su botón. Un gráfico o una tabla pueden tener desplazamiento propio. En escritorio usa el ratón y consulta los atajos de la interfaz.

### Dos ejercicios para comprobar la entrada

- Viga simple de 5 m con D de 20 kN/m y L de 15 kN/m. Para S1, cada reacción vale 87,50 kN y el momento central es 109,375 kN·m. En U2 la carga es 48 kN/m y el momento llega a 150 kN·m.
- Para V-01 usa sección de 300 × 500 mm, apoyos de 300 mm, hormigón de 28 MPa, acero de 420 MPa, 4 Ø20 abajo, 2 Ø16 arriba y Ø10 cada 150 mm. Con d de 440 mm, compara el cortante de 120 kN en el eje y 91,68 kN a 0,59 m. La sección crítica depende de las hipótesis de apoyo y carga.

**Límites de V-01.** El momento de fisuración de sección bruta es de 41,01 kN·m. La primera fisura del modelo por fibras aparece a 43,51 kN·m. Si se exige el confinamiento de extremos de NEC-SE-HM 4.2.8, el paso de 150 mm supera el máximo de 96 mm y el primer cerco interior queda a 100 mm de la cara supuesta frente a 50 mm. No utilizar el plano para obra.

## Navegador e instalación

Utiliza un navegador actualizado, con JavaScript, almacenamiento local, IndexedDB y Workers habilitados. WebGL 2 permite el visor tridimensional. Si falla, utiliza la alternativa SVG disponible. Chrome y Edge de escritorio se probaron con instalación ofrecida por el navegador. Firefox tuvo pruebas parciales. Se probó el acceso en Safari móvil y se ajustó la resolución de los modelos 3D. Para ver el máximo detalle selecciona Alta en Configuración. Queda pendiente ampliar la prueba a otros dispositivos.

Con conexión segura, abre la aplicación, espera el aviso de disponibilidad sin conexión y usa **Instalar RC Studio** si aparece. La instalación depende del navegador. No se garantiza el modo sin red en una ventana privada o si el sistema vacía la caché. Cálculo, estudio, guardado y generación local de documentos pueden funcionar tras completar la carga. La primera descarga, la búsqueda de versiones y los sitios de referencia requieren conexión.

## Copias, actualización y recuperación

Exporta un JSON del proyecto y otro del progreso. Conserva por separado las láminas y descargas. Guarda las ediciones al ver el aviso de actualización. Cierra todas las pestañas y ventanas instaladas de RC Studio y vuelve a abrirlo. Comprueba la versión, el proyecto y el avance educativo.

Si falla la carga, recupera la red, confirma la dirección y vuelve a abrir el sitio. Comprueba que estás en el mismo navegador, perfil y origen. Si hay una copia, importa el JSON de proyecto desde proyectos y el avance desde Academy, revisando antes de sustituir datos. No borres los datos del sitio sin copias. Los cambios de dominio no migran automáticamente el almacenamiento.

## Alcance y referencias

Vigas simples, estática elástica con sección bruta y comprobaciones parciales de resistencia. El laboratorio integra fibras con esfuerzo axial nulo. El máximo de la curva no es la resistencia reducida de diseño. Los modelos no predicen el colapso de un edificio. La masa geométrica no incluye todos los detalles de fabricación. El catálogo de alternativas es discreto.

Se consultaron ACI CODE-318-25 IN-LB, capítulos 9, 20 a 22, 24 y 25, [índice de erratas ACI](https://www.concrete.org/publications/documenterrata.aspx), [NEC-SE-CG](https://www.mit.gob.ec/wp-content/uploads/downloads/2026/03/1.-NEC-SE-CG-Cargas-No-Sismicas.pdf) y [NEC-SE-HM](https://www.mit.gob.ec/wp-content/uploads/downloads/2026/03/5.-NEC-SE-HM-Estructuras-de-Hormigon-Armado.pdf). Se revisaron las erratas SI hasta el 24 de septiembre de 2026. Faltan cotejo íntegro SI, correcciones posteriores, ámbito legal, acciones adicionales, exposición, servicio, desarrollo, empalmes, detalle y revisión profesional. El uso es exclusivamente educativo. Sin aval institucional ni autorización para construir.

## Privacidad y condiciones

No se envían proyectos ni respuestas a un servidor. No hay anuncios ni analítica propia. El proveedor de alojamiento podría registrar solicitudes. El almacenamiento es local al origen y el perfil. Consulta [uso y privacidad](docs/uso.html) y [avisos de terceros](docs/THIRD_PARTY_NOTICES.txt). El autor conserva los derechos sobre el código propio. No se asigna licencia de redistribución.

## Historial

| Versión | Aporte |
| --- | --- |
| 0.8.1 Beta | Módulo de rotura, diferenciación de fisuras y control de cortante por límite de sección |
| 0.8 Beta | Experiencia táctil, auditoría, perfiles gráficos, instalación y trabajo sin red |
| 0.7 Alpha | RC Academy y evaluación |
| 0.6 Alpha | Documentos, planos y exportación |
| 0.5 Alpha | Optimización y Pareto |
| 0.4 Alpha | Laboratorio y fibras |
| 0.3 Alpha | Flexión y cortante |
| 0.2 Alpha | Análisis por tramos |
| 0.1 Alpha | Modelado e identidad tridimensional |

GitHub Pages sirve el contenido estático de `docs` desde la rama `main`. Para actualizarlo se sustituye la carpeta completa por la compilación validada, incluido el marcador `.nojekyll`. El despliegue se activa al subir los cambios. Conservar el commit anterior para recuperación.
