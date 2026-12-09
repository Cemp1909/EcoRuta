# ♻️ EcoRuta — Clasificación inteligente de residuos con IA

Aplicación móvil que ayuda a **separar correctamente los residuos**: el usuario toma una foto, un modelo de inteligencia artificial identifica el tipo de residuo y la app indica cómo manejarlo.

Desarrollada en equipo de tres personas para un **evento de la Universidad Cooperativa de Colombia**, como respuesta a una necesidad planteada por los organizadores.

---

## ✨ Funcionalidades

- 📷 **Clasificación por foto:** el modelo reconoce **9 categorías**: plástico, vidrio, papel, cartón, metal, orgánico, electrónico, animal y "no es residuo".
- 🗺️ **Mapa con geolocalización** del usuario.
- 👤 **Registro e inicio de sesión** con autenticación segura (JWT + contraseñas cifradas con bcrypt).
- 🗂️ **Historial de clasificaciones.**

## 🧠 Modelo de IA

- Red **MobileNetV3** preentrenada y **ajustada (fine-tuning)** con un dataset propio de residuos.
- Servida como API con **FastAPI**; preprocesamiento de imágenes con OpenCV y Pillow.
- Script de entrenamiento reproducible (`ia-service/train_residuos.py`, guía en `TRAINING.md`).

## 🛠️ Tecnologías

| Capa | Tecnologías |
|---|---|
| App móvil | Flutter / Dart · flutter_map · Geolocator · image_picker |
| Servicio de IA | Python · FastAPI · PyTorch · torchvision · OpenCV |
| Backend | Node.js · Express · MongoDB (Mongoose) · JWT · bcrypt |

## 🏗️ Arquitectura

```
App Flutter ──► Backend Node.js (auth, usuarios) ──► MongoDB
     │
     └────────► Servicio IA (FastAPI + PyTorch) ──► clasificación del residuo
```

## 🚀 Cómo ejecutarlo

```bash
# Backend
cd backend && npm install && npm start        # requiere MONGO_URI y JWT_SECRET en .env

# Servicio de IA
cd ia-service && pip install -r requirements.txt
uvicorn app:app --reload

# App
flutter pub get && flutter run
```

## 👥 Equipo

- Nikol Alexandra Velandia Ortiz
- Camilo Mora
- Felipe Holguín
