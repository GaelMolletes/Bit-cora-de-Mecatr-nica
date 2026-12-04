# Sesión número 14 de Mecatrónica (13 de Noviembre de 2026)
Desgraciadammente, llegue algo tarde a la clase del día de hoy. Pero por lo que pude entender de lo que estaba sucediendo, Oliver estaba explicando como calcular el angulo de rotación a realizar para que el robot quede viendo hacía el punto de llegada. Al igual de como transformmar ese valor, al eje de rotación de las llantas del vehiculo.
![Diagrama del sistema](../recursos/imgs/12.1.jpeg)
En teoría, es algo sencillo, pues es trigonometría básica para poder calcular el error del angulo. Pero, pasar eso a la rotación de la rueda es algo commplicado. Dependiendo de la posición de tus llantas, puede que cmambie la fórmula para poder realizarlo. Afortunadamente, alguíen ya realizó los cálculos con las pocisiónes más comúnes de llantas, cosa que terminó facilitando bastante el código.
### Calculo de rotación
```

Al código anterior, se le agregó esta sección:

 # Calculo angulo del carro
            frente_x, frente_y = (pts[0] + pts[1]) / 2
            thetha_actual = math.atan2((cy - frente_y), (cx - frente_x))
            theta_degrees = np.rad2deg(thetha_actual)
            
            cv2.line(frame, (int(frente_x), int(frente_y)), (cx, cy), (0, 127, 0), thickness=2, lineType=cv2.LINE_AA)
```
Cosa que permite, nuevament visualizar el cálculo realizarse en tiempo real, pero esta vez, del ángulo.

### Aplicación dentro del Carro RC
Hasta este punto, nada se a aplicado dentro del caro RC, pero el día e hoy dimos ese paso. Oliver nos proporciono el siguiente codigo para el carro:
```
#include "BluetoothSerial.h"

BluetoothSerial SerialBT;

void setup() {
    Serial.begin(115200);
    SerialBT.begin("Atom");
}

void loop() {
    if (SerialBT.available()) {
        String message = SerialBT.readStringUntil('\n');

        int comma = message.indexOf(',');

        if (comma >= 0) {
            float left = message.substring(0, comma).toFloat();
            float right = message.substring(comma + 1).toFloat();

            // Apply commands to motor controller
            // Set left motor speed
            // Set right motor speed

            Serial.printf("L: %.1f R: %.1f\n", left, right);
        }
    }
}
```
Un código que permite combinar el código realizado en Python a arduino, permitiendo mandar la señal de lo que la computadora esta viendo al carro rc!

para eso, se tuvo que agregar variaas cosas al código de python original. Terminando con esto:

import math
import time

import cv2
import numpy as np
import serial


