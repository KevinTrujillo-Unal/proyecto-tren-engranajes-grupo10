# proyecto-tren-engranajes-grupo10
# Proyecto final, Grupo 10: Tren de engranajes (velocidad y torque)
Programación de Computadores · Semestre 2026-II · Universidad Nacional de Colombia

| Integrante | Carrera | Parte del proyecto |
|---|---|---|
| Jhojan Stiven Sepúlveda Neira | Ing. Mecánica | Mecánica 2: masa, inercia y torque máximo del diente |
| Esteban David Silva Camargo | Ing. Mecánica | Mecánica 1: relación de transmisión, velocidad, potencia y torque |
| Kevin Esteban Trujillo Sánchez | Ing. Química | Química: densidad del material, lubricante y eficiencia |

**Notebook final para revisar:** `Proyecto_final_programacion_Grupo10.ipynb` 

**Repositorio de GitHub:** https://github.com/KevinTrujillo-Unal/proyecto-tren-engranajes-grupo10.

**Presentación en Canva:** https://canva.link/hln9rio2ev0zjf6
## 1. ¿QUÉ SIMULA EL PROGRAMA?
Simula una caja reductora de tres etapas de engranajes. A partir de la velocidad y la potencia de entrada, y de los dientes de cada engrane, calcula en cada etapa la relación de transmisión, la velocidad, la potencia y el torque de salida. También calcula la masa, la inercia y el torque máximo que soporta el diente de cada engrane (según el material), y la eficiencia de la caja (según el lubricante y la temperatura). Además simula el arranque: la velocidad de entrada sube paso a paso hasta su valor nominal y se muestra la velocidad de salida. Todo el tiempo el programa vigila umbrales de mínimo y máximo y genera alertas agrupadas por parte (Mecánica 1, Mecánica 2 y Química).

https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcQRBL9cwKLjFYe31HJkX_-Dvv9KMsS9wmaQz60BUfd80q5OgWQvCAz-zGSqfDQ

from IPython.display import YouTubeVideo
YouTubeVideo("i5OM6usMe_k")
## 2. ¿CÓMO EJECUTARLO?
1. Abrir `Proyecto_final_programacion_Grupo10.ipynb` en Google Colab o Jupyter.
2. Ejecutar las celdas en orden (Entorno de ejecución → Ejecutar todo). Cada función está en su propia celda y tiene una prueba justo debajo que imprime OK o ERROR. Las celdas definen funciones y no piden datos, excepto la última.
3. La última celda llama a `menu()`: escribir el número de la opción en la caja de texto que aparece. Las opciones se explican en la sección 9.
4. Solo usa Python estándar (`math` y las funciones integradas).
## 3. MODELO MATEMÁTICO
El modelo base del enunciado es la relación estática de un engranaje, velocidad_sal = velocidad_ent · dientes_ent / dientes_sal. Se extendió para que describa **cómo cambia el estado del sistema en cada paso**: la velocidad de entrada sube en rampa (arranque) y en cada paso se recalcula la velocidad de salida. Los cálculos de torque, potencia, masa e inercia no cambian entre pasos: dependen del tren y del material, no del tiempo.

