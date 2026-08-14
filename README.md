# 🌱 Monitoreo IoT - Campus La María UTEQ

<img src="public/captura.png">

Aplicación web para monitorear y visualizar datos en tiempo real de una red de sensores distribuidos en el Campus La María de la Universidad Técnica Estatal de Quevedo (UTEQ).

## 📋 Características

- **Dashboard en Tiempo Real**: Visualización de datos actuales de temperatura, humedad y otras variables del sensor
- **Histórico de Datos**: Seguimiento de lecturas históricas para análisis de tendencias
- **Múltiples Ubicaciones**: Gestión de una red de sensores distribuidos en diferentes zonas del campus
- **Navegación Intuitiva**: Interfaz fácil de usar para seleccionar y monitorear sensores
- **Zona Horaria Localizada**: Datos mostrados en hora de América/Guayaquil
- **Sincronización en Tiempo Real**: Actualizaciones automáticas de datos con Firebase

## 🛠️ Stack Tecnológico

- **Frontend**: React 19 + Vite
- **Enrutamiento**: React Router v7
- **Base de Datos**: Firebase Realtime Database
- **Herramientas**: Oxlint para análisis de código

## 📁 Estructura del Proyecto

```
src/
├── pages/              # Páginas principales de la aplicación
│   ├── Dashboard.jsx   # Vista detallada de sensor individual
│   └── Ubicaciones.jsx # Lista de sensores disponibles
├── components/         # Componentes reutilizables
│   ├── Navbar.jsx      # Barra de navegación
│   └── SensorCard.jsx  # Tarjeta para visualizar datos del sensor
├── hooks/              # Hooks personalizados
│   └── useSensorData.jsx # Hook para obtener datos del sensor
├── services/           # Servicios
│   └── firebase.js     # Configuración de Firebase
└── styles/             # Estilos CSS
```

## 🚀 Instalación y Uso

### Requisitos previos
- Node.js 16+
- npm o yarn

### Instalación

```bash
npm install
```

### Desarrollo

```bash
npm run dev
```

La aplicación estará disponible en `http://localhost:5173`

### Compilación para producción

```bash
npm run build
```

### Validación de código

```bash
npm run lint
```

### Vista previa de producción

```bash
npm run preview
```

## 📊 Rutas principales

- `/sensor/:sensorId` - Dashboard de un sensor específico
- `/ubicaciones` - Lista de todas las ubicaciones con sensores
- `/` - Redirecciona al primer sensor por defecto

## 🔧 Configuración

Asegúrate de configurar las variables de entorno necesarias para la conexión con Firebase en `src/services/firebase.js`

## 📄 Licencia

Proyecto académico - UTEQ
