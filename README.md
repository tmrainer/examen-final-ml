# Examen Final — Machine Learning

Análisis de sentimiento (IMDB) y clasificación de imágenes (Fashion MNIST) usando scikit-learn con representaciones TF-IDF y PCA + Random Forest.

## Requisitos previos

- Python 3.10+ (probado en 3.14)
- VSCode con extensión [Jupyter](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter)
- **TensorFlow no requerido** — se usa Keras con backend PyTorch

## Configuración del entorno

### 1. Crear y activar el entorno virtual

```bash
python -m venv .venv

# Linux / macOS
source .venv/bin/activate

# Windows
.venv\Scripts\activate
```

### 2. Instalar dependencias

```bash
pip install -r requirements.txt
```

### 3. Registrar el kernel de Jupyter con backend PyTorch

```bash
python -m ipykernel install --user --name ml-examen --display-name "Python Torch"
```

Luego agregar la variable de entorno al kernel. Editar el archivo generado:

- **Linux/macOS:** `~/.local/share/jupyter/kernels/ml-examen/kernel.json`
- **Windows:** `%APPDATA%\jupyter\kernels\ml-examen\kernel.json`

Agregar el campo `"env"` dentro del JSON:

```json
{
  "argv": ["..."],
  "display_name": "Python Torch",
  "language": "python",
  "env": {
    "KERAS_BACKEND": "torch"
  }
}
```