### 3.1 Variables y unidades
| Variable en el código | Significado | Unidad |
|---|---|---|
| `numero_paso` | número de paso de la simulación | N/A |
| `velocidades_entrada[paso]` | velocidad de entrada en cada paso | rpm |
| `velocidades_salida[paso]` | velocidad de salida en cada paso | rpm |
| `velocidad_nominal` | velocidad nominal de entrada (dato del usuario) | rpm |
| `aumento_velocidad` | aumento de velocidad por paso | rpm |
| `velocidad_ent` / `velocidad_sal` | velocidad que entra / sale de una etapa (en el código, `velocidad`) | rpm |
| `potencia_ent` / `potencia_sal` | potencia que entra / sale de una etapa (en el código, `potencia`) | kW |
| `torque_ent` / `torque_sal` | torque que entra / sale de una etapa (en el código, `torque`) | N·m |
| `dientes_motriz` / `dientes_conducido` | dientes del engrane que mueve / del que recibe el movimiento en cada etapa | dientes |
| `relacion_transmision` | relación de transmisión de una etapa | N/A |
| `relacion_total` | relación de las tres etapas juntas | N/A |
| `eficiencia` | eficiencia de una etapa (según `lubricante` y `temperatura`) | 0 a 1 |
| `eficiencia_total` | eficiencia de toda la caja | 0 a 1 |
| `MODULO_ENGRANE` | módulo (tamaño del diente), fijo en 0.002 | m |
| `ANCHO_ENGRANE` | ancho del engrane, fijo en 0.02 | m |
| `FACTOR_FORMA_DIENTE` | factor de forma del diente, fijo en 0.3 | N/A |
| `ESFUERZO_ADMISIBLE` | esfuerzo que soporta el material: acero 200e6, bronce 100e6, nylon 40e6 | Pa |
| `densidad` | densidad del material | kg/m³ |
| `radio`, `masa`, `inercia` | radio, masa e inercia de cada engrane | m, kg, kg·m² |
| `torque_maximo` | torque máximo que soporta el diente | N·m |

### 3.2 Estado y ecuación de avance
El estado del sistema en cada paso es la velocidad de entrada. Empieza en cero y sube `aumento_velocidad` por paso sin pasar de `velocidad_nominal`:

    velocidades_entrada[0] = 0
    velocidades_entrada[paso + 1] = mín( velocidades_entrada[paso] + aumento_velocidad , velocidad_nominal )

La velocidad de salida en cada paso sale del tren de tres etapas:

    velocidades_salida[paso] = velocidades_entrada[paso] / relacion_total

### 3.3 Condición de parada
La simulación (ciclo `while`) se repite mientras `velocidades_entrada[-1] < velocidad_nominal` y `numero_paso < 1000`. Se detiene cuando ocurre lo primero de estas dos:

1. **Velocidad nominal alcanzada:** `velocidades_entrada[-1] = velocidad_nominal`.
2. **Límite de pasos:** `numero_paso = 1000` (evita un ciclo infinito si `aumento_velocidad` es muy pequeño).

### 3.4 Modelo del tren en régimen nominal
El torque de entrada de la etapa 1 sale de la potencia y la velocidad:

    torque_ent = 9550 · potencia / velocidad          (potencia en kW, velocidad en rpm)

Para cada etapa (1, 2 y 3), la salida de una etapa es la entrada de la siguiente:

    relacion_transmision = dientes_conducido / dientes_motriz
    velocidad_sal = velocidad_ent / relacion_transmision
    potencia_sal = potencia_ent · eficiencia
    torque_sal = torque_ent · relacion_transmision · eficiencia

Totales de la caja:

    relacion_total = relacion_transmision_1 · relacion_transmision_2 · relacion_transmision_3
    eficiencia_total = eficiencia ** 3

Eficiencia de una etapa (datos de tabla, no fórmula):

    eficiencia = 0.96 (lubricante = 1, sintético), 0.92 (lubricante = 2, mineral) o 0.80 (lubricante = 3, ninguno)
    si temperatura > 80 °C:  eficiencia = eficiencia − 0.05

### 3.5 Modelo de cada engrane (Mecánica 2)

    radio = MODULO_ENGRANE · dientes_conducido / 2
    masa = densidad · π · radio ** 2 · ANCHO_ENGRANE            (disco macizo)
    inercia = 1/2 · masa · radio ** 2
    torque_maximo = esfuerzo_admisible · ANCHO_ENGRANE · MODULO_ENGRANE · FACTOR_FORMA_DIENTE · radio

El torque que pasa por el diente de la etapa es `torque_sal`. Si `torque_sal > torque_maximo` hay alerta.

