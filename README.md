# Hosman Javier Nieto Cruz

**Estudiante de Ingeniería Electrónica · Universidad Distrital Francisco José de Caldas · Bogotá, Colombia (materias terminadas; grado previsto: marzo de 2027)**

Sistemas embebidos · Instrumentación biomédica · Automatización industrial (PLC) · Control digital · IA aplicada a la electrónica

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Hosman%20Nieto-0A66C2?style=flat)](https://www.linkedin.com/in/hosman-nieto-998250378)

> **In English:** Electronic Engineering student at Universidad Distrital Francisco José de Caldas (Bogotá, Colombia), coursework completed, expected to graduate in March 2027. I build complete electronic systems (analog front-end, firmware, user interface and validation) in embedded systems, biomedical instrumentation, industrial automation with PLCs and digital control. I also apply AI, both inside the systems I build and as an everyday engineering tool.

---

## Sobre mí

Diseño sistemas electrónicos completos, desde el acondicionamiento analógico de una señal hasta el firmware, la interfaz y la validación con datos. Soy también Técnico en Instalaciones Eléctricas Residenciales del SENA.

Actualmente hago mi pasantía de grado en la Oficina de Extensión – IDEXUD de la Universidad Distrital Francisco José de Caldas, donde desarrollo con un compañero un dashboard web (FastAPI, PostgreSQL, Docker, React) con un asistente de IA local en piloto.

**Mi relación con la IA:**
- **La entiendo por dentro:** implementé clasificadores desde cero con NumPy y entrené redes CNN y CNN-LSTM para señales biomédicas e imágenes.
- **La integro en sistemas reales:** en la pasantía en IDEXUD pusimos en piloto un modelo de lenguaje local (Ollama), con permisos de solo lectura y sin salida a internet, para que los datos no salgan de la Universidad Distrital.
- **La uso como herramienta de trabajo:** programo, documento e investigo con asistentes como Claude Code, con un flujo propio de agentes especializados y una regla fija: ningún resultado se entrega sin verificarlo contra la fuente, la medición o la simulación.

---

## Proyectos destacados

| Proyecto | Qué hace | Tecnologías |
|---|---|---|
| [**Monitor de frecuencia cardíaca ECG + PPG**](https://github.com/oHs-coder/PPG-ECG-Heart-Rate-Monitor) | Adquiere ECG y PPG al mismo tiempo, los envía por WiFi y calcula los BPM por intervalos R-R y pico a pico | ESP32, acondicionamiento analógico, Python |
| [**Control de Chrome Dino con EMG**](https://github.com/oHs-coder/EMG-Chrome-Dino) | Interfaz de electromiografía de superficie: el bíceps derecho salta y el izquierdo se agacha | AD620, filtros activos, ESP32, UDP, Python |
| [**App de frecuencia cardíaca con rPPG**](https://github.com/oHs-coder/PPG-Camera-Heart-Rate) | Estima los BPM con la cámara frontal del celular y un filtro Butterworth de fase cero (0,4–5,0 Hz) | Android, procesamiento de señales |
| [**Celda de manufactura flexible**](https://github.com/oHs-coder/Flexible-Manufacturing-Cell) | PLC con 40 pasos de Grafcet, HMI de 7 pantallas y gemelo digital por Modbus TCP/IP (validado en simulación) | Schneider Modicon M340, Unity Pro, Weintek, Factory I/O |
| [**Detección de celdas solares defectuosas en imágenes EL**](https://github.com/JCaceres-R/solar-cell-el-defect-detection) | Procesamiento de imagen y CNN: AUC de 0,844 en 402 celdas de 7 paneles no vistos (en equipo; repo de un compañero) | Python, OpenCV, scikit-image, PyTorch |
| [**Clasificación de arritmias ECG**](https://github.com/oHs-coder/ECG-Arrhythmia-Classification) | CNN-LSTM con 98,59 % de exactitud en MIT-BIH (partición intrapaciente); artículo en formato IEEE | TensorFlow/Keras, wavelets |
| [**Aeropéndulo: identificación y control digital**](https://github.com/oHs-coder/Aeropendulum-Digital-Control) | Identificación experimental, lugar de las raíces y PID discreto con interfaz serie propia | MATLAB, microcontrolador, MPU6050 |
| [**Robot con Raspberry Pi Pico W**](https://github.com/oHs-coder/Sistemas-Embebidos-I) | Robot diferencial con 3 servos, avance y giro en lazo cerrado con encoders, y órdenes en JSON por WiFi | MicroPython, Pico W, encoders |
| [**Control PI de un motor DC: cuatro discretizaciones**](https://github.com/oHs-coder/Control-II) | El mismo PI discretizado por Tustin, diferencias hacia adelante y hacia atrás e invarianza al impulso, con Ts = 8 ms | Arduino Mega, Timer1, DAC MCP4725 |
| [**Microcontroladores: PIC18F, AVR y ESP32**](https://github.com/oHs-coder/Microcontrollers-Portfolio) | PWM por software de 3 canales en ensamblador con interrupciones, multímetro y regulador LM317 | PIC18F25K50, MPASM, Arduino |
| [**Talleres de Inteligencia Computacional**](https://github.com/oHs-coder/Computational-Intelligence-Workshops) | Bayes, pseudoinversa, perceptrón Pocket y LMS implementados solo con NumPy | Python, NumPy |

La mayoría son proyectos académicos en equipo; los repositorios del portafolio indican sus autores.

---

## Tecnologías

**Hardware y embebidos**
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat&logo=espressif&logoColor=white)
![PIC](https://img.shields.io/badge/PIC18F-MPASM-C1272D?style=flat)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=flat&logo=arduino&logoColor=white)
![Raspberry Pi Pico](https://img.shields.io/badge/Raspberry%20Pi%20Pico%20W-A22846?style=flat&logo=raspberrypi&logoColor=white)
![PLC](https://img.shields.io/badge/PLC-Modicon%20M340-3DCD58?style=flat&logo=schneiderelectric&logoColor=white)
![Altium](https://img.shields.io/badge/Altium%20Designer-A5915F?style=flat)
![Fusion](https://img.shields.io/badge/Autodesk%20Fusion-FF6B00?style=flat&logo=autodesk&logoColor=white)

**Señales, control e IA**
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=flat)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-LLM%20local-000000?style=flat&logo=ollama&logoColor=white)

**Software**
![C](https://img.shields.io/badge/C%2FC%2B%2B-00599C?style=flat&logo=cplusplus&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat&logo=latex&logoColor=white)

---

**Contacto:** [LinkedIn](https://www.linkedin.com/in/hosman-nieto-998250378)
