# 💳 Sistema de Pagos – Polimorfismo en POO

Aplicación de **consola en Python** que modela un sistema de pagos para ilustrar el principio de **polimorfismo** de la Programación Orientada a Objetos. Una misma compra puede pagarse con distintos métodos, y cada uno calcula el total de forma propia.

## 📌 Descripción

La clase `Compra` recibe un monto y un método de pago, y delega en este último el cálculo del total. Así, agregar un nuevo método de pago no requiere modificar la lógica de `Compra`.

## 🧩 Diseño

| Clase / Archivo | Rol |
|---|---|
| `MetodoPago.py` | Clase base que define el contrato común de los métodos de pago. |
| `PagoTarjetaCredito.py` | Método de pago con tarjeta de crédito. |
| `PagoTransferenciaBancaria.py` | Método de pago por transferencia bancaria. |
| `PagoBilleteraDigital.py` | Método de pago con billetera digital. |
| `PagoCriptomonedas.py` | Método de pago con criptomonedas. |
| `Compra.py` | Representa una compra: recibe un monto y un método de pago, y expone `calcular_total()`. |
| `main.py` | Punto de entrada: crea una compra por cada método de pago y muestra el total resultante. |

**Polimorfismo en acción:** `Compra` trabaja con cualquier objeto de tipo `MetodoPago`, y cada subclase responde de manera distinta al cálculo del total.

## 🛠️ Tecnologías

- Python 3

## 🚀 Cómo ejecutarlo

1. Clona el repositorio:
```bash
   git clone https://github.com/Astra-Dev01/Sistema_de_Pagos.git
   cd Sistema_de_Pagos
```
2. Ejecuta el programa:
```bash
   python main.py
```

El programa crea cuatro compras del mismo monto (25 000), una por método de pago, e imprime el total de cada una para comparar los resultados.

## 🔮 Posibles mejoras

- Definir `MetodoPago` como clase abstracta (`abc.ABC`) con un método abstracto.
- Permitir elegir el monto y el método de pago por entrada del usuario.
- Agregar nuevos métodos de pago (por ejemplo, efectivo o débito).
- Pruebas unitarias para el cálculo de cada método.
- Excluir `__pycache__/` con un `.gitignore`.

## 👤 Autor

Desarrollado por [Astra-Dev01](https://github.com/Astra-Dev01).
