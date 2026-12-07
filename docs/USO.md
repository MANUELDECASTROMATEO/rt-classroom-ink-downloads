# Guía de clase: RT Classroom Ink

## Profesor

1. Abre NinjaTrader y Discord de escritorio. En Discord, comparte **la pantalla completa** del monitor del gráfico. Así evitas el problema de la ventana de NinjaTrader que aparece negra.
2. Abre RT Classroom Ink y arrastra su paleta flotante al monitor compartido. Pulsa **✎** para abrir **Anotaciones de clase**.
3. Pulsa **Iniciar sala** y después **Crear enlace para alumnos**. Cuando aparezca la dirección pública, pulsa **Copiar enlace** y compártela con tus alumnos por el canal habitual.
4. Pulsa **Dibujar** en la paleta para anotar. Vuelve a pulsarlo para interactuar con NinjaTrader; al salir del modo dibujo se borran todos los trazos. También puedes pulsar **Borrar dibujos** durante el modo dibujo.
5. Al terminar, pulsa **Cerrar sala**. Esto desconecta a los alumnos y cierra el enlace público.

El enlace es una llave de acceso a la sala. Evita mostrar la ventana de clase en la transmisión después de generarlo.

## Alumno

1. Instala y abre RT Classroom Ink en tu PC con Windows. En Discord de escritorio, abre la transmisión del profesor y ponla en **pantalla completa**.
2. Abre **Anotaciones de clase** desde el botón **✎** y pulsa **Soy alumno · conectarme**.
3. Pega el enlace del profesor y pulsa **Conectar**. Sitúa la paleta flotante en el monitor donde ves Discord.
4. Si el vídeo ocupa solo parte del monitor, pulsa **Elegir zona del vídeo** y arrastra un rectángulo exactamente sobre el vídeo. Mantén esa ventana y el vídeo en la misma posición mientras dibujas.
5. Activa **Dibujar** en la paleta y marca la transmisión. Tus trazos aparecen en la pantalla del profesor y regresan a todos a través del vídeo de Discord. Al desactivar **Dibujar**, se borran los trazos de tu pantalla; cuando el profesor sale de su modo dibujo, se borran todos los trazos compartidos. Pulsa **Salir** para desconectarte.

En tu PC, tu trazo se desvanece cuando levantas el ratón; el trazo recibido por el profesor permanece hasta que él borre los dibujos o salga del modo dibujo. La latencia visible depende de la transmisión de Discord y de la conexión de cada participante.

## Problemas habituales

- **Gráfico negro:** comparte el monitor completo en Discord, no solo la ventana de NinjaTrader.
- **El trazo aparece desplazado:** abre el vídeo en pantalla completa o redefine la zona del vídeo. Sitúa la paleta en ese monitor.
- **No conecta:** comprueba que la sala sigue abierta, que el enlace es el más reciente y que el profesor ha creado el enlace público.
- **No aparece el enlace público:** comprueba la conexión a Internet del profesor. La primera creación descarga y verifica `cloudflared`; la dirección temporal puede tardar uno o dos minutos en estar disponible.
- **No puedo usar NinjaTrader mientras dibujo:** desactiva **Dibujar** para dejar pasar los clics al gráfico. Los trazos se borran al desactivarlo.
