# Steganography Web App
🔍 Hide messages or images inside other images using **LSb (Least Significant Bit) steganography** with a simple Flask-based web interface.

---
## 📂 Folder Structure
<custom-element data-json="%7B%22type%22%3A%22table-metadata%22%2C%22attributes%22%3A%7B%22title%22%3A%22Folder%20Structure%22%7D%7D" />

| Path                | Description                                                                 |
|---------------------|-----------------------------------------------------------------------------|
| `static/`           | Stores sample images, encoded/decoded results, and background assets.       |
| `templates/`        | HTML templates for the web interface (home, embed, extract, results, etc.).|
| `app.py`            | Main Flask application logic.                                               |
| `requirements.txt`  | Python dependencies.                                                        |
| `README.md`         | Project documentation (this file).                                          |

---
## 🎯 Key Features
- **Embed Text/Image**: Hide secret messages or images inside a cover image.
- **Extract Data**: Retrieve hidden content from steganographic images.
- **User-Friendly UI**: Web interface built with Flask and HTML templates.
- **Support for Multiple Formats**: Works with `.png`, `.jpg`, and `.jpeg` images.

---
## 📸 Screenshots
### Home Page
![WhatsApp Image 2025-09-22 at 22 05 51_c7a5c2bb](https://github.com/user-attachments/assets/76bada49-1bf6-4c06-840b-55fecc92719f)

![WhatsApp Image 2025-09-22 at 22 05 51_02dfbe03](https://github.com/user-attachments/assets/5ca19cb7-0d7a-48da-9804-775f5f8fb3c3)

![WhatsApp Image 2025-09-22 at 22 05 52_f7bb67e4](https://github.com/user-attachments/assets/d7a04c4d-d4cf-49cc-b3cb-8293be0f9e75)

![WhatsApp Image 2025-09-22 at 22 05 52_040a412d](https://github.com/user-attachments/assets/2dde1ffa-81a3-4b76-9ea7-2b6d499e8317)

![WhatsApp Image 2025-09-22 at 22 05 53_61a0f756](https://github.com/user-attachments/assets/b8482ef3-246a-411f-9d5d-715864832130)

![WhatsApp Image 2025-09-22 at 22 05 54_9b87d72e](https://github.com/user-attachments/assets/e81d97e1-99e5-46e6-809e-a81ee2834cb2)

### Embed Process
![Embed Demo](static/encoded_image.png) *(Show the upload + result from `embed.html` → `encode_result.html`)*

### Extract Process
![Extract Demo](static/extracted_image.png) *(Show the extraction result from `extract.html` → `decode_result.html`)*

---
## ⚡ Quick Demo
1. **Embed a Message**:
   - Upload a cover image (e.g., `fransis.jpeg`).
   - Enter a secret message or upload a hidden image.
   - Download the encoded image (saved to `static/encoded_image.png`).

2. **Extract Hidden Data**:
   - Upload the encoded image.
   - View the hidden message or image in `decode_result.html`.

---
## 🛠 Installation
### Prerequisites
- Python 3.8+
- pip (Python package manager)

### Steps
1. Clone the repo:
   ```bash
   git clone https://github.com/Poojitha-Rangisetti/Steganography.git
   cd stegno-image-main

