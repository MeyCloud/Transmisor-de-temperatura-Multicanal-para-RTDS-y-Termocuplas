# Transmisor-de-temperatura-Multicanal-para-RTDS-y-Termocuplas
Implementación de un transmisor multicanal para RTD de 2,3,4  hilos y termocuplas tipo "K"y "J"
# Transmisor multicanal RTD/termocupla

Instrumentación Industrial · Universidad Nacional de Piura

**Integrantes** — Meyker Yashuo Iman Castillo, Joseph Lopez Silupu y Sergio Goicochea Calderon.

El instrumento mide **una RTD de platino y una termocupla en el mismo ciclo**. Admite Pt100 y Pt1000 de dos, tres o cuatro hilos, y termocuplas K y J. Se eligen los sensores con los pulsadores de la placa. La OLED muestra las temperaturas y el puerto RS-485 permite leerlas con un maestro Modbus RTU.

![Placa montada con borneras, ESP32-S3, pantalla OLED, tres pulsadores y módulo RS-485](figuras/prototipo_montado.png)

[Cómo funciona](#arquitectura) · [Montaje y primera prueba](#montaje-y-primera-prueba) · [Ecuaciones](#de-la-lectura-a-la-temperatura) · [Librerías](#librerías-y-herramientas) · [Archivos](#archivos-del-proyecto)

## Arquitectura

1. **RTD en J3.** La resistencia del platino cambia con la temperatura. La placa hace pasar una corriente conocida por la sonda y mide la caída de tensión. Los relés seleccionan la corriente y la conexión interna que corresponde al número de hilos.
2. **Termocupla en J12.** La sonda genera una tensión de pocos milivoltios que depende de las temperaturas de la punta y de la bornera. Un AD620 amplifica la señal. El LM35 local mide la temperatura de la bornera para calcular la de la punta.
3. **Acondicionamiento y conversión.** Los TL082 generan y acondicionan referencias. Los MCP6002 intervienen en el sumidero de corriente, la compensación de tres hilos y los seguidores previos al ADS1115. Los filtros de la placa atenúan las variaciones rápidas antes de digitalizar.
4. **Procesamiento y salida.** El ESP32-S3-WROOM-1-N16R8, con 16 MB de flash y 8 MB de PSRAM, gobierna los relés, lee el ADC, filtra las señales y calcula las temperaturas. La OLED se comunica por I²C. El MAX485 convierte las señales de la UART a RS-485 y el firmware responde a las consultas Modbus.

El ADS1115 está en la dirección I²C **0x48**. La OLED se busca en **0x3C** y **0x3D**. Ambos comparten SDA en GPIO13 y SCL en GPIO14. El ADC mide cada entrada respecto de GND.

| Entrada | Señal | Uso |
|---|---|---|
| A0 | Salida acondicionada de la RTD | Estimar la resistencia de la sonda. |
| A1 | Salida acondicionada de la termocupla | Recuperar la tensión diferencial de la sonda. |
| A2 | Salida del LM35 de bornera | Estimar la temperatura de la unión fría. |
| A3 | Referencia de excitación VEXC | Normalizar la lectura RTD y estimar el desplazamiento de la etapa de termocupla. |

| Relé | GPIO | Acción |
|---|---:|---|
| K1 | 41 | Une F+ con S+ en los modos de dos y tres hilos. |
| K2 | 1 | Habilita ESET, la consigna de excitación de la RTD. |
| K3 | 39 | Une F− con S− en dos hilos. |
| K4 | 2 | Conecta la rama de compensación en tres hilos. |
| K5 | 11 | Selecciona la corriente de Pt100 o Pt1000. |
| K6 | 12 | Selecciona la ganancia de la termocupla. Queda activo para J. |

## Montaje y primera prueba

1. Abre el [proyecto KiCad](hardware/Transmisor%20Multicanal%20RTD-Termocupla/Transmisor%20Multicanal%20RTD-Termocupla.kicad_pro) en KiCad 9. La PCB mide **196 × 137 mm**, con cobre en la cara inferior y 43 puentes de alambre aislado. Imprime la [plantilla de transferencia](hardware/Transmisor%20Multicanal%20RTD-Termocupla/fabricacion/Transferencia_Artesanal_070_45grados_1a1.pdf) en A4 horizontal al 100 %. Comprueba la regla de 100 mm y sigue el [manual de montaje](hardware/Transmisor%20Multicanal%20RTD-Termocupla/LEEME.md) para orientar las capas, instalar los puentes y verificar continuidad con las fuentes desconectadas.
2. Usa dos fuentes flotantes de 5 V que admitan conexión en serie, con el punto medio a GND. Si vas a alimentar el ESP32 por USB, deja **JP202 abierto**. Apaga las dos palancas externas antes de programar. Después de la carga puedes encender ambas ramas, dejando JP202 abierto mientras el USB alimente el ESP32. **JP201** habilita la rama de bobinas.
3. Abre el [sketch de operación](firmware/Transmisor_Multicanal_RTD_Termocupla/Transmisor_Multicanal_RTD_Termocupla.ino) en Arduino IDE con el soporte **esp32 by Espressif Systems**. Elige **ESP32S3 Dev Module**, flash **16 MB QIO**, PSRAM **OPI**, **Hardware CDC and JTAG** y **USB CDC On Boot** habilitado. Deja el borrado completo de la flash desactivado para conservar la memoria NVS. [Manual del firmware](firmware/Transmisor_Multicanal_RTD_Termocupla/LEEME.md)
4. Conecta una sonda según la tabla. Al encender aparece la presentación de la universidad y luego **EN ESPERA**. Selecciona el modo y deja que se estabilice. Para probar los dos canales, deja activa la RTD y selecciona K o J con el botón rojo.
5. Para imprimir la carcasa, importa [los STL](hardware/3d/README.md) en milímetros. Comprueba el encaje de la placa y el acceso a la OLED, los pulsadores y los conectores antes de cerrar el conjunto.

### Conexión de las sondas

En **J3**, F+ (1–2) y F− (7–8) conducen la corriente. S+ (3–4) y S− (5–6) detectan la tensión. Los dos tornillos de cada pareja corresponden al mismo nodo. Identifica los extremos del sensor según su ficha o con un multímetro, ya que el color de los hilos depende del fabricante.

| Sonda | Conexión | Efecto del cableado |
|---|---|---|
| RTD de 2 hilos | Un extremo a F+ y el otro a F−. | La resistencia de ambos hilos se suma a la de la sonda. |
| RTD de 3 hilos | F+ al extremo de un hilo. F− y S− al otro extremo, con los dos conductores de ese lado. | La compensación reduce el error cuando las resistencias de los conductores correspondientes son parecidas. |
| RTD de 4 hilos | F+ y S+ en un extremo. F− y S− en el otro. Lleva conductores separados hasta la sonda. | La conexión Kelvin mide la caída de tensión en la sonda. Para emularla con una resistencia, une los cables de fuerza y sensado en las patas del elemento. |
| Termocupla K o J | En **J12**, positivo a TC+ (1–2) y negativo a TC− (3–4). | El tipo y la polaridad determinan la curva y el signo de la tensión. |

### Pulsadores y mensajes

| Pulsador | Pulsación breve | Mantener 0,9 s |
|---|---|---|
| Blanco · SW301 | Selecciona Pt100 y recorre 2, 3 y 4 hilos. | Apaga el canal si está seleccionada una Pt100. |
| Azul · SW302 | Selecciona Pt1000 y recorre 2, 3 y 4 hilos. | Apaga el canal si está seleccionada una Pt1000. |
| Rojo · SW303 | Empieza en K y alterna entre K y J. | Apaga el canal de termocupla. |

Desactiva el canal antes de cambiar el cableado. Al cambiar el modo RTD, el firmware corta ESET, conmuta los relés, comprueba el ADC y vuelve a excitar. Después espera unos 1,5 s antes de iniciar la lectura. Al cambiar K/J solo conmuta K6 y conserva la excitación de la RTD. Las lecturas se pausan mientras se estabiliza la referencia compartida.

La OLED de 128 × 64 muestra la RTD arriba y la termocupla abajo cuando ambas están activas. Mantener rojo al encender alterna entre SSD1306 y SH1106 y guarda la opción. **FUERA DE RANGO** indica una lectura fuera de los límites de calibración o conversión. **REVISAR ENTRADA** pide comprobar la señal y sus referencias. **REVISAR ADS** corresponde a un fallo de comunicación con el ADC. Si aparece **PULSE BOTON RTD**, pulsa brevemente el botón de la familia activa para reintentar el mismo modo.

## De la lectura a la temperatura

En las ecuaciones, A0 a A3 se expresan en **voltios**, la resistencia en **ohmios**, la tensión recuperada de la termocupla en **milivoltios** y la temperatura en **grados Celsius**.

### 1. Corriente, ganancia y filtros analógicos

VEXC fija la corriente de la RTD a través de la resistencia de sensado Rₛ. Con VEXC próxima a 1 V, K5 permite trabajar con R18 (1 kΩ) para Pt100, alrededor de 1 mA, o R22 (10 kΩ) para Pt1000, alrededor de 0,1 mA. La corriente produce la tensión que se mide y también disipa potencia en la sonda.

```math
I \simeq \frac{V_{\mathrm{EXC}}}{R_s},
\qquad V_{\mathrm{RTD}} \simeq IR,
\qquad P_{\mathrm{RTD}} \simeq I^2R
```

El AD620 amplifica la diferencia entre sus entradas. La resistencia Rɢ fija la ganancia y el pin REF fija el desplazamiento de salida. La placa usa REF_R en RTD y REF_T en termocupla. El ajuste de dos puntos recoge la ganancia efectiva y el offset de cada modo. [Ficha técnica del AD620](https://www.analog.com/media/en/technical-documentation/data-sheets/AD620.pdf)

```math
G=1+\frac{49{,}4\,\mathrm{k}\Omega}{R_G},
\qquad V_{\mathrm{salida}}\simeq V_{\mathrm{REF}}+G(V_{\mathrm{in+}}-V_{\mathrm{in-}})
```

En el circuito, R9/R11 fijan F+. R29 y R32 forman el divisor del que sale el factor 0,4 usado para estimar REF_T. Los filtros R20/C6 y R34/C14 tienen un corte nominal de 15,9 Hz. R30/C13, en la salida del LM35, tiene un corte nominal de 1,59 kHz.

```math
F^+ \simeq V_{\mathrm{DIV\_Q}}\!\left(1+\frac{R9}{R11}\right),
\qquad \beta=\frac{R32}{R29+R32}=0{,}4,
\qquad V_{\mathrm{REF\_T}}\simeq \beta V_{\mathrm{EXC}},
\qquad f_c=\frac{1}{2\pi RC}
```

### 2. Muestreo y filtrado digital

El ADS1115 usa el rango de **±2,048 V**, con **62,5 µV por cuenta**. Una lectura de 16 000 cuentas equivale a 1,000 V. El ADC está configurado a **8 conversiones/s** y toma **A3 → A0 → A1 → A2 → A3** en cada ciclo de aproximadamente un segundo. El promedio de las dos lecturas de A3 aproxima la referencia durante el ciclo. Si alguna de esas dos lecturas queda fuera de 0,5 a 1,5 V, el firmware invalida la referencia. [Ficha técnica del ADS1115](https://www.ti.com/lit/ds/symlink/ads1115.pdf)

```math
V=(\text{cuentas})\cdot 62{,}5\times10^{-6}\,\mathrm{V},
\qquad \overline{A3}=\frac{A3_{\mathrm{antes}}+A3_{\text{después}}}{2}
```

Hay tres filtros independientes para Q, ΔTC y la temperatura de bornera. Cada filtro toma la **mediana de las últimas tres lecturas** para reducir picos aislados. Luego el valor suavizado avanza un 30 % hacia la mediana del ciclo. La primera lectura válida inicializa el filtro. Los cambios de modo reinician su historial. El suavizado reduce la variación en pantalla y añade retardo si cambia la temperatura.

```math
m_k=\operatorname{mediana}(x_k,x_{k-1},x_{k-2}),
\qquad z_k=z_{k-1}+0{,}30\,(m_k-z_{k-1})
```

### 3. Ajuste de dos puntos

Cada modo guarda dos pares señal–referencia. Dados (x₁, y₁) y (x₂, y₂), se calcula la fracción w del intervalo que representa la señal filtrada x y se interpola entre las referencias. La misma recta se puede escribir como y = ax + b.

```math
w=\frac{x-x_1}{x_2-x_1},
\qquad y=(1-w)y_1+wy_2,
\qquad a=\frac{y_2-y_1}{x_2-x_1},
\qquad b=y_1-a x_1
```

| Modos | Señal x | Referencia y | Puntos usados |
|---|---|---|---|
| Pt100 de 2 y 3 hilos | Q filtrado, sin unidades | Resistencia en Ω | 98,1 y 178,5 Ω |
| Pt100 de 4 hilos | Q filtrado, sin unidades | Resistencia en Ω | 98,0 y 178,4 Ω |
| Pt1000 de 2, 3 y 4 hilos | Q filtrado, sin unidades | Resistencia en Ω | 984 y 1474 Ω |
| Termocupla K | ΔTC filtrada, en V | Tensión de entrada en mV | −1,326 y +0,800 mV |
| Termocupla J | ΔTC filtrada, en V | Tensión de entrada en mV | −1,726 y +1,066 mV |

El [CSV de calibraciones](datos/calibraciones.csv) documenta los pares, las pendientes y las ordenadas. El firmware recupera los pares válidos guardados en la memoria no volátil **NVS**. Si faltan o son inválidos, usa los pares incorporados en [medicion.h](firmware/Transmisor_Multicanal_RTD_Termocupla/medicion.h). El CSV permite consultar y reproducir el cálculo. Para ajustar otra unidad hay que medir sus dos extremos por modo y actualizar los pares que usará su firmware.

### 4. RTD. De voltios a ohmios y de ohmios a grados

Dividir A0 entre la referencia de excitación reduce el efecto de las variaciones comunes a ambos voltajes. A partir del cociente Q, el ajuste del modo seleccionado estima la resistencia. El efecto de los hilos se controla con el cableado y la compensación de la placa.

```math
Q=\frac{A0}{\overline{A3}},
\qquad \widehat R=a_{\mathrm{RTD}}Q_{\mathrm{filtrado}}+b_{\mathrm{RTD}}
```

La ecuación de **Callendar–Van Dusen** relaciona la resistencia de platino con la temperatura. R₀ vale 100 Ω en Pt100 y 1000 Ω en Pt1000. T se introduce en °C. Los coeficientes A, B y C tienen unidades de °C⁻¹, °C⁻² y °C⁻⁴, respectivamente. Desde 0 °C se usa el polinomio cuadrático. Bajo 0 °C se añade el término con C. El firmware invierte la ecuación por **bisección**. En cada paso reduce el intervalo que contiene la temperatura hasta encontrar la resistencia correspondiente a la lectura. [Guía de medición de RTD de Texas Instruments](https://www.ti.com/lit/an/sbaa275a/sbaa275a.pdf)

```math
\begin{aligned}
R(T) &= R_0\bigl[1+AT+BT^2+C(T-100)T^3\bigr] && (T<0\,^\circ\mathrm{C}),\\
R(T) &= R_0\bigl[1+AT+BT^2\bigr] && (T\ge 0\,^\circ\mathrm{C}),\\
A &= 3{,}9083\times10^{-3},\qquad B = -5{,}775\times10^{-7},\qquad C = -4{,}183\times10^{-12}.
\end{aligned}
```

**Ejemplo ilustrativo.** En Pt100 de tres hilos, con Q filtrado de 0,500000, la recta da R ≈ 77,427316668 × 0,500000 + 72,851791347 = **111,5654 Ω**. Al invertir la curva Pt100 se obtiene **29,72 °C**, que la OLED redondea a 29,7 °C.

### 5. Termocupla. Compensación de la unión fría

A1 contiene la señal de la termocupla amplificada y desplazada por REF_T. Restar 0,4 veces la referencia de A3 aproxima la señal sin ese desplazamiento. El ajuste K o J recupera los milivoltios de la sonda. Para la temperatura local se usa la respuesta nominal del LM35, **10 mV por °C**.

```math
\Delta_{\mathrm{TC}}=A1-0{,}4\,\overline{A3},
\qquad E_{\mathrm{medida}}=a_{\mathrm{TC}}\Delta_{\mathrm{filtrada}}+b_{\mathrm{TC}},
\qquad T_{\mathrm{bornera}}=100\,A2
```

La bornera es la unión fría. La tensión de la sonda representa la diferencia entre la fuerza electromotriz (FEM) de la punta y la de la bornera. El firmware evalúa la función ITS-90 a la temperatura filtrada de la bornera, suma esa FEM a la tensión medida e invierte la curva para obtener la temperatura de punta. En [curvas_tc.h](firmware/Transmisor_Multicanal_RTD_Termocupla/curvas_tc.h), J usa un polinomio. K usa una rama para T < 0 °C y otra con un término exponencial para T ≥ 0 °C. El método de Horner evalúa el polinomio P(T), en µV, mediante multiplicaciones y sumas sucesivas. Los coeficientes de cada rama están en el código. Para K a partir de 0 °C, el término adicional vale 118,5976 × exp[−0,0001183432(T − 126,9686)²], también en µV. Se divide por 1000 para obtener mV y se invierte la curva por bisección. [Funciones ITS-90 del NIST](https://www.nist.gov/publications/nist-60-nist-its-90-thermocouple-database)

```math
E_{\mathrm{punta}}=E_{\mathrm{medida}}+E_{\mathrm{tipo}}(T_{\mathrm{bornera,filtrada}}),
\qquad T_{\mathrm{punta}}=E_{\mathrm{tipo}}^{-1}(E_{\mathrm{punta}})
```

**Ejemplo ilustrativo.** En modo K, con ΔTC filtrada de 0,060 V y la bornera a 25 °C, el ajuste estima **0,4448 mV**. La curva K da **1,0002 mV** para la bornera. La suma, **1,4450 mV**, corresponde a **35,93 °C** en la punta.

En ambas ramas la búsqueda numérica se limita a −10 a 300 °C y la señal debe estar dentro de los dos extremos eléctricos del modo. El intervalo utilizable resulta de ambas condiciones y debe comprobarse en el instrumento.

## Leer por Modbus

Conecta A, B y GND de la placa al adaptador USB–RS485. El MAX485 recibe TX en GPIO21, entrega RX al GPIO40 a través del divisor de la placa y usa GPIO47 para cambiar de dirección. El firmware actúa como dispositivo **ID 1**. El maestro pide los registros con la **función 04** y la placa devuelve las últimas lecturas disponibles. El CRC-16 de Modbus permite verificar la integridad de cada trama.

1. Selecciona el puerto del adaptador con **RTU, 9600 bit/s, 8E1** (ocho bits, paridad par, un bit de parada).
2. Para las dos temperaturas usa la dirección inicial **12**, cantidad **2** y periodo **1000 ms**. La dirección se cuenta desde cero. En Modbus Poll puedes abrir la [consulta guardada](software/Modbus_Poll/Temperaturas_transmisor.mbp).
3. Interpreta 12 y 13 como enteros **con signo** y divide por 100. Por ejemplo, 3418 representa 34,18 °C. El código **0x8000** significa dato ausente. Consulta el estado del canal antes de interpretarlo como temperatura.

| Dirección | Contenido | Conversión |
|---:|---|---|
| 0 | Identificador de placa | Devuelve 18. |
| 1–2 | Modo y banderas de la vista general | Diagnóstico. La vista prioriza la RTD si los dos canales están activos. |
| 3–6 | A0, A1, A2 y A3 | mV. A3 se informa como el promedio del ciclo. |
| 7 | Temperatura de la vista general | Valor con signo ÷ 100 en °C. |
| 8–9 | Respuestas correctas y tramas incorrectas dirigidas al equipo | Contadores de 16 bits. |
| 10–11 | Modo RTD y modo termocupla | 0 inactivo, 1–3 Pt100, 4–6 Pt1000, 7 K, 8 J. En cada grupo RTD se ordenan 2, 3 y 4 hilos. |
| 12–13 | Temperaturas RTD y termocupla | Valor con signo ÷ 100 en °C. |
| 14–15 | Estados RTD y termocupla | 0 inactivo, 1 estabilizando, 2 válido, 3 fuera de calibración, 4 revisar entrada, 5 revisar ADS, 6 requiere reactivar RTD. |
| 16 | Resistencia estimada de RTD | Valor con signo ÷ 10 en Ω. |
| 17 | Tensión estimada de termocupla antes de compensar la unión fría | Valor con signo en µV. |
| 18 | Temperatura filtrada de la bornera | Valor con signo ÷ 100 en °C. |

Para interpretar la resistencia y la FEM de los registros 16 y 17, comprueba los estados de los canales. La placa carece de una detección dedicada de sonda abierta y ese caso puede producir un valor aparente dentro del rango.

La [verificación con Modbus Poll en Ubuntu mediante Wine](figuras/lectura_modbus_poll.png) muestra ambas lecturas en una respuesta. En esa prueba el adaptador era COM3. En otro equipo selecciona el puerto correspondiente. [Manual de Modbus Poll](https://www.modbustools.com/mbpoll-user-manual.html)

## Incertidumbre

El error observado en un punto es la indicación menos la referencia. La incertidumbre estándar describe cómo se propagan hacia la salida las variaciones de las entradas del modelo. Para una tolerancia relativa ±t con distribución rectangular se usa t/√3. Las resistencias fijas son de ±1 % excepto R9, R15, R20, R30, R32, R34, R35 y R36, que son de ±5 %. La tolerancia de una resistencia del circuito y la incertidumbre con que se midió un patrón son contribuciones distintas. [Guía GUM del JCGM](https://doi.org/10.59161/JCGM100-2008E)

```math
u(R)=\frac{tR}{\sqrt{3}},
\qquad
u_c^2(y)=\sum_i c_i^2 u^2(x_i)
 +2\sum_{i<j}c_i c_j\,\operatorname{cov}(x_i,x_j),
\qquad c_i=\frac{\partial y}{\partial x_i}
```

- **Cuantización.** Con un paso de 62,5 µV y redondeo ideal, el aporte estándar por conversión es 62,5 µV/√12 ≈ 18,0 µV. Si las dos conversiones de A3 son independientes, su promedio aporta ese valor dividido por √2. Se propaga mediante las derivadas de Q = A0/Ā3 o ΔTC = A1 − 0,4Ā3.
- **Ajuste.** Los aportes de las referencias se ponderan con 1−w y w. El aporte de la señal entra multiplicado por la pendiente a. Los aportes estándar resumidos de los extremos están en [entradas_incertidumbre.json](datos/entradas_incertidumbre.json).
- **Salida en °C.** En la RTD se divide u(R) por la pendiente local absoluta dR/dT. En la termocupla se combinan los aportes de la FEM medida y de la bornera, usando la sensibilidad dE/dT de cada punto. Se divide el resultado por la pendiente de la curva en la temperatura de punta.

Si se tratan las cinco entradas del ajuste como independientes, la expresión general se puede escribir directamente con los dos puntos. Aquí u(x₁) y u(x₂) describen la dispersión de las señales en los extremos, mientras que u(y₁) y u(y₂) corresponden a sus referencias.

```math
u^2(y)=(1-w)^2u^2(y_1)+w^2u^2(y_2)
+a^2\bigl[u^2(x)+(1-w)^2u^2(x_1)+w^2u^2(x_2)\bigr]
```

En los ejemplos, el aporte del ADC se calcula suponiendo cuantización independiente. La RTD divide por una referencia y, por tanto, su propagación depende de la amplitud de ambas señales. La termocupla resta una fracción fija de A3. La compensación térmica usa S(T), la pendiente de la curva K o J en mV/°C. Si hay errores comunes entre las señales se aplica el término de covarianza de la ecuación general.

```math
\begin{aligned}
u^2(Q)&\simeq\frac{u^2(A0)}{\overline{A3}^{\,2}}
+\frac{A0^2u^2(\overline{A3})}{\overline{A3}^{\,4}},\\
u^2(\Delta_{\mathrm{TC}})&\simeq u^2(A1)+0{,}16\,u^2(\overline{A3}),\\
u(T_{\mathrm{RTD}})&\simeq\frac{u(R)}{|dR/dT|},\\
u(T_{\mathrm{punta}})&\simeq
\frac{\sqrt{u^2(E_{\mathrm{medida}})+S^2(T_{\mathrm{bornera}})u^2(T_{\mathrm{bornera}})}}{|S(T_{\mathrm{punta}})|}.
\end{aligned}
```

El [presupuesto parcial](datos/presupuesto_parcial_incertidumbre.json) da aproximadamente **0,0069 °C** en el ejemplo eléctrico de Pt1000 de tres hilos y **0,598 °C** en el de termocupla K. Queda por completar la exactitud de los patrones, el efecto térmico de la bornera, el autocalentamiento, la deriva y la interacción entre entradas. La OLED muestra décimas y Modbus transmite centésimas como formato de presentación. Las ecuaciones desarrolladas y los supuestos de correlación se encuentran en el [informe HardwareX](output/pdf/Transmisor_Multicanal_RTD_Termocupla_HardwareX.pdf) y en su [sección fuente de incertidumbre](incertidumbre.tex).

## Librerías y herramientas

### Firmware del ESP32-S3

Instala el **núcleo Arduino para ESP32 de Espressif**. El sketch usa las librerías de ese núcleo y las cabeceras estándar de C/C++. El código del proyecto maneja el ADS1115, la OLED y Modbus directamente. Para compilar, conserva juntos los cuatro archivos .h y el .ino.

| Librería o archivo | Qué aporta |
|---|---|
| **Arduino.h** | GPIO, temporización y UART. El sketch controla los relés y los pulsadores y usa **Serial1** para el MAX485. |
| **Wire.h** | Comunicación I²C. Lee y escribe los registros del ADS1115 y envía comandos y datos de imagen a la OLED. |
| **Preferences.h** | Acceso a la memoria NVS. El instrumento lee las calibraciones por modo y guarda la selección del controlador OLED. |
| **array**, **cstdint**, **stddef.h** | Arreglos de tamaño fijo y tipos de tamaño o de anchura conocida, usados en el filtro, las lecturas y los polinomios. |
| **cmath**, **math.h**, **cctype**, **cstring** | Comprobación y cálculo numérico, exponencial, redondeo, preparación de caracteres y manejo de la memoria de imagen. |
| [Sketch principal](firmware/Transmisor_Multicanal_RTD_Termocupla/Transmisor_Multicanal_RTD_Termocupla.ino) | Inicializa pines, módulos y estados. Atiende relés, pulsadores, conversiones del ADC y la publicación de lecturas. |
| [medicion.h](firmware/Transmisor_Multicanal_RTD_Termocupla/medicion.h) | Pares de calibración, interpolación, filtro y conversión RTD. |
| [curvas_tc.h](firmware/Transmisor_Multicanal_RTD_Termocupla/curvas_tc.h) | Curvas ITS-90, compensación e inversión de la curva K o J. |
| [pantalla_oled.h](firmware/Transmisor_Multicanal_RTD_Termocupla/pantalla_oled.h) | Inicialización SSD1306/SH1106, dibujo de texto y envío de las páginas modificadas de la pantalla. |
| [modbus_rs485.h](firmware/Transmisor_Multicanal_RTD_Termocupla/modbus_rs485.h) | Recepción de solicitudes RTU, validación del CRC, comprobación de registros y control del transceptor al responder. |

### Diseño, análisis e informe

| Herramienta o librería | Uso |
|---|---|
| **KiCad 9** y bibliotecas oficiales | Edición del esquema, diseño de PCB y comprobación de reglas. Las tablas [de símbolos](hardware/Transmisor%20Multicanal%20RTD-Termocupla/sym-lib-table) y [de huellas](hardware/Transmisor%20Multicanal%20RTD-Termocupla/fp-lib-table) indican las familias usadas. Los símbolos representan conexiones en el esquema. Las huellas definen pads y medidas de montaje. |
| [Bibliotecas Instrumentacion y R18](hardware/bibliotecas/) | Símbolos y huellas específicos del proyecto en .kicad_sym y .pretty. Conserva su ubicación relativa al .kicad_pro. La carpeta de la placa incluye los archivos de modelos3d. |
| **Python 3** | **csv** y **json** leen los ajustes y escriben tablas. **pathlib** resuelve rutas, **math** hace los cálculos, **re** identifica referencias y encabezados, y **os** configura la ruta de trabajo de Matplotlib. El exportador de LTspice usa además **struct** para leer datos binarios e **itertools** para comprobar los barridos. |
| **Matplotlib** | Dibuja la figura de incertidumbre con **pyplot** y el motor **Agg**, que puede generar el archivo sin abrir una ventana. Es la dependencia adicional del cálculo en Python. |
| **LTspice** | Abre los esquemas y netlists de simulación. Los modelos y resultados disponibles están en [simulacion/](simulacion/README.md). Para ejecutar los barridos completos se requiere la biblioteca de macromodelos de terceros indicada allí. |
| **TeX Live**, **pdfLaTeX** y **LaTeXmk** | Compilan el informe. **babel**, **inputenc** y **fontenc** preparan idioma y texto. **geometry** y **fancyhdr** ajustan páginas y encabezados. **mathptmx**, **courier** y **microtype** dan formato a la tipografía. **amsmath** compone ecuaciones. **booktabs**, **array**, **tabularx** y **longtable** dan formato a tablas. **graphicx**, **xcolor**, **float** y **tikz** manejan imágenes, colores y diagramas. **hyperref** añade enlaces y **pdflscape** gira las páginas del anexo. |
| **Modbus Poll** y **Autodesk Inventor** | El primero consulta la placa. Inventor se usó para diseñar la carcasa. Los STL se pueden abrir en un laminador y el STEP de la PCB sirve de referencia para el encaje. |

### Reproducir el cálculo y el informe

Desde la raíz, con Python 3 y Matplotlib instalados:

```bash
python3 analisis/propagacion.py
```

El script lee los ajustes y los aportes estándar de entrada, genera el presupuesto JSON y la figura de incertidumbre, y actualiza las columnas de tolerancia en la BOM. Para el exportador de los barridos de LTspice sigue el [README de simulación](simulacion/README.md).

Para compilar el informe con TeX Live y LaTeXmk:

```bash
latexmk -pdf -interaction=nonstopmode -halt-on-error \
  -jobname=Transmisor_Multicanal_RTD_Termocupla_HardwareX \
  -outdir=output/pdf manuscrito.tex
```

## Archivos del proyecto

| Recurso | Contenido |
|---|---|
| [Informe HardwareX](output/pdf/Transmisor_Multicanal_RTD_Termocupla_HardwareX.pdf) · [manuscrito TeX](manuscrito.tex) | Diseño, construcción, calibración, incertidumbre y esquemáticos del Anexo A. |
| [Proyecto KiCad](hardware/Transmisor%20Multicanal%20RTD-Termocupla/) · [esquemático vectorial](hardware/Esquematico.pdf) | Archivos de diseño y PDF de las hojas eléctricas. |
| [Plantilla 1:1](hardware/Transmisor%20Multicanal%20RTD-Termocupla/fabricacion/Transferencia_Artesanal_070_45grados_1a1.pdf) · [43 puentes](hardware/Transmisor%20Multicanal%20RTD-Termocupla/tabla_puentes_43.csv) · [BOM](datos/BOM_CAD_R18_135.csv) | Plantilla de transferencia, extremos de puentes e inventario de componentes por referencia. |
| [Modelos de la placa y la carcasa](hardware/3d/README.md) | STEP de la PCB y STL de la base y la tapa con separadores. |
| [Firmware de operación](firmware/Transmisor_Multicanal_RTD_Termocupla/) · [consulta Modbus](software/Modbus_Poll/Temperaturas_transmisor.mbp) | Código del instrumento y configuración para leer las temperaturas. |
| [Calibraciones](datos/calibraciones.csv) · [script de propagación](analisis/propagacion.py) | Ajustes de los ocho modos y cálculo de incertidumbre. |
| [Simulaciones](simulacion/README.md) · [licencias](LICENSE.md) | Antecedentes de diseño, resultados simulados y atribuciones. |

**Costo del hardware** — USD 150
