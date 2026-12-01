# Guía Rápida para Desarrolladores — Coffee Hacienda POS

Referencia rápida de comandos y flujo de trabajo diario para el equipo de desarrollo de **Coffee Hacienda POS**. Para consultar la arquitectura completa y la configuración inicial del sistema, revisa [README.md](README.md).

---

## 1. Clonar y Sincronizar el Repositorio (Git)

### Clonar el repositorio

Ubícate en la carpeta donde deseas alojar el proyecto y ejecuta:

```bash
git clone https://github.com/BrithanyHerrera/CoffeeHacienda.git
cd CoffeeHacienda
```

### Flujo de trabajo diario

Antes de comenzar a trabajar, sincroniza tu rama local con los últimos cambios del repositorio remoto:

```bash
git pull
```

Para revisar el estado de tus archivos, preparar cambios y subirlos al repositorio:

```bash
git status
git add .
git commit -m "tipo: descripción corta e imperativa"
git pull
git push
```

### Convención de commits

Todo mensaje de commit debe seguir el estándar **Conventional Commits** documentado en [docs/desarrollo/GUIA_COMMITS.md](docs/desarrollo/GUIA_COMMITS.md). Algunos prefijos principales:

- `feat:` nueva funcionalidad.
- `fix:` corrección de un error o vulnerabilidad.
- `refactor:` reestructuración de código sin cambiar su comportamiento.
- `docs:` cambios en documentación.
- `test:` incorporación o ajuste de pruebas.
- `chore:` mantenimiento, dependencias o scripts.

Ejemplo:

```bash
git commit -m "fix: validar stock disponible antes de confirmar venta"
```

---

## 2. Entorno Virtual y Dependencias (`.venv`)

El proyecto utiliza **Python 3.12** con el gestor estándar `venv` (directorio `.venv`).

### Opción A: Instalación automática (recomendada)

Ejecuta `instalar_dependencias.bat` desde la raíz del proyecto (doble clic o desde consola). El script crea el entorno virtual `.venv`, actualiza `pip`, instala las dependencias de `requirements.txt` y `requirements-dev.txt`, y genera `bd.env` desde `bd.env.example` si aún no existe.

### Opción B: Instalación manual por consola

```powershell
# 1. Crear el entorno virtual
py -3.12 -m venv .venv

# 2. Activar el entorno virtual (PowerShell / CMD en Windows)
.\.venv\Scripts\activate

# 3. Instalar dependencias
pip install -r requirements.txt
pip install -r requirements-dev.txt
```

> **Nota:** Para instalar únicamente las dependencias de desarrollo (que ya incluyen `-r requirements.txt`), basta con ejecutar `pip install -r requirements-dev.txt`.

### Dependencias principales del proyecto

- **Producción (`requirements.txt`):** `Flask`, `PyMySQL`, `python-dotenv`, `DBUtils`, `Flask-Mail`, `Werkzeug`, `Flask-WTF`, `Flask-Limiter`, `redis`, `waitress`.
- **Desarrollo y pruebas (`requirements-dev.txt`):** `pytest`, `pytest-cov`, `ruff`, `python-docx`.

---

## 3. Ejecución de Pruebas y Calidad

Antes de subir cambios al repositorio, verifica que la suite de pruebas y el análisis estático pasen sin errores:

```powershell
# Ejecución rápida de pruebas
.venv\Scripts\python.exe -m pytest -q

# Pruebas unitarias con cobertura (excluyendo pruebas de integración)
.venv\Scripts\python.exe -m pytest -m "not integration" --cov

# Verificación de estilo y sintaxis con Ruff
.venv\Scripts\python.exe -m ruff check .
```

También puedes ejecutar `ejecutar_pruebas.bat` para correr la suite completa con salida detallada desde Windows.

---

## 4. Niveles de Registro (Logging)

Referencia estándar de los niveles de registro en consola y logs de la aplicación:

| Nivel | Propósito |
| :--- | :--- |
| `DEBUG` | Detalles técnicos de bajo nivel útiles durante la depuración. |
| `INFO` | Confirmación de operaciones normales y flujo general de la aplicación. |
| `WARNING` | Situaciones inesperadas o advertencias que podrían requerir atención futura. |
| `ERROR` | Fallos que impiden completar una operación específica, sin detener el servidor. |
| `CRITICAL` | Errores graves que comprometen la estabilidad y pueden detener la aplicación. |
