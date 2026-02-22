# 📊 DuoLogic IA - Suite de Compras y Proveedores

**DuoLogic IA** es una aplicación web full-stack desarrollada en Python y Streamlit, diseñada para automatizar, optimizar y auditar los procesos de un departamento de Compras y Administración. 

La plataforma integra el modelo **Gemini 2.5 Flash** de Google para procesar lenguaje natural, leer documentos nativos y generar informes ejecutivos en tiempo real.

## 🚀 Características Principales (Módulos)

El sistema cuenta con un acceso de seguridad corporativo y se divide en 7 módulos funcionales:

1. **🧾 Extractor Inteligente:** Convierte texto libre de presupuestos en tablas estructuradas (Markdown/CSV).
2. **🤝 Asistente de Negociación:** Redacta correos automáticos para negociar precios con proveedores ajustando el tono (cordial, firme, solicitud de descuento).
3. **⚖️ Comparador de Cotizaciones:** Cruza múltiples propuestas comerciales y destaca la mejor opción.
4. **🚨 Gestión de Reclamos:** Genera correos formales exigiendo soluciones por demoras, defectos o errores de facturación.
5. **🚚 Seguimiento de Pedidos:** Base de datos relacional (JSON) para gestionar pedidos activos, calcular días de atraso, almacenar Notas de Pedido y Facturas (PDF/Imágenes/Excel), y archivar el historial de entregados.
6. **📂 Directorio de Proveedores:** Gestión de perfiles de proveedores con historial de facturación automático (sincronizado con el módulo 5) y archivo manual de Listas de Precios.
7. **📈 Análisis Histórico de Costos:** Motor de auditoría que lee archivos nativos (`.xlsx`, `.csv`, `.pdf`) usando **Pandas** y la API de **Gemini 2.5 Flash**. Cruza listas de precios de distintas fechas, calcula la inflación promedio, detalla los productos con mayor aumento y exporta un informe formal a **Microsoft Word (.docx)** listo para la firma de gerencia.

## 🛠️ Stack Tecnológico

* **Frontend & Framework:** Streamlit
* **Inteligencia Artificial:** Google GenAI SDK (Gemini 2.5 Flash)
* **Procesamiento de Datos:** Pandas, Python (JSON nativo)
* **Generación de Documentos:** python-docx
* **Deploy:** Streamlit Community Cloud

## 🌐 Demo en Vivo

Puedes explorar la interfaz de la aplicación haciendo clic en el siguiente enlace:
👉 **[Ingresar a DuoLogic IA](https://duologic-ia-bprciyakztqwt67tpntxju.streamlit.app/)**

> **🔒 Nota de Acceso Exclusivo:** Para proteger la cuota de la API de Inteligencia Artificial y la integridad de la base de datos, el sistema se encuentra bloqueado bajo autenticación.
> 
> Si eres reclutador, líder técnico o te interesa probar las funcionalidades de la IA en vivo, **contáctame para solicitar la clave de acceso:**
> 
> 📬 **Contacto:**
> * ✉️ **Email:** agustin_rodriguez7@hotmail.com
