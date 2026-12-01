CLONAR REPOSITORIO A LAPTOP:

    1. Ir a la direccion en la que quieres que se encuentre el repositorio.
    2. Colocar en el cmd: git clone https://github.com/BrithanyHerrera/CoffeeHacienda.git

ANTES DE EMPEZAR A PROGRAMAR, EJECUTAR:

    1. git pull

COMANDOS PARA SUBIR CAMBIOS A GITHUB:

    1. git add .
    2. git commit -m "tipo: descripcion corta"
    3. git pull
    4. git push

COMANDO PARA CREAR EL ENTORNO VIRTUAL:

    1. py -3.12 -m venv .venv

COMANDO PARA ACTIVAR EL ENTORNO VIRTUAL:

    1. .\.venv\Scripts\activate

COMANDOS PARA INSTALAR DEPENDENCIAS:

    1. .\.venv\Scripts\activate
    2. pip install -r requirements.txt

COMANDO PARA VER COMMITS POR AUTOR:

    1. git shortlog -s -n --all

Advertencias en el cmd
DEBUG: Detalles de bajo nivel, útiles para depurar.
INFO: Información general sobre el funcionamiento de la aplicación.
WARNING: Advertencias sobre algo que podría ser problemático en el futuro.
ERROR: Errores que impiden que una operación se realice correctamente.
CRITICAL: Errores muy graves, típicamente hacen que la aplicación se detenga.

INSTALAR 

Para la BD y librerias
pip install pymysql
pip install python-dotenv
pip install flask_sqlalchemy

pip install Flask-Login
pip install Flask-Mail
