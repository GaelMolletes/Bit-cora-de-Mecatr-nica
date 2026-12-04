# Sesión número 11 de Mecatrónica (Viernes 6 de noviembre de 2026)
Ahora si empezamos con lo "dificil" en si del proyectyo. Empezamos a  revisar commo pasar la informmación de cámara, al carrito RC.

Empezamos con un código que nos proporcionó Oliver.

```
import cv2

# Initialize detectors
qr_detector = cv2.QRCodeDetector()

aruco_dict = cv2.aruco.getPredefinedDictionary(
    cv2.aruco.DICT_4X4_50
)
aruco_detector = cv2.aruco.ArucoDetector(aruco_dict)

# Open webcam
cap = cv2.VideoCapture(0)

while True:
    ret, frame = cap.read()
    if not ret:
        break

    # --- QR Code Detection ---
    data, points, _ = qr_detector.detectAndDecode(frame)

    if points is not None:
        pts = points.astype(int).reshape(-1, 1, 2)
        cv2.polylines(frame, [pts], True, (0, 255, 0), 2)

        if data:
            cv2.putText(frame, data, tuple(pts[0, 0]),
                        cv2.FONT_HERSHEY_SIMPLEX, 0.7,
                        (0, 255, 0), 2)

    # --- ArUco Detection ---
    corners, ids, _ = aruco_detector.detectMarkers(frame)

    if ids is not None:
        cv2.aruco.drawDetectedMarkers(frame, corners, ids)

        for marker_id in ids.flatten():
            print("ArUco ID:", marker_id)

    cv2.imshow("QR + ArUco Detector", frame)

    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()

```
Un código, que, con lo visto en la sesión número 7, nos permite detectar un código QR, en este caso, un código QR Aruco, los cuales son codigos qr pequeñitos que se utilizan para poder detectar de mamnera precisa algo por la visión de la computadora. En este caso, para poder detectar excatamente la pocisión del vehículo y combinarlo con lo visto anteriormemnte del PID.

En fin, en esta sesión Oliver nos enseño como combinar todo. Pues empezamos a realizar una versión unicammente visual de como aplicar el sistema PID dentro del código. Curiosamente, la unidad de medida que se utilizara para la detección, es de Pixeles. 

### Código combinado con PID
En el siguiente código, se implemento todo un sistema de PID, el cual permite a la visión por computadora localizar el borde del código QR, la distancía del qr a la "Meta".

```
#ERROR A PARTIR DEL CENTRO


import cv2
import numpy as np
import time
import math




# Formula Error
'''
Error = meta-donde estoy
'''
mx=320
my=240
error_x=0
error_y=0
error_x_ant=0
error_y_ant=0
Kp=2
Kd=1
Ki=0.5
anterior=time.time()
integral_x=0
integral_y=0

qr_detector = cv2.QRCodeDetector()

aruco_dict = cv2.aruco.getPredefinedDictionary(
    cv2.aruco.DICT_4X4_50
)
aruco_detector = cv2.aruco.ArucoDetector(aruco_dict)

cap = cv2.VideoCapture(0)

while True:
    ret, frame = cap.read()
    if not ret:
        break

    # --- QR Code Detection ---
    data, points, _ = qr_detector.detectAndDecode(frame)

    if points is not None:
        pts = points.reshape(4, 2)
        cx, cy = np.mean(pts, axis=0).astype(int)

        cv2.polylines(frame, [pts.astype(int)], True,
                      (0, 255, 0), 2)

        cv2.circle(frame, (cx, cy), 5, (0, 0, 255), -1)

        cv2.putText(frame, f"QR: ({cx}, {cy})",
                    (cx + 10, cy - 10),
                    cv2.FONT_HERSHEY_SIMPLEX, 0.6,
                    (0, 255, 0), 2)

    # --- ArUco Detection ---
    corners, ids, _ = aruco_detector.detectMarkers(frame)

    if ids is not None:
        cv2.aruco.drawDetectedMarkers(frame, corners, ids)

        for marker_id, corner in zip(ids.flatten(), corners):
            pts = corner.reshape(4, 2)

            #CENTRO DE MI ARUCO
            cx, cy = np.mean(pts, axis=0).astype(int)


            #calculo del angulo del carro
            frente_X, frente_y= (pts[0] + pts[1])/2
            thetha_actual = math.atan2((cy-frente_y),(cx-frente_X))
            thetha_deg = np.rad2deg(thetha_actual)
            cv2.line(frame, (int(frente_X),int(frente_y)),(cx,cy), (0,127,0),  thickness=2, lineType=cv2.LINE_AA)
            cv2.putText(frame, f"Thetha: ({thetha_deg})",
                        (0, 80),
                        cv2.FONT_HERSHEY_SIMPLEX, 0.5,
                        (255, 0, 0), 2)
            
            #ERROR CON RESPECTO AL CENTRO DE MI PANTALLA (MX,MY)
            error_x=mx-cx
            error_y=my-cy

            

            #Saca el tiempo transcurrido entre que calcule el error
            actual=time.time()
            dif_tiempo = actual - anterior
            anterior=actual
            
            #Calcula la derivada del error
            derivada_x = (error_x - error_x_ant)/dif_tiempo
            derivada_y = (error_y - error_y_ant)/dif_tiempo
            error_y_ant = error_y

            #calcula la integral del error
            integral_x = integral_x + error_x * dif_tiempo
            integral_y = integral_y + error_y * dif_tiempo

            #calculo la velocidad LINEAL para moverme
            Vx=error_x*Kp + Kd * derivada_x + Ki * integral_x
            Vy=error_x*Kp + Kd * derivada_y + Ki * integral_y

            print(f"Vx: {Vx}, Vy: {Vy}")
            cv2.circle(frame, (cx, cy), 5,
                       (0, 0, 255), -1)

            cv2.line(frame, (mx,my),(cx,cy), (127,127,127),  thickness=2, lineType=cv2.LINE_AA)

            cv2.putText(frame, f"ID {marker_id}: ({cx}, {cy})",
                        (cx + 10, cy + 20),
                        cv2.FONT_HERSHEY_SIMPLEX, 0.5,
                        (255, 0, 0), 2)

    cv2.circle(frame, (mx, my), 5,
                       (255, 255, 0), -1)

    
    

    cv2.putText(frame, f"E_x: {error_x}, E_y: {error_y}",
                (0,15), cv2.FONT_HERSHEY_SIMPLEX, 1.0, (255, 255, 0), 2)

    cv2.imshow("QR + ArUco Detector", frame)##MUESTRO PANTALLA

    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
```
**Ejemplo de como se vería**
![Diagrama del sistema](../recursos/imgs/11.1.png)
Como se puede apreciar, nos dice de cuanto es el Error en X, y en Y.
Al igual que se puede apreciar los valores dentro de la consola.
```
Vx: -175.23, Vy: -251.26
Vx: -180.02, Vy: -218.42
Vx: -172.73, Vy: -225.54
Vx: -181.49, Vy: -181.59
Vx: -146.67, Vy: -220.25
Vx: -145.20, Vy: -248.60
Vx: -143.88, Vy: -249.78
Vx: -172.84, Vy: -281.88
Vx: -142.78, Vy: -254.61
Vx: -245.61, Vy: -255.93
```

Eso fue todo de la sesión del día de hoy. Bastante resumido, pero abarcando todo lo importante.
