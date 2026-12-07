# 🎙️ OratoriaPro — Cronómetro, Atril de Ensayos y Asistente con IA

Plataforma web Full-Stack construida con **TypeScript**, **React 19**, **Express**, **Firebase** y **Google Gemini AI** para el entrenamiento, cronometraje y autoevaluación de presentaciones y discursos de oratoria.

---

## 🏗️ Arquitectura del Sistema

```mermaid
flowchart LR
    UI["Frontend (React 19 + TypeScript + Tailwind 4 + PWA)"] --> DOCX["Importador .docx (Mammoth) & Grabador de Voz"]
    UI --> API["Servidor Express (server.ts)"]
    API --> GEMINI["Google Gemini API (@google/genai)"]
    UI --> FB["Firebase (Auth + Firestore)"]
```

---

## 🚀 Características Principales

- **Cronómetro Inteligente con Alertas:** Control preciso de cuenta regresiva y alertas visuales/sonoras diseñadas para ensayos de oratoria.
- **Modo Atril Profesional:** Vista enfocada para lectura fluida de discursos y guiones en vivo, con importación de documentos `.docx` mediante **Mammoth**.
- **Grabación y Autoevaluación de Voz:** Captura de audio integrada directamente en el navegador para revisar ritmo, claridad y duración del discurso.
- **Integración Server-Side con Google Gemini AI (`@google/genai`):** Procesamiento seguro en el servidor Express para análisis, retroalimentación y asistencia sobre discursos.
- **Sincronización en la Nube y Soporte PWA:** Persistencia con **Firebase / Firestore** y configuración progresiva con **`vite-plugin-pwa`**.

---

## 🛠️ Stack Tecnológico

| Capa | Tecnologías |
| :--- | :--- |
| **Frontend** | React 19, TypeScript, Tailwind CSS 4, Vite 8, Motion, Lucide Icons |
| **Backend** | Node.js, Express, `tsx`, `dotenv` |
| **IA & Documentos** | Google Gemini API (`@google/genai`), Mammoth (`.docx`) |
| **Cloud & PWA** | Firebase (Firestore / Auth), `vite-plugin-pwa` |

---

## 📁 Estructura del Proyecto

```text
Oratoria/
├── src/                      # Aplicación frontend en React 19 + TypeScript
├── public/                   # Recursos estáticos e iconos PWA
├── scripts/                  # Scripts auxiliares del proyecto
├── server.ts                 # Servidor Express + integración Vite y Gemini API
├── firestore.rules           # Reglas de seguridad de Cloud Firestore
├── firebase-blueprint.json   # Definición de arquitectura Firebase
├── .env.example              # Plantilla de variables de entorno (GEMINI_API_KEY, APP_URL)
├── vite.config.ts            # Configuración de Vite y PWA
└── package.json
```

---

## ⚙️ Instalación y Ejecución

1. Clona el repositorio e instala las dependencias:
   ```bash
   git clone https://github.com/sdbernalg004-netizen/Oratoria.git
   cd Oratoria
   npm install
   ```
2. Crea un archivo `.env` a partir de `.env.example` y agrega tu clave de API:
   ```env
   GEMINI_API_KEY="tu_api_key_de_gemini"
   APP_URL="http://localhost:3000"
   ```
3. Inicia el entorno de desarrollo Full-Stack:
   ```bash
   npm run dev
   ```
4. Para generar la compilación de producción y verificar tipos:
   ```bash
   npm run lint
   npm run build
   ```

---

## 👤 Autor

**Ing. Sergio David Bernal González**  
Portafolio y CV: [sdbernalg004-netizen.github.io](https://sdbernalg004-netizen.github.io/) · GitHub: [@sdbernalg004-netizen](https://github.com/sdbernalg004-netizen)
