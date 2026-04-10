# solemne01
## PROCESO
El proceso fue bastante complejo, principalmente porque el dibujo que realicé contenía una gran cantidad de figuras y detalles, lo que dificultaba mucho poder ubicar con precisión cada una de las coordenadas necesarias. En varias ocasiones intenté hacerlo de manera manual, pero no lograba alcanzar la exactitud que buscaba, ya que pequeños errores terminaban afectando el resultado final.
Para poder solucionar este problema y mejorar la precisión de mi trabajo, decidí apoyarme en herramientas digitales. Fue así como opté por pasar el dibujo a Illustrator, utilizando un lienzo de 500x500, lo que me permitió trabajar en un espacio más controlado y con medidas claras. Gracias a esto, pude observar mejor la distribución de las figuras y calcular de manera más exacta las coordenadas correspondientes a cada punto del dibujo.
Esto no solo facilitó el proceso, sino que también me ayudó a tener un resultado mucho más ordenado y preciso, logrando correctamente el diseño 



## REFERENTE, BOCETO Y BASE ILLUSTATOR
Seleccioné referente para composición y paleta de colores.

<img width="300" height="396" alt="Captura de pantalla 2026-04-10 a la(s) 2 35 44 a m" src="https://github.com/user-attachments/assets/1130733b-0834-44e6-a648-abd7d960cdfb" />

<img width="427" height="399" alt="Captura de pantalla 2026-04-10 a la(s) 3 33 33 a m" src="https://github.com/user-attachments/assets/ffb4ced2-76a6-46dd-ba8f-0d4bf28c237d" />



<img width="561" height="473" alt="Captura de pantalla 2026-04-10 a la(s) 3 31 20 a m" src="https://github.com/user-attachments/assets/252e4927-4e26-4a00-aef8-077eba7f9dc4" />



## CÓDIGO

function setup() {
  createCanvas(500, 500); //tamaño de fondo
  angleMode(DEGREES); //para poder hacer semicirculos
}

function draw() {
  background(220); //color de fondo
  noStroke(); //sin borde

  fill(245, 73, 39); //color naranjo
  circle(100.9, 68.1, 25); //circulo

  fill(255, 189, 204); //color rosado
  circle(223.5, 370, 78); //circulo

  fill(255, 189, 204); //color rosado
  circle(164.5, 207, 51); //circulo

  fill(255, 150, 0); //color naranjo
  circle(282.9, 60.1, 75); //circulo

  fill(245, 73, 39); //color rojo
  triangle(245.3, 65.2, 320.3, 65.2,     320.3, 136.1); //triangulo

  fill(191, 173, 171); //color gris
  quad(319.9, 65.1, 397.2, 65.2, 397.2, 119.8, 319.9, 136.1); //cuadrilatero

  fill(250, 187, 99); //color naranjo claro
  triangle(319.9, 136.1, 397.265, 119.861, 348.576, 164.151);
  // triangulo

  fill(237, 70, 45); //relleno color rojo
  triangle(397.2, 80.1, 433.1, 80.1, 397.2, 119.9); //triangulo

  fill(255, 150, 0); //relleno naranjo
  triangle(432.1, 65.2, 450.6, 65.2, 432.1, 80.9); //triangulo

  fill(52, 39, 38); //relleno cafe
  triangle(432.1, 80.9, 433.2, 155.9, 397.2, 119.9); //triangulo

  fill(255, 189, 204); //color rosado
  quad(348.5, 164.1, 397.2, 119.9, 397.2, 189.3, 376.9, 189.3); //cuadrilatero

  fill(52, 39, 38); //relleno cafe osc
  triangle(348.5, 164.1, 376.9, 189.3, 320.3, 189.3); //triangulo

  fill(200, 130, 17); //relleno cafe claro
  triangle(320.3, 136.5, 348.5, 164.1, 320.3, 189.3); //triangulo

  fill(255, 150, 0); //relleno naranjo
  triangle(320.3, 136.5, 320.3, 189.2, 262.8, 189.2); //triangulo

  fill(125, 218, 250); //relleno celeste
  triangle(245.2, 65.1, 279.8, 98.3, 245.2, 98.3); //triangulo

  fill(255, 189, 204); //relleno rosado
  triangle(245.2, 65.1, 245.2, 98.4, 207.5, 98); //triangulo

  fill(125, 218, 250); //relleno celeste
  triangle(183.9, 189.3, 320.3, 189.3, 183.9, 302.9); //triangulo

  fill(245, 73, 39); //relleno cafe
  triangle(320.1, 189.2, 320.3, 302.9, 183.9, 302.9); //triangulo

  fill(255, 189, 204); //color rosado
  quad(320.1, 189.2, 343, 189.3, 343, 284.5, 320.1, 302.9); //cuadrilatero

  fill(125, 218, 250); //relleno celeste
  triangle(343, 189.3, 397, 249.6, 343, 284.5); //triangulo

  fill(245, 73, 39); //color rojo
  quad(343, 189.3, 376.6, 189.3, 397, 210.2, 397, 249.6); //cuadrilatero

  fill(255, 150, 0); //relleno naranjo
  triangle(343, 284.7, 433.9, 364.1, 343, 364.1); //triangulo

  fill(125, 218, 250); //color celeste
  quad(320.3, 302.9, 343, 284.5, 343, 364.1, 320, 364.1); //cuadrilatero

  fill(237, 70, 45); //relleno rojo
  triangle(320.3, 302, 320.1, 363.8, 262.5, 363.8); //triangulo

  fill(250, 246, 100); //relleno amarillo
  triangle(262.5, 303, 320.3, 302.9, 262.5, 363.8); //triangulo

  fill(191, 173, 171); //color gris
  quad(183.7, 303, 262.5, 302.8, 262.5, 363.8, 184, 364.1); //cuadrilatero

  fill(250, 246, 100); //relleno amarillo
  triangle(183.9, 189.3, 183.9, 263.6, 145.9, 225.1); //triangulo

  fill(250, 187, 99); //color naranjo claro
  quad(145.9, 225.1, 183.9, 263.6, 183.9, 321.2, 113.5, 254); //cuadrilatero}

  fill(52, 39, 38); // color cafe
  triangle(81, 284.5, 113.5, 254.1, 183.9, 321.2); //triangulo

  fill(237, 70, 45); //color rojo
  triangle(145.9, 225.1, 113.5, 254, 81, 225.1); //triangulo

  fill(191, 173, 171); // color gris
  circle(221, 157, 65); //circulo

  fill(250, 187, 99); // color naranjo claro
  circle(221, 148.5, 48); //circulo
  
  stroke(52, 39, 38);//color cafe linea
  line(435,380,280,380)
  
  
  fill(237, 70, 45)// color rojo
  arc(480, 395, 280, 395, 60, 100)// arco
}

## LINK p5.js
https://editor.p5js.org/catalinacarrasco/sketches/JE0gpclZ7
