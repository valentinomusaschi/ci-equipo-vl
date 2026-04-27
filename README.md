# ci-equipo-vl
Automatización de CI con GitHub Actions en un Proyecto Multilenguaje
# Proyecto CI/CD - Equipo VL

##  Integrantes
- Valentino
- Lucio

##  Lenguaje elegido
Python

##  Descripción del proyecto
Este proyecto consiste en una aplicación simple en Python que implementa funciones matemáticas básicas:
- Suma
- Resta
- Multiplicación

Se implementó integración continua utilizando GitHub Actions para automatizar pruebas en cada push y pull request.

##  Workflow de GitHub Actions
El workflow configurado realiza las siguientes tareas:

1. Se ejecuta en cada `push` y `pull request`
2. Instala Python
3. Instala dependencias (`pytest`)
4. Ejecuta pruebas automáticas

Archivo del workflow:
.github/workflows/ci.yml


##  Pruebas
Se utilizan tests con `pytest` para validar el correcto funcionamiento de las funciones.

##  Cómo ejecutar el proyecto

1. Clonar el repositorio:
```bash
git clone https://github.com/valentinomusaschi/ci-equipo-vl.git

2. instalar dependencias 
``` bash 
pip install -r requirements.txt

3. ejecutar programa 
`` bash
python app.py

4.ejecutar test
`` bash
pytest   
