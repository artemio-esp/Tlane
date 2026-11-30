# Tlane

App iOS para gestionar el inventario, las ventas y el negocio de comerciantes informales y artesanos: tianguis, mercados y ferias.

🏆 **Ganador del Hackathon Local iOS UDLAP 2026** (18 al 20 de abril de 2026, UDLAP)

## ¿Qué hace?

| Función | Descripción |
|---|---|
| **Inventario** | Alta de productos con nombre, categoría, precio, stock y foto. Soporta piezas únicas (artesanías) y productos con varias unidades. |
| **Reconocimiento de productos** | Con la cámara, un modelo de CoreML clasifica el producto y sugiere su categoría. Si la confianza es menor al 70 %, la categoría queda como "otro". |
| **Caja y cobro** | Registro de ventas en efectivo o digital. El cobro digital usa una simulación de *Tap to Pay*. |
| **Consejero de negocio** | Con Foundation Models (Apple Intelligence), analiza las ventas y el inventario y genera un consejo breve en español: qué hacer hoy, por qué y alertas de stock. Todo se procesa en el dispositivo. |
| **Siri y Atajos** | App Intents para agregar productos, registrar ventas, registrar gastos y reducir stock sin abrir la app. |

## Tecnologías

- **Swift y SwiftUI** para la interfaz
- **SwiftData** para la persistencia local (la app funciona sin conexión)
- **CoreML y Vision** para clasificar productos a partir de una foto
- **Foundation Models** para generar consejos con IA en el dispositivo
- **App Intents** para la integración con Siri y Atajos

## Estructura del proyecto

```
Tlane/
├── App/            Punto de entrada y contenedor de SwiftData
├── Models/         Product, Sale, SaleItem, PaymentMethod
├── Views/          Home, Caja, Capture, Inventory y bienvenida
├── ViewModels/     Lógica de inventario, captura, insights e intents
├── MLServices/     Clasificador de productos (CoreML + Vision)
├── Intelligence/   Consejero con Foundation Models
├── Payments/       Simulación de Tap to Pay
├── Components/     Cámara, hojas flotantes y otros componentes
└── Extensions/     Colores y utilidades
TlaneClassifier1.mlmodel    Modelo de clasificación entrenado con Create ML
```

## Cómo ejecutarlo

1. Clona el repositorio y abre `Tlane 2.xcodeproj` en Xcode.
2. Elige un simulador o un iPhone y presiona **Run**.
3. Para probar el **Consejero**, necesitas un dispositivo con Apple Intelligence activado. Sin él, la app muestra una vista de respaldo.
4. Para probar la **clasificación con la cámara**, usa un iPhone físico: el simulador no tiene cámara.

## Limitaciones conocidas

- El cobro digital es una **simulación**. Está pendiente integrar `ProximityReader`, que requiere permisos comerciales de Apple para *Tap to Pay on iPhone*.
- El clasificador reconoce solo las categorías con las que se entrenó: escultura de piedra, llavero, escultura de ónix y "otro".

## Presentación del hackathon

📄 [Ver presentación (PDF)](docs/Tlane-presentacion.pdf)

## Equipo

| Integrante | Rol |
|---|---|
| Artemio Espino Argüelles | Entrenamiento de modelos |
| [@Jesus17632](https://github.com/Jesus17632) | Diseño de UI/UX |
| Sarah Carretero | Comunicación |

## Otros usos

Tlane se usó como caso real en un taller de 25 minutos sobre CoreML y SwiftUI.
