# Referencia visual FLIT

Este perfil resume el manual **Manual ui kit ecosistema FLIT COMPLETO 7.pdf** y el paquete **FLIT-iconos-editables** recibido para esta tarea. Sirve para trabajo de FLIT y como ejemplo de cómo documentar un sistema visual. Los proyectos externos conservan o definen su propia marca.

## Principios transferibles

- Asigna un rol a cada color y conserva una semántica estable dentro del producto.
- Usa una escala tipográfica y una escala de espaciado explícitas; reserva tamaños pequeños para metadatos no esenciales.
- Mantén radios, bordes y tratamientos coherentes dentro de una familia de componentes.
- No añadas sombras, degradados o adornos sin una función visual.
- Define estados y comportamientos de los componentes, no solo su apariencia inicial.
- Usa iconos con significado claro y contraste suficiente; el icono es un recurso, el indicador de estado es el componente completo que lo contiene.
- El movimiento debe comunicar estado o respuesta. La guía muestra un loader continuo con vehículo y recorrido; no define una duración o curva universal.
- Conserva legibilidad y función con aumento de texto, pantallas pequeñas, teclado y foco visible.

## Valores de FLIT

### Color

| Rol descrito | Valor del manual |
|---|---|
| Azul principal / títulos / información | `#557EFF` |
| Verde / éxito | `#8CC63F` |
| Amarillo / advertencia | `#F9AC00` |
| Naranja / alerta o acción sensible | `#FF4E00` |
| Rojo / error o bloqueo | `#C10000` |
| Gris / deshabilitado | `#91A5B5` |
| Texto secundario | `#162744` |
| Superficie | `#FFFFFF` |
| Fondo secundario | `#E6F0FF` |
| Separación / borde | `#A9C9FC` |

El manual restringe el degradado de marca a fondos y recursos de identidad, no a botones ni estados semánticos.

### Tipografía, espacio y forma

- Tipografía FLIT: Poppins. Ejemplos de escala: encabezados 32 px bold, subtítulos 24 px medium y cuerpo 16 px regular.
- El manual muestra captions de 12 px, pero también recomienda 16 px para lectura habitual y reserva menos de 14 px para información auxiliar. No uses 12 px para contenido esencial.
- Escala de espaciado: 4, 8, 16, 24, 32, 40, 48 y 64 px. La retícula del manual usa seis columnas y debe reorganizarse en pantallas pequeñas.
- Borde habitual: 1 px `#A9C9FC`; radio base: 9 px. Las sombras son excepcionales, principalmente para separar el menú flotante del fondo.
- Botones tipo píldora, tipografía Poppins semibold, sin degradado y con estados default, hover, focus, pressed, disabled y loading.

## Iconos y diferencias entre fuentes

Los SVG no se incluyen en esta biblioteca; sus nombres están en `indice-iconos.md`. Hay grupos funcionales/de apoyo, estados/trámites y recursos de marca. El catálogo puede ayudar a otro proyecto cuando el concepto sea equivalente (por ejemplo, búsqueda, calendario, edición o ayuda), pero el nombre del archivo no basta: revisa el dibujo antes de seleccionarlo.

- `04-logos-e-interruptores/` incluye logos, isotipo y favicon de FLIT; son identidad de marca, no recursos de marca blanca.
- Los iconos de módulos de FLIT son específicos por dominio; reutilízalos en otro producto solo si representan la misma función y su uso está autorizado.
- El LEEME del paquete original dice que algunos iconos funcionales sustituyen el azul `#557EFF` por el color contextual; los acentos naranja/verde pueden conservarse cuando su semántica coincida.

Las fuentes tienen valores distintos en algunos colores: el manual usa `#00DBD5` como turquesa tecnológico; el LEEME de los iconos declara `#14C4A6` como color entregado. El naranja de ayuda `#FF6800`, amarillo `#F9B130`, gris `#5E6A7B`, rojo `#FF0000` y variantes de estados como `#C1272D` o `#F77A00` aparecen en el LEEME, no como reemplazo universal de la tabla semántica del manual. Mantén la distinción entre token de UI y color dibujado en el asset hasta que FLIT decida cuál es canónico.

El paquete recibido no incluye un archivo de licencia. Para uso fuera de los productos y equipos autorizados de FLIT, confirma los derechos antes de distribuir o publicar esos iconos.

## Construcción de los iconos

- Módulos y apoyo: mesa de 1024 x 1024, relleno plano en un solo color. Los detalles interiores son huecos del mismo trazado (regla par-impar) o formas blancas encima.
- En la plataforma, el azul `#557EFF` se reemplaza por el color del contexto (azul, blanco sobre botones, claro en tema oscuro). Mantén cada icono en un solo color principal; los acentos naranja y verde se conservan.
- Estados y trámites: disco de 100 x 100 con el dibujo en blanco. Traspaso, Matrícula y Revocado se usan también como módulo.
- Usan trazo en vez de relleno: consulta de placa, diagnóstico, identidad, trazabilidad, vencidos, nube sin conexión, alerta, aprobado, rechazado, anulado, revocado, sin placa y prenda.
- Usan máscara de recorte: historial por placa, fuentes oficiales y nube sin conexión.
- Al editar un SVG, consérvale el nombre y la mesa de trabajo, usa atributos de presentación y convierte las fuentes a contornos.

### Colores dibujados en los iconos

Azul `#557EFF`, tinta `#162744`, naranja de alerta `#FF4E00`, naranja de ayuda `#FF6800`, verde `#8CC63F`, turquesa `#00DBD5` (entregado: `#14C4A6`), amarillo `#F9B130` (sin placa: `#F77A00`), rojo `#FF0000` (anulado: `#C1272D`), gris `#5E6A7B`.

## Inventario del paquete

- `01-modulos/`: iconos de áreas/módulos de FLIT.
- `02-apoyo/`: acciones y conceptos funcionales (incluye varios candidatos a uso transversal tras revisar forma y significado).
- `03-estados-y-tramites/`: estados y tipos de trámite de FLIT.
- `04-logos-e-interruptores/`: logos, isotipo, favicon e interruptores de marca.