```
# ============================================================
# 1. PARAMETROS PARA MODIFICAR DURANTE LA CLASE
# ============================================================

## Configuracion de la camara y del robot
CAMARA = 0

## Configuracion de la comunicacion serial con el ESP32
PUERTO_COM = "COM9"
BAUDIOS = 115200
PERIODO_BT_S = 0.05          # 20 Hz: un comando cada 50 ms


## configuracion del robot
ID_ROBOT = 0                 # Cambiar al ID del ArUco de acuerdo al robot
PIXELES_POR_CM = 10.0        # SOLO EJEMPLO: medir durante la clase
L = 15.0                    # cm: MITAD de la distancia entre ruedas
R = 5.0                     # cm: radio de las ruedas

## Parametros del PID
Kp = 1.0
Ki = 0.0
Kd = 0.0
Kp_theta = 2.0

## Limites de tolerancia y velocidad


TOLERANCIA_CM = 2.0 # Distancia a la meta en cm para considerar que el robot llego
VEL_LINEAL_MAX_CM_S = 15.0 # Velocidad maxima del robot en cm/s
VEL_ANGULAR_MAX_RAD_S = 2.0 # Velocidad angular maxima del robot en rad/s
VEL_RUEDA_MAX_RAD_S = 10.0 # Velocidad maxima de las ruedas en rad/s
LIMITE_INTEGRAL = 20.0 # Limita cuanto puede acumularse la integral recordemos que podria volverse exponencial 
ANGULO_GIRO_PRIMERO_RAD = math.radians(45) # Angulo de error para que el robot gire primero antes de avanzar
DESFASE_FRENTE_RAD = 0.0     # Ajustar si el borde superior del ArUco no es el frente

# ============================================================
# 2. FUNCIONES MATEMATICAS AUXILIARES
# ============================================================

# Funcion para limitar los distintos valores a un rango [minimo, maximo]
def limitar(valor, minimo, maximo):
    return max(minimo, min(valor, maximo))


# Funcion para normalizar un angulo entre -pi y +pi y que no sea de 0 a 2pi
def normalizar_angulo(angulo):
    """Devuelve un angulo equivalente entre -pi y +pi."""
    return math.atan2(math.sin(angulo), math.cos(angulo))

# Funcion para obtener la pose del robot a partir de las esquinas del marcador ArUco
def obtener_pose_aruco(esquinas):
    """Posicion en pixeles y orientacion en radianes (X derecha, Y arriba)."""
    puntos = esquinas.reshape(4, 2)
    centro = puntos.mean(axis=0)
    # Punto medio superior del ArUco
    frente = (puntos[0] + puntos[1]) / 2.0

    # En la imagen, Y crece hacia ABAJO; para el control, Y crece hacia ARRIBA.
    theta = math.atan2(centro[1] - frente[1],
                       frente[0] - centro[0])
    theta = normalizar_angulo(theta + DESFASE_FRENTE_RAD)
    return centro, frente, theta


# ============================================================
# 3. CONTROL PID DE POSICION (DOS EJES)
# ============================================================

error_anterior = np.zeros(2)
integral = np.zeros(2)
tiempo_anterior = None


# Funcion que para reiniciar el error del PID, borrando el error anterior, la integral y el tiempo anterior.
def reiniciar_pid():
    global error_anterior, integral, tiempo_anterior
    error_anterior = np.zeros(2)
    integral = np.zeros(2)
    tiempo_anterior = None


def pid_posicion(error):
    global error_anterior, integral, tiempo_anterior
    ahora = time.monotonic()
    derivada = np.zeros(2)

    if tiempo_anterior is not None:
        dt = ahora - tiempo_anterior
        if dt > 1e-3:
            derivada = (error - error_anterior) / dt
            integral += error * dt
            integral = np.clip(integral, -LIMITE_INTEGRAL, LIMITE_INTEGRAL)

    error_anterior = error.copy()
    tiempo_anterior = ahora

    # Componentes [Vx, Vy] en cm/s, una vez calibrada la escala.
    velocidad = Kp * error + Ki * integral + Kd * derivada
    return velocidad[0], velocidad[1]


# ============================================================
# 4. CONTROL DE ORIENTACION Y CINEMATICA DIFERENCIAL
# ============================================================
def calcular_velocidades_ruedas(robot, theta, meta):
    # Las posiciones estan en pixeles, pero el PID trabaja en centimetros.
    error = np.array([meta[0] - robot[0],
                      robot[1] - meta[1]]) / PIXELES_POR_CM

    if np.linalg.norm(error) <= TOLERANCIA_CM:
        reiniciar_pid()
        return 0.0, 0.0, error, 0.0

    # Calcula el vector de velocidad su direccion indica hacia donde girar y cuanto avanzar
    Vx, Vy = pid_posicion(error)

    theta_deseada = math.atan2(Vy, Vx)
    error_theta = normalizar_angulo(theta_deseada - theta)

    # Controlador P para la velocidad angular del robot.
    w = limitar(Kp_theta * error_theta,
                -VEL_ANGULAR_MAX_RAD_S, VEL_ANGULAR_MAX_RAD_S)

    # Evita avanzar si el robot esta muy desalineado respecto a la meta.
    V = limitar(math.hypot(Vx, Vy), 0.0, VEL_LINEAL_MAX_CM_S)
    if abs(error_theta) > ANGULO_GIRO_PRIMERO_RAD:
        V = 0.0
    else:
        V *= max(0.0, math.cos(error_theta))

    # Robot diferencial: L es la mitad de la separacion entre ruedas; R es su radio.
    izquierda = (V - L * w) / R
    derecha = (V + L * w) / R

    # Escala ambas velocidades por igual para conservar la curvatura de giro.
    maximo = max(abs(izquierda), abs(derecha))
    if maximo > VEL_RUEDA_MAX_RAD_S:
        factor = VEL_RUEDA_MAX_RAD_S / maximo
        izquierda *= factor
        derecha *= factor

    return izquierda, derecha, error, error_theta


def enviar_bt(bt, izquierda, derecha):
    izquierda = limitar(izquierda, -10.0, 10.0)
    derecha = limitar(derecha, -10.0, 10.0)

    # Mantener el formato "izquierda,derecha\n" esperado por el ESP32.
    mensaje = f"{izquierda:.2f},{derecha:.2f}\n"
    bt.write(mensaje.encode("ascii"))


# ============================================================
# 5. CAMARA, DETECTORES Y BUCLE PRINCIPAL
# ============================================================
def principal():
    if PIXELES_POR_CM <= 0 or R <= 0 or L <= 0:
        raise ValueError("PIXELES_POR_CM, R y L deben ser positivos")

    diccionario_aruco = cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_4X4_50)
    detector = cv2.aruco.ArucoDetector(diccionario_aruco)

    camara = cv2.VideoCapture(CAMARA)
    if not camara.isOpened():
        raise RuntimeError("No se pudo abrir la camara")

    bt = None
    try:
        bt = serial.Serial(PUERTO_COM, BAUDIOS, timeout=0.1, write_timeout=0.1)
        time.sleep(2.0)  # Permitir que se establezca la conexion

        ultimo_envio = time.monotonic() - PERIODO_BT_S

        while True:
            correcto, imagen = camara.read()
            if not correcto:
                break

            alto, ancho = imagen.shape[:2]
            # Meta provisional: centro de la imagen
            meta = np.array([ancho / 2, alto / 2], dtype=float)

            esquinas, ids, _ = detector.detectMarkers(imagen)
            seleccionado = None
            if ids is not None:
                cv2.aruco.drawDetectedMarkers(imagen, esquinas, ids)
                for id_marcador, esquina in zip(ids.flatten(), esquinas):
                    if int(id_marcador) == ID_ROBOT:
                        seleccionado = esquina
                        break

            if seleccionado is not None:
                robot, frente, theta = obtener_pose_aruco(seleccionado)
                izquierda, derecha, error, error_theta = calcular_velocidades_ruedas(
                    robot, theta, meta
                )

                p = tuple(robot.astype(int))
                f = tuple(frente.astype(int))
                t = tuple(meta.astype(int))
                cv2.line(imagen, p, f, (0, 255, 255), 2)
                cv2.line(imagen, p, t, (140, 140, 140), 1)
                cv2.putText(imagen, f"Error: ({error[0]:.1f}, {error[1]:.1f}) cm",
                            (10, 25), cv2.FONT_HERSHEY_SIMPLEX, .55, (255, 255, 0), 2)
                cv2.putText(imagen, f"Angulo: {math.degrees(theta):.1f} grados  "
                                   f"Error angular: {math.degrees(error_theta):.1f} grados",
                            (10, 50), cv2.FONT_HERSHEY_SIMPLEX, .55, (255, 255, 0), 2)
                cv2.putText(imagen, f"Ruedas: {izquierda:.2f}, {derecha:.2f} rad/s",
                            (10, 75), cv2.FONT_HERSHEY_SIMPLEX, .55, (255, 255, 0), 2)
            else:
                reiniciar_pid()
                izquierda = derecha = 0.0
                cv2.putText(imagen, "MARCADOR / META NO DETECTADOS: ALTO",
                            (10, 25), cv2.FONT_HERSHEY_SIMPLEX, .6, (0, 0, 255), 2)

            ahora = time.monotonic()
            if ahora - ultimo_envio >= PERIODO_BT_S:
                enviar_bt(bt, izquierda, derecha)
                ultimo_envio = ahora

            cv2.circle(imagen, tuple(meta.astype(int)), 6, (255, 255, 0), -1)
            cv2.imshow("Control del robot - Practica", imagen)

            if cv2.waitKey(1) & 0xFF == ord("q"):
                break
    finally:
        if bt is not None and bt.is_open:
            try:
                enviar_bt(bt, 0, 0)
                bt.flush()
            finally:
                bt.close()
        camara.release()
        cv2.destroyAllWindows()


if __name__ == "__main__":
    principal()
```

Un  código, que, aunque extremadamente largo para mi gusto, oliver ayudo bastante a hacerlo, separandolo con secciones de que hace cada cosa.