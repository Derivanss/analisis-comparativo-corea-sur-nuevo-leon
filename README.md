# Lo que no vemos en el aire de Monterrey

Análisis del consumo energético y las emisiones de CO₂ de una planta siderúrgica como referencia para generar conciencia sobre la contaminación atmosférica en el Área Metropolitana de Monterrey.

> Proyecto desarrollado en el curso de **Samsung Innovation Campus 2026** (Python, análisis de datos).

---

## Tabla de contenido

1. [Contexto](#contexto)
2. [Planteamiento del problema](#planteamiento-del-problema)
3. [Objetivos](#objetivos)
4. [Datos](#datos)
5. [Metodología](#metodología)
6. [Estructura del repositorio](#estructura-del-repositorio)
7. [Instalación y uso](#instalación-y-uso)
8. [Resultados](#resultados)
9. [Alcances y limitaciones](#alcances-y-limitaciones)
10. [Equipo](#equipo)
11. [Referencias y licencia](#referencias-y-licencia)

---

## Contexto

El Área Metropolitana de Monterrey concentra una importante actividad industrial, un parque vehicular numeroso y una población de varios millones de habitantes. La calidad del aire en la zona es un tema de interés público, y la industria, junto con la generación de energía, es uno de los sectores que contribuyen a las emisiones.

Sin embargo, la información detallada sobre cómo consumen energía y qué emisiones generan las instalaciones industriales locales no suele estar disponible de forma abierta. Este proyecto parte de una premisa sencilla: **lo que no se mide ni se entiende, difícilmente se exige.**

## Planteamiento del problema

No se cuenta con datos de consumo energético y emisiones a nivel de planta para la industria del Área Metropolitana de Monterrey. Por ello, el proyecto utiliza un conjunto de datos público de una planta siderúrgica de Corea del Sur real como caso de referencia, con el fin de:

- Ilustrar qué tipo de patrones podrían identificarse si existiera información comparable en el contexto local.
- Establecer una comparación proporcional, de orden de magnitud, con los valores disponibles para Nuevo León.
- Sensibilizar a la población y a los tomadores de decisiones sobre la importancia de contar con datos abiertos.

## Objetivos

### Objetivo general

Analizar el consumo de energía eléctrica y las emisiones de CO₂ asociadas de una planta siderúrgica, y contrastar de forma proporcional sus resultados con el contexto del Área Metropolitana de Nuevo León, para generar conciencia sobre la relación entre infraestructura industrial, energía y contaminación.

### Objetivos específicos

- Explorar y depurar el conjunto de datos de la planta siderúrgica.
- Identificar patrones de consumo por mes, por hora y por tipo de día (entre semana y fin de semana).
- Estimar la relación entre el consumo de energía y las emisiones de CO₂ asociadas.
- Recopilar valores de referencia del Área Metropolitana de Monterrey (consumo industrial y calidad del aire).
- Comunicar los hallazgos de manera clara para un público especializado y no especializado.

## Datos

### Conjunto de datos principal

**Steel Industry Energy Consumption**, publicado en el *UCI Machine Learning Repository*. Corresponde a la planta DAEWOO Steel, ubicada en Gwangyang, Corea del Sur.

| Característica | Descripción |
|---|---|
| Registros | 35,040 |
| Periodo | 1 de enero al 31 de diciembre de 2018 |
| Frecuencia | Lecturas cada 15 minutos |
| Valores faltantes | Ninguno |
| Licencia | CC BY 4.0 |

### Variables

| Variable | Descripción |
|---|---|
| `date` | Fecha y hora de la lectura (formato `dd/mm/aaaa hh:mm`) |
| `Usage_kWh` | Consumo de energía eléctrica, en kWh |
| `Lagging_Current_Reactive.Power_kVarh` | Potencia reactiva en retraso, en kVarh |
| `Leading_Current_Reactive_Power_kVarh` | Potencia reactiva en adelanto, en kVarh |
| `CO2(tCO2)` | Emisiones de CO₂ asociadas, en toneladas (tCO₂) |
| `Lagging_Current_Power_Factor` | Factor de potencia en retraso, en % |
| `Leading_Current_Power_Factor` | Factor de potencia en adelanto, en % |
| `NSM` | Número de segundos transcurridos desde la medianoche |
| `WeekStatus` | Tipo de día: entre semana (`Weekday`) o fin de semana (`Weekend`) |
| `Day_of_week` | Día de la semana |
| `Load_Type` | Tipo de carga: ligera, media o máxima (`Light_Load`, `Medium_Load`, `Maximum_Load`) |

### Datos de referencia para el contexto local

Los siguientes datos se incorporan para la comparación con el Área Metropolitana de Monterrey:

| Fuente | Uso previsto | Estado |
|---|---|---|
| Programa estatal de calidad del aire de Nuevo León | Contribución estimada de sectores (generación eléctrica, metalurgia) a PM10 y PM2.5 | `[Por confirmar en el documento original]` |
| Consumo industrial eléctrico en el Área Metropolitana | Escalamiento proporcional | `[Fuente por definir]` |
| Sensores PurpleAir (exteriores) | Concentración de PM2.5 en distintas zonas | `[Sensores y periodo por definir]` |
| Sistema Integral de Monitoreo Ambiental (SIMA) de Nuevo León | Contraste con estaciones oficiales | `[Por definir]` |
| Organización Mundial de la Salud (OMS) | Valor guía de PM2.5: 15 µg/m³ (promedio de 24 horas) | Referencia |

## Metodología

1. **Carga y revisión de datos.** Verificación de tipos, valores faltantes, rangos y consistencia de las variables.
2. **Preparación.** Conversión de la fecha, creación de variables derivadas (mes, hora) y revisión de la resolución del CO₂.
3. **Análisis exploratorio.** Se plantean tres preguntas:
   - ¿En qué meses consume más energía la planta?
   - ¿Cómo varía el consumo promedio por hora entre semana y en fin de semana?
   - ¿Qué relación existe entre el consumo de energía y las emisiones de CO₂?
4. **Estimación de proporciones.** Cálculo de la relación entre emisiones y energía consumida a partir de los totales de la planta.
5. **Comparación con el contexto local.** Aplicación de la proporción obtenida a valores de referencia de Nuevo León, presentada como una estimación de orden de magnitud con supuestos explícitos.
6. **Contraste con la calidad del aire.** Comparación de PM2.5 observadas en Monterrey con el valor guía de la OMS.
7. **Comunicación.** Elaboración de una presentación dirigida a un público mixto, con lenguaje accesible y notas técnicas para especialistas.

## Estructura del repositorio

> Estructura propuesta. Ajustar conforme se agreguen archivos.

```
.
├── data/
│   ├── raw/                # Datos originales (Steel_industry_data.csv)
│   └── processed/          # Datos depurados
├── notebooks/              # Análisis exploratorio y modelado
├── src/                    # Funciones y scripts reutilizables
├── figures/                # Gráficas generadas
├── presentation/           # Material de la presentación
├── requirements.txt
└── README.md
```

## Instalación y uso

### Requisitos

- Python 3.9 o superior
- `pandas`, `numpy`, `matplotlib`, `seaborn`, `jupyter`

### Pasos

```bash
# 1. Clonar el repositorio
git clone <URL-DEL-REPOSITORIO>
cd <NOMBRE-DEL-REPOSITORIO>

# 2. Crear y activar un entorno virtual
python -m venv .venv
source .venv/bin/activate        # En Windows: .venv\Scripts\activate

# 3. Instalar dependencias
pip install -r requirements.txt

# 4. Abrir los cuadernos de análisis
jupyter notebook
```

Los datos originales deben colocarse en `data/raw/Steel_industry_data.csv`. El archivo puede descargarse del *UCI Machine Learning Repository*.

## Resultados

> Sección pendiente. Se completará al finalizar el análisis.

- Consumo mensual de energía: `[hallazgo + cifra]`
- Perfil horario, entre semana y fin de semana: `[hallazgo + cifra]`
- Relación entre consumo y CO₂: `[hallazgo + cifra]`
- Comparación proporcional con Nuevo León: `[por definir]`
- PM2.5 en Monterrey frente al valor guía de la OMS: `[por definir]`

## Alcances y limitaciones

Con el fin de interpretar los resultados de forma responsable, se establecen las siguientes consideraciones:

- **Origen de los datos.** El conjunto de datos corresponde a una sola planta en Corea del Sur durante un año. No representa a las siderúrgicas de Monterrey ni a la industria en general.
- **Naturaleza del CO₂.** La variable `CO2(tCO2)` expresa toneladas emitidas, no una concentración en el aire. Su relación con el consumo eléctrico es muy estrecha (correlación cercana a 1), lo que sugiere que fue calculada a partir del consumo. Debe interpretarse como una huella asociada a la energía y no como un resultado independiente.
- **Resolución del CO₂.** Los valores están redondeados a dos decimales, por lo que una proporción importante de las lecturas de bajo consumo aparece con valor cero. Se recomienda trabajar con totales agregados y no con lecturas individuales.
- **CO₂ y partículas.** El CO₂ es un gas de efecto invernadero y las PM2.5 son partículas que afectan la salud al inhalarse. Ambos se relacionan con la quema de combustibles, pero no son equivalentes ni intercambiables.
- **Comparación proporcional.** El escalamiento hacia Monterrey es una estimación de orden de magnitud con fines ilustrativos. No permite atribuir emisiones a fuentes específicas.
- **Sensores de bajo costo.** Los sensores PurpleAir indican cuánta contaminación hay en un punto, no quién la emitió, y pueden presentar desviaciones respecto a estaciones oficiales.

## Equipo

| Nombre | Rol |
|---|---|
| `Sebastián Hernández Rodríguez` | `Miembro` |
| `Derian Villarreal Salinas` | `Miembro` |
| `Jose Julio Galán Garzafox` | `Miembro` |

**Curso:** `[Nombre del curso]` · **Institución:** `[Institución]` · **Periodo:** `[Periodo]`

## Referencias y licencia

- Sathishkumar, V. E., Shin, C., y Cho, Y. (2021). *Steel Industry Energy Consumption* **https://archive.ics.uci.edu/dataset/851/steel+industry+energy+consumption**. UCI Machine Learning Repository. Licencia CC BY 4.0.
- Organización Mundial de la Salud. *Guías de calidad del aire de la OMS* (valor guía de PM2.5 en 24 horas: 15 µg/m³).
- Gobierno del Estado de Nuevo León. *Programa estatal de calidad del aire*. **https://nl.gob.mx/es**.
- Sistema Integral de Monitoreo Ambiental de Nuevo León (SIMA). **https://aire.nl.gob.mx/**.
