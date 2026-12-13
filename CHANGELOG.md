# VOLT/16 AUDIO r13.3.0 — candidato privado · 2026-12-13

- Incorpora el BREAK KICK recuperado, de un compás, con disparo cuantizado.
- Conserva BREAK SNARE y sus duraciones de 1, 2, 4 y 8 compases. Bombo y caja se pueden armar, combinar y cancelar sin cancelar el otro. En las combinaciones previstas el bombo puede esperar al último compás de la caja.
- ONLY sustituye el patrón del instrumento durante el break; ADD superpone el break al patrón. Se conserva el selector compartido y el modo activo se toma al arrancar cada break.
- STOP restablece ambos breaks. La generación de recursos del sitio y la caché PWA pasan de 19 a 20.
- Sin cambios en lógica musical respecto al candidato recuperado, sin rediseño, sin dependencias y sin gasto.
