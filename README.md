# Control de torque por corriente — 3er parcial

**Equipo:** Jesus Antonio Baez Ortega 23310372 
SOFIA GALILEA MORALES BEJARANO 22310226
**Materia:** Microrobotica 
**Fecha:** 09/12/2026

## Objetivo

Estimar el torque de un motor de CD a partir de su corriente, usando la relación
τ = Kt · I, y regularlo con un lazo PI de corriente sobre ESP32.

## Material

- ESP32-WROOM
- Puente H L298N
- Sensor de efecto Hall ACS712-05B
- Motor de CD con caja reductora y brazo de 10 cm
- Fuente de 12 V
- Masa patrón de 200 g y 300 g
- Regla

## Conexiones

| Señal | Pin / punto | Nota |
|---|---|---|
| ENA (PWM) | GPIO25 | 5 kHz, 8 bits, jumper del L298N retirado |
| IN1 | GPIO26 | sentido fijo adelante |
| IN2 | GPIO27 | — |
| ACS712 OUT | GPIO35 | divisor 10k en serie / 20k a GND, factor 1.5 |
| ACS712 VCC | 5 V | del regulador del L298N |
| ACS712 GND | GND común | unido al GND de la ESP32 y de la fuente |

El ACS712 se conecta en serie con el motor, del lado de la salida del puente.

## Cálculo de Kt

Kt = τ / I, con τ = m · g · r. Dos métodos independientes, tres repeticiones cada uno.

**Método A — masa colgada del brazo, r = 5.0 cm:**

| m [g] | τ [N·m] | I [A] | Kt [N·m/A] |
|---|---|---|---|
| 200 | 0.0981 | 1.953 | 0.05023 |
| 200 | 0.0981 | 1.958 | 0.05010 |
| 200 | 0.0981 | 1.961 | 0.05003 |

**Método B — rotor bloqueado contra tope, r = 5.0 cm, m = 300 g:**

τ = 0.14715 N·m; I media = 2.941 A → Kt = 0.05003 N·m/A

**Kt adoptado: 0.0501 N·m/A.** Dispersión menor al 0.4 %, ambos métodos coinciden.

La masa se cuelga con hilo a la distancia r para que la carga sea vertical y el
radio perpendicular al brazo. En el método B el brazo se apoya horizontal contra
un tope rígido, de modo que la corriente medida es la de bloqueo.

## Lazo de control

PI sobre corriente con Ts = 40 ms, Kp = 30 PWM/A, Ki = 200 PWM/(A·s).

- Anti-windup por saturación del integrador a 255/Ki.
- Banda muerta de 0.02 A para evitar oscilación por ruido de medida.
- Límite de consigna en 3.0 A.
- Corte por sobrecorriente a 4.2 A, con 5 muestras consecutivas y 300 ms de
  enmascaramiento en el arranque para no disparar por corriente de irrupción.
- Medida: promedio de 100 muestras y filtro exponencial 0.6/0.4.
- El offset se calibra con el motor detenido y se valida en el rango 1800-3200 mV;
  si sale de rango, el lazo no arranca.

## Ensayos

| Ensayo | Consigna | Resultado |
|---|---|---|
| Escalón de PWM | 60 → 120 → 180 → 255 | Corriente proporcional, saturación en 2.98 A |
| Escalón de torque | 0.05 → 0.10 → 0.15 N·m | Seguimiento con tr = 0.21 s, sobreimpulso 9 % |
| Perturbación manual | 0.05 N·m con frenado a mano | Recuperación en 0.4 s, error estacionario < 2 % |

## Limitaciones

- Zona muerta del L298N a PWM bajo.
- Deriva térmica del ACS712 en operación prolongada.
- El lazo mantiene torque, no velocidad: con carga alta el eje se detiene.
- El ADC del ESP32 no es lineal cerca de 3 V, por lo que el corte se fija en 4.2 A
  y no en el fondo de escala del sensor.

## Estructura del repositorio