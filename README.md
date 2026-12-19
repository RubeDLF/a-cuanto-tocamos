# ¿a cuánto tocamos?

PWA para dividir gastos compartidos entre grupos y parejas. Sin registro: todo se guarda en el dispositivo (`localStorage`).

Publicada en GitHub Pages: https://rubedlf.github.io/a-cuanto-tocamos/

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | Toda la app (HTML, CSS y JS) |
| `sw.js` | Service worker: funciona sin conexión. Cambia el número de `acuantotocamos-vN` cada vez que publiques una versión nueva |
| `manifest.webmanifest` | Datos de instalación |
| `icon.svg`, `icon-180.png`, `icon-192.png`, `icon-512.png` | Iconos (el de 180 px es para iPhone) |

## Cambios de esta versión

- Arreglos: moneda nueva sin tipo de cambio ya no cuenta como 1, el formulario pide confirmación antes de descartar, el pago se registra con "Deshacer" sin doble confirmación, y avisa siempre que no pueda guardar.
- Formulario de gasto: importe primero, secciones plegadas, categoría sugerida y conceptos recientes.
- Portada: "Tu saldo" (la app sabe quién eres), tus pagos arriba y el resto del grupo plegado.
- Gastos: buscador, filtros simples, "Te toca X" en cada gasto y total por día.
- Liquidar: "Cuánto debe cada uno" (cada pareja como una unidad, con a quién paga o de quién recibe) y una tarjeta por pago con "Copiar importe" o "Recordar".
- Bienvenida: plantillas, vista previa de participantes y marca de "tú" al crear el evento.
- Ajustes separados de Grupo.
- Accesibilidad: teclado, foco, Escape, lectores de pantalla y contraste.
- Forma de pagar: por defecto «Menos pagos» (el mínimo de transferencias). Opción «A cada pagador» en Ajustes: quien no puso dinero devuelve a cada uno lo que adelantó y solo se compensan entre sí los que pagaron.
- Copia de seguridad completa: guardar y restaurar todos los eventos desde Ajustes, con aviso en la portada si pasan más de 30 días sin copia.

## Cómo publicar una versión nueva

1. Sustituye estos archivos en el repositorio.
2. Sube el número de caché en `sw.js` (`acuantotocamos-v8` → `v9`).
3. Espera un minuto a que GitHub Pages publique.
4. En el móvil, abre la app dos veces: la primera descarga la versión nueva y la segunda la usa.

## Notas

- La clave de acceso inicial está comprobada en el propio navegador: sirve como filtro de cortesía, no como seguridad real.
- Los datos no se sincronizan entre dispositivos. Para pasar un evento a otra persona se exporta e importa el JSON.
