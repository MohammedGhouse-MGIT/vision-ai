# Stillpoint Vision 🌿

> **Look a little closer.** A calm, thoughtful mobile space for exploring the world through vision AI.

Stillpoint pairs a peaceful sage-and-cream interface with a simple image-understanding flow. Choose a photo or capture a moment, then explore a gentle observation and save what you want to remember.

> **Project status:** The interface and image selection flow are ready to run. Insight text is currently a demo; connect a vision service through a secure backend to generate image-specific descriptions.

---

## ✨ What’s inside

- **A quiet home screen** with prompts to encourage curious observation
- **Photo input** from the device library or camera
- **Insight screen** with a calm, readable response layout
- **Saved moments** for returning to images that stood out
- **Expo + React Native** for a straightforward iOS and Android development workflow
- **A vision service seam** ready for a backend integration
- 
<img
  src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSp9DTPX8B9xFbCd1eQnTYqRRvB1qnUpHj2T3AFbTlw4Q&s=10"
  alt="Image preview"
  width="100%"
/>

<img
  src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS5k2gyN8cOI3rAScaObGXu0uHTeeMPdAjxWXK_94UZ1Q&s=10"
  alt="Image preview"
  width="100%"
/>

<img
  src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTeSc0MuBU9vPB1kkTlhMNh7wKy6_w2xJh55iwskQ-FMg&s=10"
  alt="Image preview"
  width="100%"
/>

## 📱 App flow

```mermaid
flowchart TD
    A([Open Stillpoint]) --> B[Home · Look a little closer]
    B --> C{Choose an image}
    C -->|Take a photo| D[Capture with camera]
    C -->|Choose from library| E[Select a photo]
    D --> F[Review image]
    E --> F
    F --> G[Ask for an observation]
    G --> H[Vision service]
    H --> I[Explore the insight]
    I --> J{Keep this moment?}
    J -->|Yes| K[Save to moments]
    J -->|Not now| L[Try another image]
    K --> M([Return to Saved])
    L --> C
```

## 🧭 Screen map

```mermaid
flowchart LR
    Home --> Explore
    Explore --> Insight
    Insight --> Saved
    Insight --> Explore
    Saved --> Insight
    Home --> Saved
```

| Screen | Purpose |
| --- | --- |
| **Home** | Start with a photo and a few gentle ideas for what to explore |
| **Explore** | Capture or select an image and begin an observation |
| **Insight** | Read a reflective description and decide whether to save it |
| **Saved** | Revisit saved moments |

## 🛠️ Built with

- [React Native](https://reactnative.dev/)
- [Expo](https://expo.dev/)
- [Expo Image Picker](https://docs.expo.dev/versions/latest/sdk/imagepicker/)
- [Feather icons](https://icons.expo.fyi/)

## 🚀 Get started

### Prerequisites

- Node.js (LTS recommended)
- npm
- Expo Go on a device, or an iOS/Android simulator

### Install and run

```bash
git clone <your-repository-url>
cd stillpoint-vision
npm install
npx expo start
```

Use the QR code with Expo Go, or press `a` for an Android emulator or `i` for an iOS simulator.

## 🧩 Project structure

```text
stillpoint-vision/
├── App.js                 # Screens, navigation state, and image selection flow
├── app.json               # Expo app settings and native permissions
├── package.json           # Dependencies and run scripts
├── services/
│   └── vision.js          # Integration seam for your vision backend
└── README.md
```

## 🔌 Vision AI integration

The current insight is a UI demo. To return real image-specific results, connect `services/vision.js` to a backend endpoint that accepts an image and returns a description.

```mermaid
sequenceDiagram
    actor Person
    participant App as Stillpoint app
    participant API as Your secure backend
    participant Model as Vision model
    Person->>App: Capture or select an image
    App->>API: Send image securely
    API->>Model: Request image description
    Model-->>API: Return structured insight
    API-->>App: Return title and description
    App-->>Person: Show the observation
```

A good response shape to start with:

```json
{
  "title": "A scene with quiet details",
  "description": "A short, clear description of the selected image."
}
```

**Keep provider API keys on the server.** Do not bundle private keys in the React Native app. Add authentication, upload limits, and privacy controls in your backend before handling real user images.

## 📦 Build for devices

After configuring your Expo account and app identifiers, you can use EAS Build:

```bash
npx eas build --platform all
```

See the [Expo EAS Build guide](https://docs.expo.dev/build/introduction/) for setup details.

## 🌱 Design direction

Stillpoint is designed to feel unhurried: soft natural colors, clear typography, and small prompts that invite attention without overwhelming the image. The interface is a starting point you can adapt to your product and model.

## 📄 License

Add a license before publishing this repository. For example, choose an open-source license that fits how you want others to use the project.
