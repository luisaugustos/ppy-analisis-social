# Programación avanzada en Python aplicada al análisis social

Materiales de la asignatura optativa del Máster en Ciencia de Datos aplicada a las Ciencias Sociales (Universidad de Granada y Universidad de Salamanca), curso 2026-27. Once sesiones síncronas de dos horas, en línea por Google Meet; ver [CALENDARIO.md](CALENDARIO.md).

Libro de la asignatura: **[TeachBook Python](http://zendron.rec.usal.es/master-python/es/intro.html)**

## Asignatura

 Uso del python avanzado para leer un CSV, consultar una API, unir tablas, dibujar y explorar. 

Como caso de estudio se usa el **acceso a la vivienda**: hipotecas por provincia (INE), euríbor (Banco de España), población y renta.



## Contenido

| Carpeta | Qué hay |
| --- | --- |
| [`sesiones/`](sesiones/) | Una carpeta por sesión con el notebook de teoría y el notebook de práctica (ejercicios con `# TODO`) |
| [`datos/`](datos/) | Ficheros de datos de las sesiones; [datos/ORIGEN.md](datos/ORIGEN.md) dice cuáles son reales y cuáles simulados, y [datos/README.md](datos/README.md) qué datos descarga cada estudiante |

Las sesiones se publican a medida que avanza el curso. Las diapositivas, los enunciados de los entregables, las preguntas de debate y la guía del proyecto se comparten por el campus virtual.

## Cómo trabajar

**En Google Colab.** Abre el notebook en Colab cambiando el principio de su dirección en GitHub por `https://colab.research.google.com/github/`. Por ejemplo, la teoría de la sesión 1:

<https://colab.research.google.com/github/luisaugustos/ppy-analisis-social/blob/main/sesiones/s01_presentacion_y_repaso/s01_teoria.ipynb>

Después ejecuta la primera celda de código, que descarga esta carpeta con los datos.

**En local, con `uv`.**

```bash
git clone https://github.com/luisaugustos/ppy-analisis-social.git
cd ppy-analisis-social
uv sync
uv run jupyter lab
```

## Evaluación

| Sistema | Peso | Qué es |
| --- | --- | --- |
| SE1 · Problemas | 30 % | Tres entregables con informe breve |
| SE4 · Debates virtuales | 20 % | Un debate en el foro tras cada bloque |
| SE10 · Proyecto final | 50 % | Se propone en la sesión 7 y se defiende en la 11 |
