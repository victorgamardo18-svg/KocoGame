# Koco — resumen

## Instalación
1. Descomprime el ZIP.
2. Sube los archivos a un hosting con HTTPS (p. ej. Vercel).
3. Abre la dirección en el móvil y pulsa "Añadir a pantalla de inicio".
4. Para probar en un ordenador basta con abrir `index.html`.

## Cómo funciona
- 4 necesidades que bajan en tiempo real: comida, baño, sueño y diversión.
- Comida: arrastrarla hasta Koco. La manzana es gratis.
- Baño: frotar con la esponja.
- Sueño: apagar la luz (se recupera en 3 minutos como máximo).
- Jugar: pelota y 2 minijuegos.
  - Pelota (botón en Jugar, en la pantalla de Koco): cogerla y lanzarla; rebota en los bordes hasta parar y Koco la devuelve de cabeza.
  - Memoria: 8 parejas.
  - Atrapar: 45 s, 3 vidas, esquivar piedras; máximo 25 monedas por partida.
- Acariciar, hacer cosquillas; tocar la cola o insistir lo enfada.
- Monedas, experiencia y niveles. Guardado en el dispositivo.
- Voz (botón 🎤): escucha y repite en tono agudo. El audio no se guarda ni se envía. Necesita HTTPS y permiso de micrófono.
- Tienda: fondos (Cuarto de niño, Pascua, Halloween, Navidad, Futurista); se ven en todas las estancias y algunos se desbloquean por nivel.
- Premio al subir de nivel: 20 + 5×nivel monedas, y 100 extra cada 5 niveles.

## Diseño
Plano con degradados y sombras. Koco: turquesa, ojos ámbar, placas naranjas, cola en espiral.
Expresiones: normal, feliz, riendo, sorprendido, enfadado, triste, dormido, comiendo. Sonidos sintetizados.

## Cambios
- v10: etapas por nivel (niño 1-4, adolescente 5-9, adulto 10+), chico/chica en Ajustes, ropa en la tienda y canción del piano al azar. Caché `koco-v11`.
- v9: minijuego Piano (3 canciones de dominio público, fichas largas, 3 estrellas) y fondos más caros. Caché `koco-v9`.
- v8: 4 estados de necesidad (hambriento, sucio, soñoliento, aburrido; aparecen por debajo del 40 %) e iconos SVG propios en lugar de emojis. Caché `koco-v8`.
- v7: nuevo personaje Koco chibi (código de Victor), reacciones a caricias, golpes y cola, animaciones al dormir y comer, pelota de fútbol. Caché `koco-v7`.
- v6: Koco más pequeño en Atrapar; la pelota se activa con botón; tienda solo con fondos (ropa y adornos retirados). Caché `koco-v6`.
- v5: nuevo diseño de Koco en Atrapar (boca grande de frente, elegido por Victor). Caché `koco-v5`.
- v4: la pelota pasa a la pantalla de Koco (se quita la mesa aparte). Atrapar: animación al comer y al tragar piedra, vidas visibles. Caché `koco-v4`.
- v3: mesa tipo hockey con pelota propia (sustituye al botón de pelota), Memoria y Atrapar. Caché `koco-v3`.
- v2: voz, tienda y premios por nivel. La partida de v1 se conserva. Caché `koco-v2`.
- v1: primera fase.
