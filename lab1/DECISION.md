# Lab 1 · Decisión

## 1. Tabla de resultados
| Configuración | Aciertos | Inválidas | Tokens | Segundos | Costo estimado (USD) |
|---|---|---|---|---|---|
| cascada-armada | 20/20 | 0 | 16300 | 84.4 | 0.0 |
| nube-chico | 20/20 | 0 | 14038 | 54.9 | 0.0 |
| nube-grande | 20/20 | 0 | 5809 | 82.7 | 0.0 |


## 2. Gráfico
![Aciertos contra gasto](resultados/grafico.svg)

## 3. Casos importantes
- Reclamo R__: No se observaron diferencias de clasificación relevantes entre las configuraciones analizadas. Todas lograron la categoría esperada.
- Reclamo R__: No se encontraron casos de respuesta incorrecta con alta confianza en el conjunto evaluado.

## 4. Regla de ruteo de modelos
Tarea	Modelo o configuración	Por qué se elige	Riesgo y privacidad	Cuándo escalar
Clasificación automática de reclamos	nube-grande	Obtuvo 20/20 aciertos con el menor consumo de tokens (5.809)	Revisar que no se expongan datos sensibles innecesarios al proveedor externo	Cuando la confianza sea baja o la clasificación sea ambigua
Casos ambiguos o de baja confianza	cascada	Permite una segunda evaluación cuando el primer modelo no es concluyente	Mayor consumo de recursos y envío adicional de información	Cuando el resultado inicial no sea suficiente para tomar una decisión
Pruebas y validaciones rápidas	nube-chico	Puede utilizarse para experimentación y comparación de resultados	Menor eficiencia en este conjunto de datos	Cuando se requiera comparar comportamientos entre modelos

## 5. Lo que el chequeo no verifica