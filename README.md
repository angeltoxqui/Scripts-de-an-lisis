# Scripts de análisis de la estación de monitoreo urboambiental

Universidad del Valle, Seccional Cartago. Trabajo de grado de Ingeniería Electrónica 

Estos scripts leen los CSV diarios que genera el [código de adquisición](https://github.com/angeltoxqui/C-digo-de-adquisici-n-V1) y calculan los indicadores que se reportan en el trabajo de grado. Solo usan la librería estándar de Python.

## Scripts

- `desempeno_red_modbus.py`: cuenta ciclos y lecturas, calcula la tasa de éxito por lectura, por ciclo y por esclavo Modbus, el tiempo de ciclo y las interrupciones de más de 5 minutos. También detecta los desbordes 0x7FFF del sensor de ruido.
- `sesiones_y_fallos.py`: separa el registro en sesiones de operación y muestra en qué momento ocurrieron los fallos de lectura.
- `perfil_ambiental.py`: resume cada archivo diario (medias, mínimos y máximos de cada variable) e integra la irradiancia para obtener la energía solar del día.

Los scripts aceptan fechas con o sin segundos, porque algunos archivos se abrieron en una hoja de cálculo y perdieron los segundos. Esos archivos cuentan para las tasas de fallo, pero no para el cálculo del tiempo de ciclo.

## Uso

Cambiar la variable `CARPETA` de cada script por la carpeta donde estén los CSV y ejecutar:

```
python3 desempeno_red_modbus.py
python3 sesiones_y_fallos.py
python3 perfil_ambiental.py
```
