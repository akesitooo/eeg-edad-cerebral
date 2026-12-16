# ¿Puede un reloj saber qué tan viejo está tu cerebro?

**Equipo Dinamita** · Alejandro Quintana · Eatan Onifed Gómez Velázquez · Luis Eduardo Moreno Lazcano
Samsung Innovation Campus 2026 · Grupo 5 Puebla · Presentación: 21 de enero de 2027

## La idea
Un estudio de sueño en hospital mide el cerebro (EEG), pero nadie duerme con electrodos en casa.
Un reloj inteligente sí mide pulso y oxígeno todas las noches. Queremos saber si, usando el EEG
como referencia, un modelo puede estimar la "edad del cerebro" solo con señales tipo reloj.

| Problema | Pregunta |
| --- | --- |
| Regresión | ¿Cuántos años "tiene" el cerebro? |
| Clasificación | ¿El cerebro está más viejo de lo esperado? (alternativa: ¿hay apnea?) |
| Agrupamiento | ¿Qué perfiles de sueño existen? |

## Datos
- **Principal:** [PhysioNet/CinC Challenge 2018](https://physionet.org/content/challenge-2018/1.0.0/), 994 pacientes de entrenamiento con EEG, ECG y oxígeno.
- **Validación:** [Sleep-EDF Expanded](https://physionet.org/content/sleep-edfx/1.0.0/), personas sanas de 25 a 101 años.

Los datos **no** se suben al repositorio. Cada notebook los descarga en Colab.

## Estructura
```
notebooks/    notebooks de Colab, numerados en el orden en que se corren
src/          código que se reutiliza entre notebooks
resultados/   tablas (.csv) y gráficas (.png) pequeñas
reporte/      reporte final (GitHub Pages)
```

## Cómo trabajar
1. Abrir un notebook en Colab: en Colab, **Archivo → Abrir notebook → GitHub**, y elegir este repositorio.
2. Al terminar, guardar los cambios: **Archivo → Guardar una copia en GitHub**, con un mensaje que diga qué cambiaste.
3. No subir datos pesados ni contraseñas.
4. Antes de trabajar en un notebook, avisar en el chat del equipo para no editar el mismo archivo al mismo tiempo.

## Avance
- [x] Verificar el dataset (`notebooks/01_verificacion_dataset.ipynb`): 140 controles sin apnea, el proyecto es viable. Ver `resultados/`.
- [ ] Extraer características (EEG, pulso y oxígeno) de ~290 personas
- [ ] Modelo de edad cerebral (regresión)
- [ ] Clasificación
- [ ] Agrupamiento
- [ ] Reporte en GitHub Pages y presentación

## Roles
| Rol | Responsable |
| --- | --- |
| Datos y señales (+ agrupamiento) | _por definir_ |
| Modelos y validación (+ regresión) | _por definir_ |
| Investigación y comunicación (+ clasificación) | _por definir_ |
