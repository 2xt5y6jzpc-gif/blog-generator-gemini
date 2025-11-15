# blog-generator-gemini
blog-generator-gemini/ 
├── README.md
├── requirements.txt 
├── .env.example
├── .gitignore 
├── blog_generator.py 
└── images/     

# 🤖 Generador de Blogs con Google Gemini AI

Generador automático de posts de blog usando Google Gemini AI 2.0

## 🚀 Características

- Generación automática de contenido con IA
- Integración con Google Gemini API
- Formateo listo para Blogger
- Interfaz interactiva en español
- Variables de entorno seguras

## 🛠️ Tecnologías

- Python 3.11+
- Google Generative AI
- python-dotenv

## ⚡ Instalación Rápida

1. Clona el repositorio:
```bash
git clone https://github.com/tuusuario/blog-generator-gemini.git

import google.generativeai as genai
import os
from dotenv import load_dotenv
from datetime import datetime

# Cargar variables del entorno
load_dotenv()

# Configurar Gemini
genai.configure(api_key=os.getenv('GEMINI_API_KEY'))


def generate_blog_post(topic):
    """
    Genera un post completo de blog con título y contenido
    """
    model = genai.GenerativeModel('gemini-2.0-flash-001')

    # Prompt mejorado para posts de blog
    prompt = f"""Escribe un post de blog completo y bien estructurado sobre: {topic}

    Incluye:
    - Título atractivo
    - Introducción
    - Contenido desarrollado en varios párrafos
    - Conclusión
    - Lenguaje natural y engaging

    Tema: {topic}"""

    response = model.generate_content(
        prompt,
        generation_config=genai.types.GenerationConfig(
            max_output_tokens=800,  # Más largo para post completo
            temperature=0.7,  # Más creativo
        )
    )

    return response.text


def format_for_blogger(topic, content):
    """
    Formatea el contenido para pegar directamente en Blogger
    """
    current_date = datetime.now().strftime("%d/%m/%Y")

    blogger_template = f"""
TÍTULO DEL POST: {topic}

FECHA: {current_date}

CONTENIDO:

{content}

---
✨ Generado automáticamente con Gemini AI
    """
    return blogger_template


# Programa principal
if __name__ == "__main__":
    keep_writing = True

    print("🤖 GENERADOR DE POSTS PARA BLOGGER")
    print("=" * 50)

    while keep_writing:
        answer = input('\n¿Generar un post para Blogger? (Y/N): ').upper()

        if answer == 'Y':
            topic = input('Tema del post: ')
            print("\n" + "📝 Generando post completo..." + "\n")

            # Generar contenido
            blog_content = generate_blog_post(topic)

            # Formatear para Blogger
            formatted_post = format_for_blogger(topic, blog_content)

            print("✅ POST LISTO PARA BLOGGER:")
            print("=" * 60)
            print(formatted_post)
            print("=" * 60)
            print("\n📋 Copia y pega esto en tu blog!")
            print("🔗 https://www.blogger.com/blog/posts/6093746735177356201")

        else:
            keep_writing = False
            print("\n¡Hasta la próxima! 👋 Visita tu blog: https://www.blogger.com")