### 3.6 Búsqueda de dientes para una velocidad deseada (opción 10)
Se busca la pareja de dientes que, repetida en las tres etapas, da la velocidad de salida deseada:

    relacion_etapa = (velocidad_entrada / velocidad_deseada) ** (1/3)
    error = | dientes_conducido / dientes_motriz − relacion_etapa |
    velocidad_real = velocidad_entrada / (mejor_conducido / mejor_motriz) ** 3

Se prueban todas las parejas de 10 a 200 dientes y se elige la de menor `error`.

### 3.7 Comprobación con el ejemplo (opción 2 del menú)
Datos: `velocidad` = 1800 rpm, `potencia` = 5 kW, `material` = 1 (acero), `lubricante` = 3 (ninguno), `temperatura` = 90 °C, dientes 20/60, 25/50, 20/40, `aumento_velocidad` = 600 rpm.

- `relacion_transmision` = 60/20 = 3, 50/25 = 2, 40/20 = 2, por lo tanto `relacion_total` = 12.
- `eficiencia` = 0.80 − 0.05 = 0.75, por lo tanto `eficiencia_total` = 0.75³ = 0.422.
- `torque_ent` = 9550 · 5 / 1800 = 26.53 N·m, por lo tanto `torque_sal` de la etapa 1 = 26.53 · 3 · 0.75 = 59.7 N·m.
- Etapa 3: `radio` = 0.002 · 40 / 2 = 0.04 m, `torque_maximo` = 200e6 · 0.02 · 0.002 · 0.3 · 0.04 = 96 N·m. Como `torque_sal` = 134.3 N·m es mayor, hay alerta en el diente 3.
- Rampa: `velocidades_entrada` = 0, 600, 1200, 1800 y `velocidades_salida` = 0, 50, 100, 150 rpm. Se detiene en `numero_paso` = 3 porque `velocidades_entrada[-1] = velocidad_nominal`.

Estos valores coinciden con la salida real del programa (sección 9).
## 4. ECUACIONES UTILIZADAS
| Magnitud | Ecuación | Dónde se usa |
|---|---|---|
| Relación de transmisión | i = dientes del conducido / dientes del motriz | `calcular_etapa` |
| Velocidad de salida | n_sal = n_ent / i | `calcular_etapa`, `simular_arranque` |
| Potencia de salida | P_sal = P_ent · eficiencia | `calcular_etapa` |
| Torque de entrada | T_ent = 9550 · P / n (P en kW, n en rpm) | `calcular_tren` |
| Torque de salida | T_sal = T_ent · i · eficiencia | `calcular_etapa` |
| Radio del engrane | radio = módulo · dientes / 2 | `calcular_tren` |
| Masa del engrane | masa = densidad · π · radio² · ancho | `calcular_tren` |
| Inercia del engrane | I = 1/2 · masa · radio² | `calcular_inercia` |
| Torque máximo del diente | T_max = esfuerzo admisible · ancho · módulo · 0.3 · radio | `calcular_torque_maximo` |
| Eficiencia total | eficiencia total = eficiencia de la etapa elevada a la 3 | `calcular_tren` |
## 5. PROPIEDADES QUÍMICAS
Se definió la función `obtener_densidad`, que recibe el material (1 acero, 2 bronce, 3 nylon) y devuelve su densidad en kg/m³. Se usa `if`, `elif` y `else` porque la densidad no se calcula con una fórmula: es una propiedad medida, un dato de tabla. Esa densidad la usa la parte de Mecánica 2 para calcular la masa del engrane y después su inercia.

Después se definió `obtener_eficiencia`, que recibe el lubricante y la temperatura. Si el lubricante es sintético la eficiencia es 0.96; si es mineral, 0.92; y si no hay lubricante, 0.80, porque hay más fricción. Si la temperatura pasa de 80 °C se resta 0.05, porque a esa temperatura el lubricante pierde viscosidad y protege menos (aquí se usa el operador ternario).

