# seguidor_de_lineas
#include <IRremote.hpp>

#define PIN_IR 2

#define LED_READY 8
#define LED_GO    9

// ===== ESTADOS =====
#define EST_RESET 0
#define EST_READY 1
#define EST_GO    2

// ===== CONTROL JUEZ =====
#define IR_READY 0x5448BF41
#define IR_GO    0xA8895765
#define IR_RESET 0x8570FF64

int estado = EST_RESET;

// ===== L298N  =====
#define IN1 6
#define IN2 7
#define IN3 11
#define IN4 12

// ===== SENSORES =====
#define S1 A0
#define S2 A1
#define S3 A2
#define S4 A3

void setup() {
  pinMode(LED_READY, OUTPUT);
  pinMode(LED_GO, OUTPUT);

  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);

  pinMode(S1, INPUT);
  pinMode(S2, INPUT);
  pinMode(S3, INPUT);
  pinMode(S4, INPUT);

  IrReceiver.begin(PIN_IR, ENABLE_LED_FEEDBACK);
}

void loop() {

  // ===== IR =====
  if (IrReceiver.decode()) {
    uint32_t codigo = IrReceiver.decodedIRData.decodedRawData;

    if (codigo == IR_READY) estado = EST_READY;
    else if (codigo == IR_GO) estado = EST_GO;
    else if (codigo == IR_RESET) estado = EST_RESET;

    IrReceiver.resume();
  }

  // ===== ESTADOS =====
  if (estado == EST_RESET) {
    detener();
    digitalWrite(LED_READY, LOW);
    digitalWrite(LED_GO, LOW);
  }
  else if (estado == EST_READY) {
    detener();
    digitalWrite(LED_READY, HIGH);
    digitalWrite(LED_GO, LOW);
  }
  else if (estado == EST_GO) {
    digitalWrite(LED_READY, LOW);
    digitalWrite(LED_GO, HIGH);
    seguidorLinea();
  }
}

// ================= FUNCIONES =================

void seguidorLinea() {
  int s1 = digitalRead(S1);
  int s2 = digitalRead(S2);
  int s3 = digitalRead(S3);
  int s4 = digitalRead(S4);

  // CENTRO
  if (s2 == 1 && s3 == 1) {
    adelante();
  }
  // DESVIADO IZQUIERDA
  else if (s1 == 1 || s2 == 1) {
    izquierda();
  }
  // DESVIADO DERECHA
  else if (s3 == 1 || s4 == 1) {
    derecha();
  }
  else {
    adelante();
  }
}

void adelante() {
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
}

void izquierda() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, LOW);   // rueda izq frena
  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
}

void derecha() {
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, LOW);   // rueda der frena
}

void detener() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, LOW);
}
