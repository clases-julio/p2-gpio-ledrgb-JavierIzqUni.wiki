# Práctica 1

### 1.1 Introducción
Esta primera práctica esta enfocada a aprender el funcionamiento y las distintas partes de la placa Raspberri Pi que se nos ha facilitado en la asigatura de sensores y actuadores. Aprenderemos a identificar los GPIO, el USB de la placa, el puerto Ethernet, conector de salida de audio, el conector HDMI, el micro USB, la ranura para microSD y el conector de camara CSI. Familiarizarnos con la Raspberri Pi es el objetivo principal de la práctica.

![image](https://user-images.githubusercontent.com/92941378/198701869-da86b2e9-3cc0-4fb7-9326-a83876dc8ab3.png)

### 1.2 PWM e instalación del LED
En esta parte hemos empezado a trastear con la placa y hemos aprendido a conectar y controlar un LED. Al ser digitales los GPIO, solo nos permitirá encenderlo y apagarlo, por tanto para controlar el brillo, hemos utilizado PWM (pulse with modulation). Sin embargo en nuestro caso en particular debido al material que se nos han facilitado, nuestro LED no podia ser modificado en ningún sentido, ni la intensidad del brillo ni la frecuencia del LED podían ser modificadas.

Tras leernos como funcionaba PWM instalamos el LED de esta manera

![image](https://user-images.githubusercontent.com/92941378/198710091-433378fd-332c-47d8-88c7-2b50e1507b05.png)

Después de conectar correctamente el LED, nos pusimos a toquetear el código de dicho LED cambiando valores para poder ver los cambios que debería hacer el LED, sin embargo debido a las resistencias tan grandes que se nos han proporcionado, no se pueden ver las modificaciones ya que el LED emite una luz y brillo constantes e invariables.

```c++
import RPi.GPIO as GPIO

GPIO.setmode(GPIO.BOARD)

GPIO.setup(11,GPIO.OUT)

pwm = GPIO.PWM(11,100)

pwm.start(50)

pwm.ChangeDutyCycle(100)

pwm.ChangeFrequency(1000)

input("Ejecutando hasta pulsar una tecla...")

pwm.stop()

GPIO.cleanup()
```

VIDEO DEL FUNCIONAMIENTO DEL LED: (https://user-images.githubusercontent.com/92941378/198704813-115b3508-3d5a-41f0-8475-ce3034493aee.mp4)