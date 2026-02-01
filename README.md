# PurePix Web & SEO Layer

<div align="center">
  <img src="favicon.png" width="100" alt="PurePix Logo">
  <h1>PurePix Web</h1>
  <p>
    <strong>High-Performance SEO Landing & Presentation Layer for PurePix</strong>
  </p>
  <p>
    <a href="https://purepix.com.tr">Live Site</a> | <a href="#-architecture">Architecture</a> | <a href="#-core-backend">Core Backend</a>
  </p>
</div>

## 📖 Introduction
**PurePix Web** serves as the public-facing entry point for the PurePix ecosystem. While the core AI processing power resides in a separate microservice (`mb` project), this project is dedicated to **User Experience (UX)**, **Search Engine Optimization (SEO)**, and **Performance**.

It acts as a lightweight, high-speed shell that seamlessly embeds the heavy-lifting core application, ensuring instant load times and optimal search engine ranking while providing users with powerful AI tools.

## 📸 Screenshots & Features

### 🏠 Main Interface
The modern, dark-themed landing page designed to capture user interest immediately.
![Main Page](mainpage.jpg)

### 📉 Smart Image Compression
Advanced compression interface allowing users to reduce file size up to 80% without visible quality loss.
![Compression Tool](compresspage.jpg)

### ✂️ AI Background Removal
One-click background removal tool that instantly creates transparent PNGs.
![Background Remover](reamovepage.jpg)

## 🏗️ Architecture: Why Two Projects?
You might notice two distinct repositories/folders for PurePix: `purepix-web` (this project) and `mb` (Core App). Here is why they are separated:

| Feature | **PurePix Web** (This Project) | **PurePix Core** (`mb`) |
| :--- | :--- | :--- |
| **Role** | Presentation & SEO Layer | Logic & Processing Engine |
| **Tech Stack** | HTML5, CSS3, JSON-LD | Next.js 14, Python FastAPI, Docker |
| **Focus** | Speed, Indexing, Marketing | Image Processing, AI Models, State |
| **Deployment** | Static Hosting (CDN) | Cloud Container (Hugging Face Spaces) |

### The "Bridge" Strategy
This architecture allows us to:
1.  **Maximize SEO**: Static HTML files are crawled more effectively than dynamic JS-heavy apps.
2.  **Separate Concerns**: The marketing site remains fast and lightweight, independent of the heavy AI libraries needed for processing.
3.  **Seamless Integration**: The core app is embedded via a responsive, borderless `iframe` (with fallback support), making it feel like a single unified application to the end user.

## 🚀 Technologies Used
- **HTML5 & Semantic Markup**: For maximum accessibility and structure.
- **Advanced SEO**: Open Graph tags, Dublin Core, and JSON-LD Structured Data for rich snippets.
- **Vanilla CSS3**: Highly optimized styling without framework overhead for slightly faster paint times on the landing layer.
- **Responsive Design**: Mobile-first approach ensuring perfect display on all devices.

## 🔗 Related Projects
- **[PurePix Core (mb)](../mb)**: The full-stack application powering the actual image processing capabilities.