La eficiencia total es el producto de las eficiencias de las tres etapas.
## 6. PROPIEDADES MECÁNICAS
**Parte 1 – Mecánica 1: relación de transmisión, velocidad, potencia y torque en cada etapa**
1. Relación por etapa: relación = dientes del conducido / dientes del motriz. Si es mayor que 1, reduce la velocidad y aumenta el torque.
2. Relación total: producto de las relaciones de las tres etapas.
3. Velocidad de salida = velocidad de entrada / relación; esa velocidad es la entrada de la siguiente etapa.
4. Torque de salida = torque de entrada · relación · eficiencia.
5. Potencia de salida = potencia de entrada · eficiencia (la potencia solo cambia por las pérdidas).

**Parte 2 – Mecánica 2: masa, inercia de cada engrane y torque máximo del diente**
1. La masa se calcula como la de un disco macizo: densidad · π · radio² · ancho.
2. La inercia (`calcular_inercia`) recibe la masa y el radio y aplica I = 1/2 · masa · radio².
3. El torque máximo (`calcular_torque_maximo`) recibe el material y el radio y usa el esfuerzo admisible: esfuerzo · ancho · módulo · factor de forma · radio. Si el torque que pasa por un diente supera ese valor, sale una alerta.
## 7. FUNCIONES Y UMBRALES
Cada función tiene un comentario con lo que recibe (y su tipo de dato) y lo que devuelve.

| Función | Recibe | Devuelve | Parte |
|---|---|---|---|
| `verificar` | nombre_prueba (str), valor_obtenido, valor_esperado | bool; imprime OK o ERROR | Pruebas |
| `es_numero_valido` | texto (str), mínimo (float), máximo (float) | bool | Entrada |
| `leer_numero` | mensaje (str), mínimo (float), máximo (float) | float; repite hasta que el dato sea correcto | Entrada |
| `obtener_densidad` | material (int) | densidad (float) en kg/m³ | Química |
| `obtener_eficiencia` | lubricante (int), temperatura (float) | eficiencia (float, 0 a 1) | Química |
| `calcular_inercia` | masa (float), radio (float) | inercia (float) en kg·m² | Mecánica 2 |
| `calcular_torque_maximo` | material (int), radio (float) | torque máximo (float) en N·m | Mecánica 2 |
| `calcular_etapa` | velocidad, potencia, torque, dientes_motriz, dientes_conducido, eficiencia | tupla (relación, velocidad, potencia, torque) | Mecánica 1 |
| `datos_ejemplo` | nada | dict con un sistema de ejemplo | Entrada |
| `pedir_datos` | nada (pregunta al usuario) | dict con los datos del sistema | Entrada |
| `calcular_tren` | datos_sistema (dict) | dict con listas de resultados por etapa y totales | Mecánica 1 y 2 |
| `mostrar_tren` | resultados_tren (dict) | nada; imprime las etapas | Mecánica 1 |
| `evaluar_limite` | valor_medido, mínimo, máximo (float) | str: "BAJO", "ALTO" u "OK" | Alertas |
| `revisar` | nombre_variable (str), valor_medido, mínimo, máximo | nada; imprime OK o ALERTA | Alertas |
| `listar_variables_vigiladas` | datos_sistema (dict), resultados_tren (dict) | list de tuplas (parte, nombre, valor, mínimo, máximo) | Alertas |
| `contar_alertas` | variables_vigiladas (list) | int: cuántas se salen del rango | Alertas |
| `mostrar_alertas` | variables_vigiladas (list) | int; imprime las alertas por parte | Alertas |
| `simular_arranque` | velocidad_nominal, relación_total, aumento_velocidad (float) | tupla de dos listas (velocidades de entrada y de salida) | Ciclos |
| `mostrar_tabla` | velocidades_entrada (list), velocidades_salida (list), pasos_entre_filas (int) | nada; imprime la tabla con un ciclo for | Ciclos |
| `calcular_resumen` | las dos listas y velocidad_nominal | dict con máximo, mínimo, paso de parada, valor final y motivo | Ciclos |
| `mostrar_resumen` | resumen (dict) | nada; imprime el resumen | Ciclos |
| `analizar_sistema` | datos_sistema (dict), aumento_velocidad (float) | dict con todo el análisis (conecta las funciones de cálculo) | Integración |
| `mostrar_analisis` | analisis (dict), pasos_entre_filas (int) | nada; imprime tren, tabla, resumen y alertas | Integración |
| `guardar_escenario` | escenarios_guardados (dict), nombre_escenario (str), analisis (dict) | nada; guarda en el diccionario | Escenarios |
| `comparar_escenarios` | escenarios_guardados (dict) | nada; imprime A y B lado a lado | Escenarios |
| `probar` | nada | nada; imprime OK o ERROR en 16 casos | Pruebas |
| `menu` | nada | nada; se repite hasta elegir 9 | Menú |

