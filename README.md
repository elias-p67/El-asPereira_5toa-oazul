# El-asPereira_5toa-oazul

Bullet Usuario y correo: Elias.pantar@gmail.com
Bullet Conexiones: Un pulsador en el pin 2 (con resistencia interna INPUT_PULLUP), un interruptor deslizante en el pin 3, un grupo de 6 LEDs en el pin 8, un LED verde en el pin 9 y un LED azul en el pin 10.
Bullet Bloque 1 (6 LEDs con millis()): Al pulsar el botón, se activa un ciclo sin pausas bloqueantes (delay). Alterna cada 8 segundos entre una fase de parpadeo rápido (cambiando de estado cada 300 ms) y una fase en la que permanecen apagados.
Bullet Bloque 2 (2 LEDs alternados): Cuando el interruptor está encendido (HIGH), el LED verde y el LED azul se encienden y apagan de forma alterna cada 500 ms. Si el interruptor está apagado, ambos quedan apagados.

Actividad del 5/11/26
Ejercicio 1: Patrones y secuencias
Bullet Secuencia A (… 96): Cada término se calcula duplicando el número anterior.
Bullet Secuencia B (… 36): Corresponde a números con raíz cuadrada exacta (cuadrados perfectos).
Bullet Secuencia C (… 🔼🔼🔼🔼🔼): Se agrega un triángulo adicional en cada paso.
Bullet Secuencia D (… 95): Cada nuevo valor se obtiene multiplicando por dos el anterior y sumándole 1.
Ejercicio 2: Elementos del plano
Bullet Relevantes (pueden afectar el recorrido o plano): La papelera.
Bullet Secundarios o descartables: Pupitres, estudiantes y bolsos.
Ejercicio 3: Corrección de algoritmo
Bullet Fallas del algoritmo original: El alumno nunca se levantaba de su asiento, terminaba en el laboratorio de química en vez de llegar a la biblioteca, omitía abrir puertas y subía escaleras sin necesidad.
Bullet Ruta corregida: Levantarse del pupitre, ir hacia la puerta, abrirla, salir del aula, girar a la izquierda, avanzar hasta el final del pasillo (donde están las escaleras), girar dos veces a la izquierda, abrir la puerta, ingresar a la biblioteca, cerrarla y detenerse.

Actividad del 19/11/26 (Control de servo y LEDs con pulsador)
Bullet Enlace del proyecto: Tinkercad – Toad Ally Robotic Challenge.
Bullet Componentes y pines: Pulsador en el pin 2 (INPUT_PULLUP), LED amarillo en el 7, LED azul en el 6, LED naranja en el 5 y servomotor en el pin 9 (inicia centrado en 90° con solo el LED amarillo encendido).
Bullet Funcionamiento por pulsaciones (detección de flanco con antirrebote de 50 ms):
1. Primera pulsación: Apaga el LED amarillo, enciende el azul y mueve el servo a 180°.
2. Segunda pulsación: Mueve el servo a 0°, apaga el LED azul y enciende el naranja.
3. Tercera pulsación: Regresa el servo a 90°, apaga el LED naranja, vuelve a encender el amarillo y reinicia el contador a 0.

4. metas: prestar más atención a la clase y a las instrucciones de las actividades para tener mejor desempeño.
