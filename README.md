# OpenCV Face Detection 👤

Detector de rostros en tiempo real usando OpenCV y Python. Captura video desde tu cámara web e identifica rostros en vivo.

## 📋 Requisitos Previos

- **Python 3.11.6** o superior
- **pip** (gestor de paquetes de Python)
- **Cámara web** conectada a tu computadora

## 🛠️ Versiones Utilizadas

| Componente | Versión |
|-----------|---------|
| Python | 3.11.6 |
| OpenCV (cv2) | 4.8.1.78 |
| NumPy | 1.26.4 |

## 📦 Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/tu-usuario/opencvpython.git
cd opencvpython
```

### 2. Crear un entorno virtual (opcional pero recomendado)

```bash
python -m venv venv
venv\Scripts\activate
```

### 3. Instalar las dependencias

```bash
pip install -r requirements.txt
```

**O instalar manualmente:**

```bash
pip install opencv-python==4.8.1.78
pip install numpy==1.26.4
```

## 🚀 Ejecución

Ejecuta el programa con:

```bash
python main.py
```

**En Windows con el lanzador py:**

```bash
py main.py
```

## 📖 Uso

1. El programa abrirá una ventana con tu cámara web en vivo
2. Los rostros detectados serán marcados con un rectángulo azul
3. Para salir, presiona **ESC** en la ventana de video

## 📁 Estructura del Proyecto

```
opencvpython/
│
├── main.py                                  # Script principal
├── haarcascade_frontalface_default.xml     # Clasificador Haar Cascade
├── requirements.txt                         # Dependencias del proyecto
└── README.md                               # Este archivo
```

## 🔧 Solución de Problemas

### Error: `No module named 'cv2'`
- Asegúrate de haber instalado las dependencias: `pip install -r requirements.txt`

### Error: `AttributeError: _ARRAY_API not found`
- Esto ocurre si NumPy 2.x está instalado. Degrada a NumPy 1.26.4:
  ```bash
  pip install "numpy<2"
  ```

### La cámara no se activa
- Verifica que tu cámara esté conectada y disponible
- Cierra otras aplicaciones que usen la cámara
- Reinicia el script

### Error: `Python no encontrado`
- Agrega Python al PATH de tu sistema:
  1. Busca "variables de entorno" en Windows
  2. Click en "Configuración avanzada del sistema"
  3. Click en "Variables de entorno"
  4. Agrega: `C:\Users\TuUsuario\AppData\Local\Programs\Python\Python311`

## 📄 Archivo requirements.txt

Crear un archivo `requirements.txt` en la raíz del proyecto:

```
opencv-python==4.8.1.78
numpy==1.26.4
```

## 🎯 Funcionalidades

- ✅ Captura de video en tiempo real
- ✅ Detección de rostros usando Haar Cascade
- ✅ Visualización en vivo con rectángulos
- ✅ Interfaz simple y ligera
- ✅ Presiona ESC para salir

## 📝 Licencia

Este proyecto utiliza:
- OpenCV (con licencia Apache 2.0)
- NumPy (con licencia BSD)

## 👨‍💻 Autor

Fernando

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Para cambios importantes, abre un issue o fork del proyecto.

---

**Última actualización:** 30 de Noviembre de 2026