**Umbrales de alerta (mínimo, máximo)**

| Parte | Variable | Mínimo | Máximo |
|---|---|---|---|
| Mecánica 1 | Relación de transmisión de cada etapa | 0.2 | 8.0 |
| Mecánica 1 | Velocidad de salida (rpm) | 10 | 1000 |
| Mecánica 1 | Torque de salida (N·m) | 0 | 500 |
| Mecánica 2 | Masa de cada engrane (kg) | 0.01 | 5 |
| Mecánica 2 | Inercia de cada engrane (kg·m²) | 0 | 0.05 |
| Mecánica 2 | Torque en cada diente (N·m) | 0 | torque máximo del diente |
| Química | Temperatura del lubricante (°C) | 0 | 80 |
| Química | Eficiencia total | 0.80 | 1.0 |

## 8. MENÚ
| Opción | Qué hace |
|---|---|
| 1 | Ingresar datos (todos se validan; si el dato es incorrecto se vuelve a preguntar y se muestra ERROR) |
| 2 | Cargar un ejemplo: 1800 rpm, 5 kW, acero, sin lubricante, 90 °C, dientes 20 y 60, 25 y 50, 20 y 40 |
| 3 | Calcular el tren y mostrar las alertas de mínimo y máximo |
| 4 | Simular el arranque (tabla y resumen) y mostrar las alertas |
| 5 | Guardar el sistema actual como escenario A |
| 6 | Guardar el sistema actual como escenario B (se cambian los datos con la opción 1 antes de guardar) |
| 7 | Comparar los escenarios A y B |
| 8 | Ejecutar las pruebas |
| 9 | Salir |
| 10 | Buscar dientes para una velocidad de salida |
| Otro número | Muestra un mensaje ERROR y el programa continúa |

## 9. EJEMPLO DE SALIDA
Datos cargados con la opción 2, y en la opción 4 un aumento de 600 rpm por paso, imprimiendo cada paso. Esta es la salida real del programa:

