# 🌌 3D Engine (Android) — First Step Into 3D

This project is my first journey into the 3D world: a **3D engine built from scratch for Android**.  
It renders and interacts with 3D models in real time using **OpenGL ES 2.0**, with touch controls and useful debug views.

## ✨ Features

- ✅ Load 3D models: **OBJ**, **STL**, **DAE (Collada)**
- 🎨 Texture loading and rendering
- 💡 Lighting support with a moving light source
- 🧱 Wireframe / points / faces rendering modes
- 📦 Bounding boxes & face normals visualization
- 🦴 Skeleton view + animation playback
- 🎯 Object picking + collision checks
- 🤏 Touch gestures: pan, zoom, rotate camera
- 📷 Camera preview support (AR-style background)

## 🧩 What This Engine Can Do

| Capability | Details |
|---|---|
| Model formats | OBJ, STL, DAE (Collada) |
| Rendering modes | Faces, Wireframe, Points |
| Visual debug | Bounding boxes, Normals, Skeleton |
| Lighting | Dynamic light + light bulb render |
| Animation | Skeleton animation support |
| Interaction | Touch rotate, zoom, pan |
| Selection | Tap to select objects |
| Collision | Ray/triangle intersection |
| Platform | Android + OpenGL ES 2.0 |

## 🛠️ Project Structure

- `app/` → Android app that loads and displays models
- `engine-release/` → Engine AAR module
- `app/src/main/java/com/example/a3d/Controller/` → Rendering, scene, and touch controls

## 🚀 Quick Start

1. Open the project in **Android Studio**
2. Build and run on a real device (recommended for performance)
3. Place a model file on the device (default path below)

Default model path used in the demo:
```
/storage/emulated/0/test/BMW X5 4.obj
```

> You can change the model path and type in `Single3DModelActivity`.

## 📌 Notes

- This is a **learning project** and the first version of my 3D engine.
- The engine focuses on **real-time rendering + interaction**.
- Future improvements could include better UI controls, more formats, and PBR materials.

## 🧠 Credits

Built with ❤️ for learning OpenGL and 3D graphics on Android.
