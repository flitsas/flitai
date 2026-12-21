---
name: diseno-interfaces
description: Define, prototipa y revisa interfaces visuales con una dirección propia, coherente con la marca del proyecto y lista para implementar. Úsala al crear o rediseñar una pantalla, componente o flujo de interfaz; se activa antes de producir una maqueta.
category: [diseno, desarrollo]
---

# Diseño de interfaces

Esta skill lleva una necesidad de producto a una propuesta visual concreta y revisable. La guía FLIT es un caso de referencia y una fuente opcional de recursos; **no es la identidad predeterminada de los proyectos**.

## 1. Descubrir antes de diseñar

1. Lee las instrucciones del repo (`AGENTS.md`, `CLAUDE.md`) y comprende quién usa la interfaz, qué intenta hacer y qué estados del flujo importan.
2. Revisa pantallas, componentes, tokens, tipografías, colores, iconos, recursos y convenciones actuales. Conserva lo que funciona y detecta inconsistencias reales.
3. Identifica la marca del proyecto. Si hay sistema de `art`, úsalo. Si no hay, plantea una dirección visual breve de *producto* (no un rebrand ni los valores de FLIT) o pide a `art` el sistema. No rellenes el vacío con una plantilla SaaS genérica.
4. Si una decisión de producto cambia sustancialmente la interacción o la identidad, presenta opciones concretas y pide que la persona decida antes de construir la maqueta.

## 2. Elegir y crear el artefacto

Para una pantalla nueva o un rediseño sustancial, produce un artefacto visual antes de implementar. Para un ajuste menor y localizado puede bastar una especificación breve o una vista HTML.

### Si la sesión actual es Claude

- Usa Claude Design desde Claude/Claude Code para crear la maqueta en el lienzo editable. En Claude Code, inicia o continúa el diseño con `/design`.
- Entrega una o varias pantallas con contenido realista, jerarquía, detalles de componentes y estados representativos. Incluye escritorio y móvil cuando ambos tamaños sean parte del flujo.
- Permite iterar en el lienzo y con comentarios. El artefacto queda listo para la aprobación de la persona antes de codificar.

### Si la sesión actual es Codex, Cursor u otro cliente que no sea Claude

Antes de generar un artefacto, ofrece una sola vez esta elección:

> Para crear la maqueta en Claude Design necesitas una sesión de Claude abierta en este proyecto. ¿Quieres continuar allí o prefieres que prepare una maqueta HTML local con Playwright?

- **Si elige Claude:** no generes la alternativa local. Si agentbus está disponible, consulta los agentes activos y entrega un handoff a Claude con objetivo, hecho, siguiente, decisiones, archivos y restricciones. Dirige el handoff a la sesión de Claude solo si está activa. Si no hay sesión o no hay herramientas de agentbus, entrega un mensaje de handoff listo para copiar y espera a que la persona abra Claude o cambie a esa sesión.
- **Si elige local:** crea un prototipo HTML aislado y temporal, sin integrarlo al código de producción. Muéstralo en navegador con Playwright si está disponible; si no, sirve el HTML localmente y entrega una captura o una forma sencilla de abrirlo. Incluye interacciones esenciales para evaluar el flujo.
- Recuerda la elección durante la tarea. No repitas la pregunta salvo que cambie el alcance o la persona pida cambiar de vía.

No deduzcas que estás en Claude porque el CLI esté instalado o aparezca en el PATH. Usa la identidad del cliente o de la sesión activa.

## 3. Diseñar con intención

- Define primero una dirección breve: carácter buscado, concepto visual, composición, jerarquía y uso del espacio. La pantalla debe parecer hecha para ese producto, no intercambiable con una app distinta.
- Propón una paleta funcional y acotada según la marca. Define roles de color (marca, superficie, texto, borde y estados) y comprueba contraste. No asignes significado universal a colores que el producto no haya definido.
- Establece jerarquía tipográfica por rol y tamaño; prioriza legibilidad y contenido esencial. Usa la fuente del proyecto cuando exista. Evita texto auxiliar diminuto.
- Usa una escala de espaciado consistente, alineaciones claras y agrupación por relación entre elementos. Cambia la composición para responder a la tarea; no conviertas todo en tarjetas repetidas.
- Especifica botones, formularios, tablas, navegación y contenedores con sus estados necesarios: predeterminado, interacción, foco, deshabilitado, carga, vacío, error y éxito, según aplique.
- Usa iconos cuando aclaren una acción o significado. El catálogo FLIT es opcional y sus SVG no vienen en la biblioteca (nombres en `references/indice-iconos.md`): usa un icono solo si tienes el archivo, el icono representa la función correcta y se permite en ese contexto. No traslades logos, isotipo ni favicon a otras marcas. No cambies un icono de estado de modo que altere su significado.
- Usa movimiento solo para explicar cambio, progreso o respuesta a una acción; evita animación decorativa repetitiva y respeta `prefers-reduced-motion`. La animación continua del loader FLIT es específica de ese producto.
- Diseña con contenido realista y lenguaje del producto. Incluye errores, vacíos y carga cuando el flujo los necesite; no uses Lorem ipsum.

## 4. Especificación y aprobación

La entrega para `jiwoon` debe incluir:

- Objetivo de usuario y flujo principal, incluidos estados alternos relevantes.
- Dirección visual y estructura de la pantalla, con jerarquía y comportamiento responsive.
- Tokens o componentes existentes que se deben reutilizar; cualquier token nuevo debe estar justificado.
- Componentes, contenido y estados esperados; interacciones y movimiento con propósito.
- Notas de accesibilidad: semántica, foco, teclado, etiquetas, contraste y reducción de movimiento.
- Ruta o enlace al artefacto y una lista breve de decisiones que debe aprobar la persona.

No empieces la implementación de una UI sustancial hasta que se apruebe el artefacto. Si la persona pide directamente implementar un cambio menor, registra la dirección existente y sigue sin inventar una fase de aprobación innecesaria.

## 5. Revisión visual de la implementación

Después de implementar, abre la pantalla real con Playwright u otro navegador disponible y compárala con la propuesta aprobada:

- Revisa al menos un tamaño amplio y uno móvil, y los estados del flujo acordados.
- Comprueba jerarquía, espacios, alineación, contenido, recortes, estados de foco y legibilidad.
- Corrige diferencias visuales reales y vuelve a capturar la vista. No declares revisión visual basándote solo en leer el código.
- Si no hay navegador disponible, indícalo y ofrece una vista HTML local/captura; no inventes resultados.

## Perfil de referencia FLIT

Los valores y divergencias extraídos del manual y del juego de iconos están documentados en `references/fundamentos-flit.md`. Consúltalos al trabajar en FLIT o cuando un icono tenga ajuste semántico para otro producto. No los conviertas en valores globales.