```
Etapa 1 - relación = 3.0 - velocidad = 600.0 rpm - potencia = 3.75 kW - torque = 59.7 N·m
Etapa 2 - relación = 2.0 - velocidad = 300.0 rpm - potencia = 2.81 kW - torque = 89.5 N·m
Etapa 3 - relación = 2.0 - velocidad = 150.0 rpm - potencia = 2.11 kW - torque = 134.3 N·m
Relación total: 12.0 - Eficiencia total: 0.422

Paso | Velocidad de entrada (rpm) | Velocidad de salida (rpm)
0 | 0.0 | 0.0
1 | 600.0 | 50.0
2 | 1200.0 | 100.0
3 | 1800.0 | 150.0

== RESUMEN DE LA SIMULACIÓN ==
Velocidad de salida máxima (rpm): 150.0
Velocidad de salida mínima (rpm): 0.0
Paso de la condición de parada: 3 - velocidad nominal alcanzada
Valor final de la velocidad de salida (rpm): 150.0

== Mecánica 1 (relación, velocidad, torque) ==
  OK: Relación etapa 1 = 3.0
  OK: Relación etapa 2 = 2.0
  OK: Relación etapa 3 = 2.0
  OK: Velocidad de salida (rpm) = 150.0
  OK: Torque de salida (N·m) = 134.297

== Mecánica 2 (masa, inercia, diente) ==
  OK: Masa engrane 1 (kg) = 1.776
  OK: Inercia engrane 1 (kg·m²) = 0.003
  OK: Torque en diente 1 (N·m) = 59.688
  OK: Masa engrane 2 (kg) = 1.233
  OK: Inercia engrane 2 (kg·m²) = 0.002
  OK: Torque en diente 2 (N·m) = 89.531
  OK: Masa engrane 3 (kg) = 0.789
  OK: Inercia engrane 3 (kg·m²) = 0.001
  ALERTA ALTO: Torque en diente 3 (N·m) = 134.297 (máximo 96.0 )

== Química (lubricante, eficiencia) ==
  ALERTA ALTO: Temperatura (°C) = 90.0 (máximo 80 )
  ALERTA BAJO: Eficiencia total = 0.422 (mínimo 0.8 )

Total de alertas: 3
```

Las 3 alertas del ejemplo no son errores del programa: el torque en el diente 3 supera lo que aguanta, la temperatura de 90 °C pasa del máximo y, sin lubricante, la eficiencia total (0.422) queda por debajo del mínimo (0.80). Con lubricante sintético a 60 °C (escenario B) la eficiencia sube a 0.885 y desaparecen las alertas de temperatura y de eficiencia.
## 10. PRUEBAS
- **Una prueba debajo de cada función:** cada celda de función tiene debajo una celda que usa `verificar`, la cual imprime OK si el resultado es el esperado y ERROR si no (con `if`).
- **Qué se prueba:** valores conocidos (por ejemplo, relación 60/20 = 3, inercia con masa 2 y radio 3 = 9), casos en el borde (80 °C todavía no penaliza la eficiencia; un valor igual al mínimo o al máximo no genera alerta), datos incorrectos (negativos, letras, texto vacío, fuera de rango) y la entrada del usuario simulada (`leer_numero` y `pedir_datos`).
- **Integración:** se comprueba que `calcular_tren` da relación total 12 y velocidad final 150 rpm, que el ejemplo genera 3 alertas, que la simulación se detiene en el paso 3 y que el límite de 1000 pasos detiene la simulación.
- **`probar()`:** reúne 16 casos de resultado conocido de todo el programa e imprime "Pruebas correctas: 16 de 16". Salida real:

```
OK    - densidad del acero
OK    - eficiencia mineral a 90 °C
OK    - inercia con masa 2 y radio 3
OK    - torque máximo del acero
OK    - relación de una etapa
OK    - velocidad de una etapa
OK    - torque de una etapa
OK    - relación total del ejemplo
OK    - dato dentro del rango
OK    - dato negativo rechazado
OK    - dato fuera de rango rechazado
OK    - alerta alta
OK    - alerta baja
OK    - valor en el límite no alerta
OK    - alertas del ejemplo
OK    - paso de parada del ejemplo

Pruebas correctas: 16 de 16
```
## 11. USO DE HERRAMIENTAS DE IA
Se usaron las herramientas de IA Gemini y Claude. Se usaron para:
- comprobar el código y entender errores
- crear el menú y el diccionario de resultados del código
- generar el diagrama de flujo
- proponer un escenario ideal (los materiales más eficientes para este proceso).
## 12. LIMITACIONES
- La eficiencia es la misma para las tres etapas, se podría pedir lubricante y material por etapa.
- La simulación del arranque es una rampa de velocidad: no usa la inercia para calcular el tiempo real de arranque.
- El módulo y el ancho de los engranes son fijos.
