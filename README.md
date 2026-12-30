# Datos de CR2 VisMet para Andes Weather

Copia automática, cada 30 minutos, de la lluvia y la temperatura por hora de unas pocas estaciones de la
precordillera y la cordillera de Santiago, tomadas de [CR2 VisMet](https://vismet.cr2.cl), para la alerta de
quebradas y la tarjeta de cordillera de Andes Weather, una aplicación Android de uso familiar, sin fines de
lucro y sin publicidad.

**Los datos no son nuestros.** Las mediciones pertenecen a la Dirección General de Aguas (DGA, Ministerio de
Obras Públicas) y a las otras instituciones que las generan; VisMet, del Centro de Ciencia del Clima y la
Resiliencia (CR2, Universidad de Chile), las redistribuye. Este repositorio no es un servicio de datos: existe
para que la app del teléfono baje un archivo pequeño en vez de consultar VisMet directamente. Ver
[Uso y atribución](#uso-y-atribución).

## Qué se publica

`data/vismet.json`: solo las últimas horas de estas estaciones (sin historial).

| Serie | Estación | Qué publica |
|---|---|---|
| `vismet_ramon_1_lluvia` | Quebrada de Ramón 1, DGA 05730061-2 (1.110 m) | lluvia última hora y 24 h |
| `vismet_ramon_emos_lluvia` | Q. de Ramón en recinto EMOS, DGA 05730008-6 (846 m) | ídem |
| `vismet_calan_lluvia` | Cerro Calán, DGA 05730012-4 (848 m) | ídem |
| `vismet_los_almendros_lluvia` | Mapocho Los Almendros, DGA 05722002-3 (966 m) | ídem |
| `vismet_farellones_lluvia`, `vismet_la_parva_lluvia`, `vismet_termas_del_plomo_lluvia` | Farellones, La Parva, Termas del Plomo (`"cordillera": true`) | ídem |
| `vismet_farellones_temp`, `vismet_la_parva_temp`, `vismet_termas_del_plomo_temp` | las mismas | temperatura (°C) |
| `vismet_laguna_negra_temp` | Laguna Negra, DGA 05703009-7 (2.780 m) | ídem |

El formato es el de `latest.json` del antiguo repositorio
[andes-dga-datos](https://github.com/blackcrow-66/andes-dga-datos) (pausado desde el 6-dic-2026, cuando
DGASAT agregó un reCAPTCHA; allí no se evade ningún CAPTCHA).

## Cómo funciona

GitHub Actions ejecuta `collector/vismet_collect.py` (`.github/workflows/vismet.yml`) y guarda `data/vismet.json`
con un commit si hubo cambios. La ejecución la pide cada 30 minutos un servicio externo (cron-job.org) por la API
de GitHub, porque el horario propio de GitHub Actions no se disparó nunca en este repositorio. Si VisMet no
responde la ejecución queda en rojo y no se publica nada nuevo.

VisMet ofrece un CSV público sin clave:

```
https://vismet.cr2.cl/api/measure/by-measure-type/<1 lluvia|2 temperatura>/by-timestamp/<hora UTC en epoch>/by-interval/<h>/sum/csv
```

- La etiqueta de hora es la hora en que **empieza** la medición; el intervalo *n* suma las etiquetas
  *t-n+1 … t*. En temperatura eso suma las horas, por eso se usa intervalo 1.
- `Confianza` es el % de la hora con datos. La hora en curso viene a medias: la "lluvia de la última hora" es
  la mayor entre ella y la hora ya cerrada.
- Se hacen 4 a 6 peticiones de ~200 KB cada 30 minutos, con pausa entre ellas y un User-Agent que identifica
  este repositorio.

Para probar en el computador:

```bash
python collector/vismet_collect.py data
```

## Uso y atribución

- **Origen:** [CR2 VisMet](https://vismet.cr2.cl) (Centro de Ciencia del Clima y la Resiliencia, Universidad de
  Chile), que redistribuye datos de la Dirección General de Aguas y de otras instituciones. Se publican sin
  modificar, salvo el cálculo de lluvia por hora.
- **Uso previsto:** alimentar una aplicación familiar sin fines de lucro. No se vende ni se ofrece como
  servicio, y no hay garantía de continuidad ni de exactitud: **no uses estos archivos para decisiones de
  seguridad**; para emergencias, SENAPRED y la DMC.
- **No es para comercializar.** Si reutilizas estos archivos, cita a CR2 y a la DGA como fuente y no los
  revendas ni los presentes como un producto propio. Los archivos de este repositorio **no tienen licencia de
  reutilización**: los derechos sobre los datos originales son de sus titulares.
- **Retiro:** si CR2, la DGA u otro titular pide retirar o limitar estos datos, se retiran de inmediato
  (abre un *issue* o escribe al autor del repositorio).
- **Trato con la fuente:** pocas peticiones, con pausa y User-Agent identificable; no se evade ningún
  CAPTCHA ni control de acceso.
