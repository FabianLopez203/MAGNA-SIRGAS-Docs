Presentación

El Instituto Geográfico Agustín Codazzi (IGAC), a través del Centro de Control Geodésico Nacional (CCGN) y en cumplimiento de su función como autoridad responsable de los sistemas geodésicos de referencia, la gestión de la Red Geodésica Nacional y la gestión, publicación de información y disposición herramientas que facilitan el aprovechamiento, uso y correcta implementación de los datos y parámetros geodésicos oficiales en el país. ha desarrollado la herramienta MAGNA-SIRGAS PRO 7. Este aplicativo facilita el manejo estandarizado y preciso de coordenadas en el territorio nacional y garantiza la correcta implementación del Marco Geocéntrico Nacional de Referencia (MAGNA-SIRGAS).

La herramienta permite aplicar de manera confiable los parámetros oficiales de conversión y transformación de coordenadas entre el antiguo Datum Bogotá y el actual marco de referencia MAGNA-SIRGAS. Asimismo, ofrece funciones especializadas como el cálculo de la ondulación geoidal, nivelación GPS, resolución de los problemas geodésicos directo e inverso, estimación de velocidades de desplazamiento, cambio de época para conjuntos de coordenadas y transformaciones entre distintos marcos ITRF.

MAGNA-SIRGAS PRO 7 se ha consolidado históricamente como un apoyo fundamental para entidades públicas y privadas, así como para diversos sectores que requieren procesos de georreferenciación y gestión de coordenadas a nivel nacional. 

Requerimientos de Software 

Para poder ejecutar correctamente la herramienta es necesaria la instalación previa del siguiente software: 

 Sistema operativo Windows XP o superior, Linux, Mac OS X. 

 Máquina virtual Java 1.8 o superior. 

 Cualquier aplicativo que permita descomprimir ficheros en formato RAR. 

 Cualquier aplicativo que permita abrir y guardar archivos planos (.csv), así como ficheros en formato (.xls o .xlsx).

Instalación y ejecución 

La herramienta MAGNA-SIRGAS PRO 7 es un aplicativo portable, el cual para su ejecución únicamente necesita ser descargado y ejecutado de la siguiente manera.

Se debe ingresar al portal redgeodesica.igac.gov.co y dirigirse a la sección de “aplicaciones, herramientas y modelos”

Ilustración 1 Aplicaciones, herramientas y modelos

Allí aparecerá el botón de descarga del aplicativo en su versión vigente, el cual debe ser presionado para iniciar el proceso.

Ilustración 2 Botón de descarga MAGNA-SIRGAS PRO

Ahora, lo único que debe hacer es descargar el aplicativo y almacenarlo en la ubicación seleccionada en su equipo.

Dentro del paquete descargado encontrará la aplicación, la cual puede iniciarse simplemente seleccionando la opción “Abrir” o haciendo doble clic sobre el archivo.

Ilustración 3 Archivo ejecutable MAGNA-SIRGAS PRO 7

De este modo, se abrirá el programa y podrá hacer uso inmediato del mismo.

Especificaciones – conceptos 

Tipos de coordenadas disponibles en los módulos MAGNA-SIRGAS PRO 7

Coordenadas curvilíneas sexagesimal (Grados)

Ilustración 4 Coordenadas curvilíneas sexagesimal

En este sistema, se tienen coordenadas (latitud, longitud) en el sistema sexagesimal GMS (°, ‘, ‘’), para la entrada o salida, se encuentra una casilla con dos cifras en los grados, dos en los minutos y siete en los segundos incluyendo las 5 cifras decimales. Adicionalmente, a la derecha de la coordenada se especifica el hemisferio al que pertenece la coordenada, si se encuentra al norte o sur del Ecuador o al Oeste o Este de Greenwich.

 Coordenadas curvilíneas decimales.

Ilustración 5 Coordenadas curvilíneas decimales

En este sistema, se tienen coordenadas (latitud, longitud) en el sistema decimal, con cinco posiciones decimales, en el caso de posiciones ubicadas al sur o al oeste, se debe incluir el signo (-).

Origen Nacional.

Ilustración 6 Coordenadas origen Nacional

Para Origen Nacional, se introducen y se obtienen las coordenadas del punto en origen nacional, en la componente este y la componente norte y en casos específicos la altura elipsoidal.

Coordenadas geocéntricas

Ilustración 7 Coordenadas Geocéntricas

En este tipo de coordenada se introduce y se obtienen las coordenadas geocéntricas del punto X, Y, Z, en metros con cinco cifras decimales.

Coordenadas Planas Cartesianas.

En este sistema de coordenadas, en primera medida se debe elegir el origen al que se está refiriendo la coordenada, por lo que, se debe especificar el Departamento, Municipio, y orígenes cartesianos.

Ilustración 8 Coordenadas planas cartesianas – origen 

Posteriormente, la coordenada de partida o destino se representa en metros, en Norte y Este.

Ilustración 9 Coordenadas planas cartesianas

UTM

Ilustración 10 Coordenadas UTM

En este caso, se debe tener presente a que uso corresponde el punto, una vez identificado 17N (Norte), 18N (Norte) o 19 N (Norte) para el caso colombiano, se procede con la coordenada, la cual está dada en metros en Nortes y Estes.

Gauss Krüger

Ilustración 11 Coordenadas Gauss Krüger

En este sistema se representan las coordenadas de acuerdo con lo determinado en la resolución 399 de 2011, en la cual se definen los orígenes: Central, Este, Este Este, Oeste, Oeste Oeste y Oeste Insular. Una vez se conozca el origen, se deben tener las coordenadas compuestas por la componente Norte, Este y Altura elipsoidal.

Datums

En el aplicativo, se cuenta con el datum Bogotá y el datum MAGNA –SIRGAS, cada uno de ellos, tienen los siguientes parámetros:

Ilustración 12 Concepto de Elipsoide, semi eje mayor y semi eje menor.

Ilustración  Ubicación de Colombia con respecto al origen de coordenadas geocéntricas y curvilíneas (Greenwich).

Ilustración  Parámetros del elipsoide, Gran Normal = N.

Ilustración . Localización de Colombia con respecto a los ejes de coordenadas geocéntricas.

Datum Bogotá: Referente al elipsoide internacional Hayford 1924, datum utilizado hasta el año 2005.

Elipsoide: Internacional o de Hayford

Semieje mayor $$
a: 6 378,388 m
$$

Inverso del aplanamiento $$
1f :
$$ 297

Semieje menor  $$
b: a \times 1 - f
$$

Aplanamiento $$
f:a – ba
$$

Primera excentricidad $$
e2: 1 - b2a2
$$

Datum MAGNA SIRGAS: Referente al elipsoide GRS80 equivalente al WGS84, datum adoptado en el año 2005 mediante la resolución 068.

Elipsoide: GRS80 (Equivalente a WGS84)

Semi eje mayor = a = 6 378,137 metros

Inverso del aplanamiento: 298, 257 222 101

Semi eje menor: $$
b: a \times 1 - f
$$

Aplanamiento: $$
f=a-ba
$$

 Primera excentricidad:$$
e2=1-b2a2
$$

Orígenes Gauss Krüger (6 zonas)

Datum Bogotá: Latitud de origen: φ₀ = 4°35'56,57" N

Origen

Longitud Origen (λ₀)

Oeste Insular

83°04'51, 3" W

Oeste Oeste

80°04'51, 3" W

Oeste

77°04'51, 3" W

Central

74°04'51, 3" W

Este

71°04'51, 3" W

Este Este

68°04'51, 3" W

Datum MAGNA-SIRGAS: Latitud de origen: φ₀ = 4°35'46.3215" N

Origen

Longitud Origen (λ₀)

Oeste Insular

83°04'39,028 5" W

Oeste Oeste

80°04'39,028 5" W

Oeste

77°04'39,028 5" W

Central

74°04'39,028 5" W

Este

71°04'39,028 5" W

Este Este

68°04'39,028 5" W

PARÁMETROS POR SISTEMA DE PROYECCIÓN

Gauss Krüger

Parámetro

MAGNA-SIRGAS

Datum Bogotá

φ₀

4°35'46,321 5"N

4°35'56, 570"N

λ₀

Ver tabla orígenes Gauss

Ver tabla orígenes Gauss

N₀

1 000 000,000 m

1 000 000,000 m

E₀

1 000 000,000 m

1 000 000,000 m

K

1.0

1.0

NORTE DEL ORIGEN = Para el cálculo de curvilíneas a Gauss Krüger, $$
N0
$$= 1 000 000,000 metros – 508 232,465 631 metros = 491 767,534 369 metros, valor coordenada Norte en la latitud 0°00’00” o el Ecuador, sobre el meridiano central para el datum MAGNA-SIRGAS (GRS80).

NORTE DEL ORIGEN = Para el cálculo de planas Gauss Krüger a coordenadas curvilíneas $$
N0
$$= 1 000 000,000 metros – 508 552,844 280 metros = 491 447,155 72 metros, valor coordenada Norte en la latitud 0°00’00” o el Ecuador, sobre el meridiano central para el datum Bogotá (Hayford 1924).

NORTE DEL ORIGEN = Para el cálculo de planas Gauss Krüger a coordenadas curvilíneas $$
N0
$$= 1 000 000,000 metros – 508 232,465 595 metros = 491 767,534 405 metros, valor coordenada Norte en la latitud 0°00’00” o el Ecuador, sobre el meridiano central para el datum MAGNA-SIRGAS (GRS80).

Origen Nacional

Parámetro

Valor (ambos datums)

φ₀

4°00'00"N

λ₀

73°00'00"W

N₀

2 000 000, 000 m

E₀

5 000 000,000 m

K

0,999 2

NORTE DEL ORIGEN = Para el cálculo de curvilíneas a Origen Nacional,$$
N0
$$ = 2 000 000,000 metros – 441 950,468 514 metros = 1 558 049,531 486 metros, valor coordenada Norte en la latitud 0°00’00” o el Ecuador, sobre el meridiano central para el datum GRS80.

NORTE DEL ORIGEN = Para el cálculo de coordenadas Origen Nacional a Curvilíneas, $$
N0
$$= 2 000 000,000 metros – 441 950,466 28 metros = 1 558 049,531 519 metros, valor coordenada Norte en la latitud 0°00’00” o el Ecuador, sobre el meridiano central para el datum WGS84. Aplica para conversión de planas a curvilíneas.

UTM

Parámetro

Valor (ambos datums)

φ₀

0°00'00"

λ₀

(6 × Zona) - 183

N₀ (Hemisferio Norte)

0 m

N₀ (Hemisferio Sur)

10 000 000 m

E₀

500 000 m

K

0,999 6

Contenido del programa – módulos

Inicio

Al ingresar al aplicativo, se encuentra la página de inicio, en ella se puede consultar la información acerca del aplicativo y en la parte izquierda los módulos de cálculo disponibles.

Ilustración 16 Inicio

Módulo de conversión y transformación

El primer módulo disponible es el de conversión y transformación en el cual se encuentra el proceso para llevar coordenadas entre diferentes sistemas y datums. Se tienen dos modos de cálculo para este módulo (punto individual y archivo).

Ilustración 17 Tipo de cálculo conversión y transformación

En el módulo, lo primero que se debe elegir es el sistema de referencia tanto de partida (datum) como de llegada, encontrándose disponibles los datum MAGNA SIRGAS y Datum Bogotá.

Punto individual

De esta forma es posible convertir coordenadas ingresando de forma manual los puntos, es importante resaltar que la información de la parte izquierda del módulo corresponde a la información de origen y en la parte derecha la de llegada.

Cálculo

Después de haber seleccionado el Dátum de partida y de llegada, únicamente es necesario realizar la selección del sistema de coordenadas de partida y de destino, se debe aclarar que existen los mismos sistemas tanto de llegada como de partida y en cada uno de ellos se introducen y se obtienen datos de acuerdo con lo mencionado en el numeral de “Tipos de coordenadas disponibles”.

Ilustración 18 Ingreso coordenadas de entrada y destino conversión y transformación

Resultado

Ilustración 19 Resultado Conversión y trasformación

En este caso de cálculo individual, el resultado se verá reflejado en pantalla de forma inmediata en la parte derecha de la ventana de acuerdo con lo solicitado.

Ubicación del punto – mapa

Ilustración 20 Mapa del punto

Para cada cálculo que se realice en módulo de conversión y transformación, el aplicativo identificará el punto y lo graficará en el mapa indicando su respectiva posición como se muestra en la imagen.

Archivo

Este modo de cálculo dentro del módulo de conversión y transformación realiza los mismos procedimientos que en “punto individual” pero de forma masiva, este modo es útil cuando los usuarios requieren convertir y/o transformar grandes cantidades de puntos.

Ilustración 21 Modo archivo selección de tipo de coordenada, conversión y transformación

El usuario en este caso, lo único que requiere es seleccionar el tipo de coordenada de origen y de destino, asimismo, el datum respectivo para cada caso.

Ilustración 22 Formato de datos ingresado

Una vez se seleccione, en este caso, de coordenadas curvilíneas a UTM, en la derecha de la pantalla va a aparecer el formato en el cual deben ser registrados los datos en el csv de entrada, es decir los títulos que debe tener.

El archivo  .CSV de entrada debe entonces llenarse de la siguiente manera:

Ilustración 23 Archivo CSV conversión y transformación

Inmediatamente se cargue el archivo, se verán reflejados los datos cargados en pantalla:

Ilustración 24 Carga de archivo CSV conversión y transformación

Luego, al presionar en el botón “calcular”, aparecerá una ventana emergente para la descarga de los resultados, que, por defecto, se almacenará en la carpeta “descargas”.

Ilustración 25 Conversión y transformación resultado masivo

De igual forma, al igual que en el modo de cálculo individual, el aplicativo capturará los puntos ingresados y los mostrará en el mapa.

Ilustración 26 Mapa de puntos ingresados masivamente conversión y transformación

Fundamento matemático del cálculo

CONVERSIÓN DE COORDENADAS CURVILÍNEAS (GEOGRÁFICAS) A PLANAS DE GAUSS, PLANAS ORIGEN NACIONAL O PLANAS U.T.M. (UNIVERSAL TRANSVERSA MERCATOR):

Parámetros Generales de Cálculo

Parámetros del elipsoide:

Coeficientes de desarrollo en serie:

Cálculo de Variables Intermedias

Para un punto con coordenadas (φₚ, λₚ):

$$
\DeltaN = a2- b2b2 \times CP²
$$         

Arco de meridiano:

Términos de la Serie de Cálculo

Para coordenada Norte:

$$
T4 = N \times SP \times CP5\times K \times61 - 58\timesTP2+ TP4+ 270\timesET - 330\timesTP2\timesET + 445\timesET2+ 324\timesET3- 680\timesTP2\timesET2+ 88\timesET4- 600\timesTP2\timesET3- 192\timesTP2\timesET4720
$$ 

Para coordenada Este:

$$
T8 = N \times CP5\times K \times5 - 18\timesTP2+ TP4+ 14\timesET - 58\timesTP2\timesET + 13\timesET2+ 4\timesET3- 64\timesTP2\timesET2- 24\timesTP2\timesET3120
$$  

Coordenadas Planas Finales

CONVERSIÓN DE COORDENADAS PLANAS DE GAUSS, PLANAS ORIGEN NACIONAL O PLANAS U.T.M. (UNIVERSAL TRANSVERSA MERCATOR) A CURVILÍNEAS:

Proceso Iterativo para Latitud

Valores iniciales:

Iteración (hasta convergencia < 10⁻¹²):

Cálculo de Parámetros Auxiliares

Coordenadas Curvilíneas Finales

Latitud:

Longitud:

CONVERSIÓN DE COORDENADAS CURVILÍNEAS A PLANAS CARTESIANAS 

Datum

φ

λ

N

E

PP

MAGNA-SIRGAS

4°40'49,75"N

74°08'47,73"W

109 320,965 m

92 334,879 m

2 550,00 m

Bogotá

4°41'00"N

74°09'00"W

Cálculo de Transformación

Diferencias y valores medios:

$$
\phiₘ =\phi + \phi02
$$ 

Parámetros elipsoidales:

Coordenadas Cartesianas Finales

CONVERSIÓN CARTESIANAS PLANAS → CURVILÍNEAS

Cálculo Directo

Diferencias de coordenadas:

Parámetros del punto de origen:

Cálculo de Latitud

Cálculo de Longitud

Ondulación Geoidal

En este módulo, es posible realizar la obtención de la ondulación geoidal a partir de una coordenada de entrada, este módulo igualmente tiene dos modos de cálculo, individual o archivo.

Ilustración 27 Modo de cálculo ondulación geoidal

Cálculo Individual

Ilustración 28 Tipo de coordenadas ondulación geoidal

Para este modo en el módulo de ondulación, existen los mismos sistemas de coordenadas (Coordenadas curvilíneas sexagesimales, coordenadas curvilíneas decimal, Origen Nacional, Planas Cartesianas, UTM y Gauss Krüger), por lo que los requisitos y estándares de entrada y de salida de datos son exactamente los mismos presentados en el numeral de “Tipos de coordenadas disponibles”.

En este módulo únicamente requiere la selección de tipo de coordenada y coordenada de partida ya que el dato de ondulación siempre se va a presentar en metros.

Ilustración 29 Coordenadas curvilíneas ondulación geoidal

Una vez ingresados los datos, se procede a realizar el cálculo del dato.

Resultado.

El resultado se verá reflejado de forma inmediata en la parte inferior de la pantalla.

Ilustración 30 Ingreso de coordenadas ondulación geoidal

Archivo

Al igual que en el módulo de cálculos masivos para conversión y transformación, en primera medida, se requiere seleccionar el sistema de coordenadas de partida.

Ilustración 31 Tipo de coordenada archivo ondulación geoidal

Una vez seleccionado, se procede a cargar el archivo CSV según el formato que se establece o recomienda e la parte derecha de la ventana según el sistema de coordenadas seleccionado, en este caso, para curvilíneas decimal: Se debe cargar un archivo que contenga los datos de ID, Latitud y Longitud.

Ilustración 32 Formato de carga de datos ondulación Geoidal

Una vez se seleccione el archivo CSV a utilizar, se carga y automáticamente el aplicativo leerá los datos y los acomodará, generando la lectura de este.

Ilustración 33 visualización carga de archivo ondulación geoidal

Resultado

Posterior a la aplicación del botón “Calcular”, se abrirá una ventana emergente que permitirá la descarga del fichero resultado.

Ilustración 34 Resultado ondulación geoidal

Para este caso, el resultado se obtuvo de la siguiente manera:

Ilustración 35 Apertura en excel resultados ondulación geoidal

Fundamento matemático del cálculo:

El aplicativo determina la ondulación geoidal para un punto (latitud, longitud) mediante interpolación bilineal dentro de la celda correspondiente de la grilla del modelo geoidal.

Localización de la celda:Se identifican los índices (i, j) en la grilla utilizando los incrementos de latitud y longitud y los límites del archivo.

Obtención de los nodos:A partir de (i, j) se extraen las ondulaciones en los cuatro nodos de la celda: 

Nodo Nor-Oeste (NNO)

Nodo Nor-Este (NNE)

Nodo Sur-Oeste (NSO)

Nodo Sur-Este (NSE)

Cálculo de los factores de interpolación:

Interpolación bilineal:

El resultado es la ondulación geoidal estimada en el punto solicitado.

Nivelación GNSS

Punto individual

Este módulo únicamente recibe coordenadas de entrada curvilíneas sexagesimales o decimales

En este ejemplo se introduce una coordenada de tipo decimal tal como se describe en la siguiente imagen.

Ilustración 36 Tipo de coordenadas nivelación GNSS

De acuerdo con la información ingresada, en la parte derecha de la ventana, sobre el mapa se cargan los vértices de nivelación disponibles para realizar el proceso de cálculo.

Ilustración 37 Carga de puntos de referencia nivelación GNSS

El usuario, de acuerdo con su criterio, puede fijar los puntos de referencia que se utilizarán, picando sobre el punto la opción “seleccionar”.

Ilustración 38 Selección de puntos de referencia nivelación GNSS

Una vez se seleccionen los puntos que se consideran necesarios para el procedimiento, se procede a ejecutar el cálculo mediante la opción “Calcular nivelación” en el módulo de la parte izquierda.

De este modo, finalmente aparecerá la altura nivelada del punto.

Ilustración 39 Resultado nivelación GNSS

Fundamento matemático del cálculo

Donde:

hTG13 = Altura elipsoidal del punto del usuario

NTG13 = Ondulación geoidal del punto del usuario

hElipsoidalEstacion = Altura elipsoidal de la estación

NNPi = Ondulación geoidal de la estación

Ajuste por mínimos cuadrados

Vector de discrepancias:

Sistema normal:

Solución del sistema:

Vector de residuales:

Observaciones corregidas:

Donde:

L = Vector de observaciones (ΔhGPSi)

B = Matriz de diseño

P = Matriz de pesos (matriz identidad)

C = Vector constante del sistema

V = Vector de residuales

W = Vector de discrepancias

Cálculo de alturas corregidas

Altura nivelada corregida para cada punto:

Promedio de alturas corregidas:

Donde:

hNivelada_i = Altura nivelada original del punto i

L_corr_i = Corrección por mínimos cuadrados para el punto i

n = Número de puntos base seleccionados

Cálculos elipsoidales

Mediante este módulo, el usuario podrá realizar el cálculo del problema Geodésico directo e inverso

Problema Directo

En primer lugar, se accede al módulo y se selecciona la opción “directo”

Ilustración 40 Tipo de cálculo - cálculos elipsoidales

En este módulo se deben introducir los datos del punto en coordenadas curvilíneas sexagesimales, a través de las casillas, se ingresa latitud y longitud.

Ilustración 41 Problema geodésico directo coordenadas

Adicionalmente, para la ejecución del módulo, es necesario definir la distancia en metros y el azimut del punto 1 al punto 2 igualmente en grados sexagesimales.

Ilustración 42 Problema geodésico directo, distancia - azimut

Una vez se ingresan los datos se procede a presionar el botón “calcular”

Ilustración 43 barra de cálculo, problema directo

Resultados

Automáticamente, se desplegarán los resultados de las coordenadas del punto 2 en la parte inferior de la ventana:

Ilustración 44 Resultados problema directo

Problema Inverso

Para este problema, lo primero que se debe hacer es seleccionar la opción “Inverso”.

Este tipo de cálculo contrario al anterior cuenta con la posibilidad de obtener el azimut y la distancia a partir de dos coordenadas conocidas, por lo que se deben ingresar estos datos completos en la ventana con sus coordenadas sexagesimales.

Ilustración 45 Coordenadas problema Geodésico Inverso

Una vez se introduzcan estos datos, se selecciona el botón “calcular”.

Ilustración 46 Barra de cálculo problema Geodésico Inverso

Resultados.

De forma inmediata, aparecerán los resultados en pantalla en la parte inferior de la ventana

Ilustración 47 Resultados, problema Geodésico inverso

Fundamento matemático

Conversión de Grados, Minutos, Segundos a Decimal

Donde:

G = Grados

M = Minutos

S = Segundos

Conversión de Decimal a Grados, Minutos, Segundos

Valor absoluto:

Grados:

Minutos:

Segundos:

Problema Geodésico Directo (Vincenty)

Parámetros del elipsoide:

Latitud reducida:

Ángulo auxiliar:

Coeficientes:

Iteración para σ:

$$
\Delta\sigma = B \times sin\sigmax cos\sigmaₘ+ B4\times cos\sigma\times -1 + 2 \times cos2\sigmaₘ- B6\times cos\sigmaₘ\times -3 + 4 \times sin2\sigma\times -3 + 4 \times cos2\sigmaₘ
$$ 

Latitud final:

$$
\phi₂ = atan2sinU1\times cos\sigma+ cosU1\times sin\sigma\times cos\alpha12, 1 - f\times sin2\alpha+ sinU1\times sin\sigma- cosU1\times cos\sigma\times cos\alpha122
$$ 

Longitud final:

Azimut inverso:

Problema Geodésico Inverso (Vincenty)

Latitudes reducidas:

Diferencia de longitud:

Iteración para λ:

Senσ y cosσ:

Ángulo auxiliar:

Coeficiente C:

Actualización de λ:

$$
\lambda = l + 1 - C\times f \times sin\alpha\times \sigma + C \times sin\sigma\times cos\sigmaₘ+ C \times cos\sigma\times -1 + 2 \times cos2\sigmaₘ
$$ 

Cálculo de distancia:

$$
\Delta\sigma = B \times sin\sigma \times cos\sigmaₘ+ B4\times cos\sigma \times -1 + 2 \times cos2\sigmaₘ- B6\times cos\sigmaₘ\times -3 + 4 \times sin2\sigma\times -3 + 4 \times cos2\sigmaₘ
$$ 

Cálculo de azimuts

Cálculo de velocidades.

El cálculo de velocidades también tiene dos modos, el modo de punto individual y el de archivo.

Ilustración 48 Modo de cálculo, cálculo de velocidades

Punto individual.

Al igual que en los demás módulos, se dispone de todos los sistemas de coordenadas, el método de introducción en cada uno de ellos se4 realiza conforme a lo mencionado en el numeral de “Tipos de coordenadas disponibles”, para este ejemplo, se usarán las coordenadas curvilíneas sexagesimales. 

Ilustración 49 Tipo de coordenadas, cálculo de velocidades

Posterior a la introducción de las coordenadas, se debe seleccionar el modelo de velocidades a utilizar de acuerdo con el interés del usuario.

Ilustración 50 Selección de modelo de velocidades

Para obtener las velocidades, únicamente es necesario después, oprimir el botón “calcular”.

Ilustración 51 Barra de cálculo, velocidades

Resultados

El resultado de las velocidades se reflejará automáticamente en la parte inferior de la ventana

Ilustración 52 Resultado, cálculo de velocidades

Archivo

En este modo de cálculo, útil para cálculos masivos, es necesario seleccionar el tipo de coordenadas de los puntos, en este caso se seleccionaron coordenadas curvilíneas decimales.

Ilustración 53 Selección de coordenadas, archivo, cálculo de velocidades

Posteriormente, se selecciona el modelo de velocidades, de acuerdo con el interés del usuario.

Ilustración 54 Selección de modelo de velocidades en modo archivo

Luego, se carga el archivo .CSV donde se encuentran los puntos a procesar.

Ilustración 55 selección de archivo, cálculo de velocidades

El archivo se debe estructurar conforme a los encabezados según la instrucción dada en la parte derecha de la ventana.

Ilustración 56 formato de encabezado de archivo, módulo de velocidades

Una vez cargado el archivo, el aplicativo lee la información y la imprime en la parte derecha de la pantalla

Ilustración 57 visualización de información cargada, cálculo de velocidades

Ahora, solo es necesario presionar el botón “calcular”.

Ilustración 58 Barra de cálculo, velocidades

Resultados

Una vez se seleccione la opción “calcular”, automáticamente se abrirá una ventana emergente con el archivo de salida, el cual por defecto se guardará en “descargas”, lo cual es posible editar, antes de realizar el guardado final.

Ilustración 59 Descarga de resultados, cálculo de velocidades

Finalmente, a través de excel o un editor de texto es posible abrir el resultado, el cual se presenta de la siguiente forma:

Ilustración 60 visualización en excel de resultados, cálculo de velocidades

Fundamento matemático del cálculo

Para este módulo, el insumo más importante es el modelo de velocidades, usándose en cada caso según aplique, el modelo VEMOS de SIRGAS seleccionado por el usuario.

El cálculo se basa en:

Interpolación por Distancia Inversa Ponderada (IDW)

Fórmula general del IDW:

Forma expandida:

Donde:

V = Valor interpolado en el punto deseado (velocidad SN o WE)

vᵢ = Valor conocido de velocidad en la estación i

dᵢ = Distancia desde el punto objetivo al punto i

n = Número de estaciones utilizadas para la interpolación

Cuando la distancia es cero:

El sistema realiza previamente las conversiones de coordenadas necesarias utilizando las funciones y fórmulas definidas en el módulo de conversión y transformación, dependiendo del tipo de coordenada ingresada.

Teniendo en cuenta los valores del modelo de velocidades VEMOS.

Ilustración 61 Grilla de valores modelo VEMOS

De las cuatro esquinas (NW, NE, SW, SE) de cada celda se conoce la latitud $$
\phi
$$, longitud $$

$$, velocidad sn (Vsn) y velocidad we (Vwe).

Para determinar los valores Vsn y Vwe del punto se deben realizar 2 interpolaciones:

Una para determinar el valor de Vsn del punto (Vsnp)

Otra para determinar el valor de Vwe del punto (Vwep)

Para el punto P se conoce: 

Latitud    = $$
\phiP
$$

Longitud = $$
P
$$

Ilustración 62 Esquinas cercanas al punto a estimar

Encontrando las esquinas Noroeste (NW), Noreste (NE), Suroeste (SW) y Sureste (SE), con sus datos conocidos respectivamente.

Con los valores obtenidos se determina la distancia geodésica entre el punto P y cada una de las esquinas de la celda.

Distancia del punto P a la esquina NW = D1

Distancia del punto P a la esquina NE = D2

Distancia del punto P a la esquina SW = D3

Distancia del punto P a la esquina SE = D4

En la tercera columna del modelo de velocidades se encuentra el valor de Vsn para cada nodo de la cuadrícula, en la cuarta columna se encuentra el valor de Vwe, por lo que se obtiene:

El valor de la velocidad sur-norte para las esquinas NW, NE, SW, SE VsnNW, VsnNE, VsnSW, VsnSE.

El valor de la velocidad oeste-este para las esquinas NW, NE, SW, SE VweNW, VweNE, VweSW, VweSE.

Finalmente se determinan las velocidades para el punto

NOTA: En el caso en que el Modelo de Velocidades no contenga datos para las cuatro esquinas de la celda definida, de acuerdo a la posición geográfica del punto, se realizará el cálculo de Vsnp y Vwep con los datos de las esquinas existentes (mínimo una esquina). Los términos de la esquina donde no existan datos no se incluirán en las formulas (1) y (2) tanto en el numerador como en el denominador.

Cambio de época

En este módulo se presentan dos tipos de cálculo, punto individual y archivo.

Punto individual

Lo primero que se debe hacer en este módulo de cálculo es introducir la época de rastreo en la parte izquierda y en la parte derecha, la época de referencia a la que se desee llevar el punto

Ilustración 63 Selección de épocas de rastreo y referencia, cambio de época

Posteriormente, se introducen las coordenadas del punto en formato curvilíneo decimal.

Ilustración 64 Selección e introducción de coordenadas, cambio de época

Resultado

Finalmente, de forma automática, posterior a seleccionar el botón “calcular” se reflejará el resultado en pantalla junto con los parámetros del modelo seleccionado.

Ilustración 65 Resultado, cambio de época

Archivo

Para la obtención de cambio de época en archivo, es necesario seleccionar el tipo de coordenada de partida, asimismo se deben diligenciar las fechas de rastreo y de referencia.

Ilustración 66 selección de tipo de coordenadas y archivo, cambio de época

Ahora, de acuerdo con las indicaciones presentadas como formato en la parte derecha de la ventana, se estructura y se carga el archivo.

Ilustración 67 Formato sugerido de archivo, cambio de época

Una vez cargados los datos, el aplicativo los lee y los imprime en la parte derecha de la ventana.

Ilustración 68 visualización de datos cargados, cambio de época

Ahora únicamente es necesario presionar el botón “calcular”

Ilustración 69 Barra de cálculo, cambio de época

Resultado

Al igual que en los anteriores modos de cálculo masivo, se abre una ventana emergente en la cual es posible seleccionar la ubicación del archivo que se descarga con el resultado.

Ilustración 70 Resultado de archivo, cambio de época

De esta forma, al abrir el archivo descargado, se obtienen los resultados de cambio de época de la siguiente manera:

Ilustración 71 Visualización del resultado masivo, cambio de época

Fundamento matemático del cálculo

Conversión de Coordenadas Geodésicas a Cartesianas (ECEF)

Radio de curvatura primario vertical:

Coordenadas cartesianas:

Donde:

φ = Latitud del punto

λ = Longitud del punto

h = Altura elipsoidal (h = 0 en este caso)

a = Semieje mayor del elipsoide

e² = 2f - f² = Primera excentricidad cuadrada

f = Achatamiento del elipsoide

Conversión de Velocidades Locales a Cartesianas (ECEF)

Matriz de transformación:

Forma expandida:

Cálculo del intervalo de tiempo:

Conversión de milisegundos a años:

Desplazamiento Espacial por Intervalo de Tiempo

Coordenadas actualizadas:

Desplazamiento Total Acumulado

Suma de todos los aportes de modelos:

Donde:

i = Modelo individual aplicable en el rango temporal

n = Número total de modelos aplicados

Δt_i = Intervalo de tiempo cubierto por cada modelo i

El sistema aplica secuencialmente cada modelo de velocidad en sus respectivos rangos temporales, acumulando los desplazamientos para obtener la posición final en la época destino.

Transformación de ITRF

Este módulo permite realizar una transformación de puntos entre diferentes marcos de referencia ITRF, para este último módulo, también existen dos modos de cálculo, conjunto de puntos y punto individual.

Ilustración 72 Modo de cálculo, transformación de ITRF

Punto individual

Para este modo de cálculo es necesario seleccionar en primera medida el ITRF de partida y el de llegada. En el ejemplo se está realizando la conversión de ITRF2014 a ITRF2020.

Ilustración 73 Selección de ITRF de partida y llegada, punto individual

En este modo de procesamiento para este módulo, únicamente se permite la introducción de coordenadas geocéntricas (X, Y, Z).

Ilustración 74 Introducción de coordenadas, transformación del ITRF

Una vez se introducen las coordenadas, se procede a ejecutar la conversión a través del botón “Procesar coordenadas”

Ilustración 75 Barra de cálculo, transformación del ITRF

Resultado

Automáticamente se imprime el resultado en el ITRF de destino en la parte derecha de la ventana tal como se muestra en la siguiente imagen.

Ilustración 76 Resultado, transformación del ITRF

Archivo (Conjunto de puntos)

Para realizar la conversión de puntos entre diferentes ITRF de forma masiva, igualmente es necesario realizar la selección de ITRF de partida y de destino

Ilustración 77 Selección de ITRF, modo archivo

Posteriormente se realiza la carga del archivo 

Ilustración 78 Carga de archivo, transformación ITRF

Para hacer una pre visualización de la carga de puntos, se selecciona el botón “visualizar datos” a lo cual se abre una ventana emergente con los datos ingresados.

Ilustración 79 Visualización de datos cargados, transformación del ITRF

Luego, se procede a calcular los datos por medio del botón “Procesar archivo”

Ilustración 80 Barra de cálculo, transformación del ITRF

Luego, al igual que en los módulos de cálculo presentados anteriormente, es posible descargar el archivo procesado a través de la opción “Descargar CSV”

Ilustración 81 Descarga de resultados, transformación de ITRF

Fundamento matemático del cálculo

Transformación de Coordenadas entre Marcos de Referencia ITRF

Fórmula general de transformación:

Forma expandida:

En notación matricial:

Donde:

[X₁, Y₁, Z₁] = Coordenadas cartesianas en el ITRF de partida

[X₂, Y₂, Z₂] = Coordenadas cartesianas en el ITRF de destino

[Tₓ, Tᵧ, Tᵢ] = Componentes de traslación en milímetros (p1, p2, p3)

[Rₓ, Rᵧ, Rᵢ] = Componentes del vector de rotación expresadas como tasas (radianes por año o radianes acumulados)

Proceso de Transformación

Selección de parámetros:

Los parámetros de transformación (Tₓ, Tᵧ, Tᵢ, Rₓ, Rᵧ, Rᵢ) son específicos para cada par ITRF

Se obtienen de modelos oficiales según el marco de referencia de partida y destino

Aplicación de la transformación:

Precisión de resultados:

Los parámetros de transformación (traslaciones y rotaciones) son proporcionados por el IERS (International Earth Rotation and Reference Systems Service) y varían según los marcos de referencia ITRF específicos que se estén transformando.

FAQ

1. ¿Qué es el MAGNA SIRGAS PRO 7?

Es una aplicación desarrollada por el IGAC para realizar conversiones, transformaciones y cálculos geodésicos dentro de los marcos de referencia oficiales de Colombia.

2. ¿Qué módulos incluye el software?

Conversión y transformación de coordenadas

Cálculo de ondulación geoidal

Nivelación GNSS

Problema directo e inverso (Vincenty)

Cálculo de velocidades de desplazamiento cortical

Cambio de época

Transformación entre marcos ITRF

3. ¿Puedo procesar archivos de forma masiva?

Sí, la mayoría de módulos permiten procesamiento por lotes mediante archivos CSV con formatos predefinidos.

4. ¿Qué sistemas de coordenadas soporta?

Coordenadas curvilíneas (sexagesimales y decimales)

Coordenadas geocéntricas (X, Y, Z)

Origen Nacional

Coordenadas Planas Cartesianas

UTM

Gauss Krüger

5. ¿El software requiere conexión a internet?

Solo para funciones que dependen de servicios en línea (como visualización de mapas o descarga de modelos actualizados). Los cálculos principales se realizan de forma local.

6. ¿Los resultados tienen validez oficial?

Los resultados se basan en modelos y parámetros oficiales, pero la validación final para trámites o proyectos específicos es responsabilidad del usuario.

7. ¿Cómo actualizo el software o los modelos geodésicos?

Las actualizaciones se publicarán a través de los canales oficiales del IGAC. Se recomienda verificar periódicamente la versión del software y los modelos utilizados.

8. ¿Dónde encuentro los formatos para archivos CSV?

Cada módulo incluye en su interfaz un ejemplo del formato esperado para los archivos de entrada.

9. ¿El software es gratuito?

Sí, el software se distribuye de forma gratuita por el IGAC como parte de los servicios de la Red Geodésica Nacional.

10. ¿Qué hago si encuentro un error o tengo una sugerencia?

Puede reportarlo a través de los canales de soporte del IGAC o mediante el portal oficial de la Red Geodésica Nacional.

11. ¿Existe alguna plantilla o indicación para realizar el cargue de información masiva?

Cuando el usuario seleccione el tipo de coordenada a utilizar en el módulo de cálculo de archivo para cualquiera de las funcionalidades, se reflejará en pantalla un cuadro indicador con las columnas sugeridas como guía para la estructura del archivo.

Adicionalmente en el contenido del programa, se almacena la carpeta denominada Plantillas, en la cual se encuentran los formatos sugeridos de apoyo para el usuario.

TÉRMINOS Y CONDICIONES DE USO – MAGNA SIRGAS PRO 7

Consideraciones para su uso

Uso del software:

El uso del aplicativo MAGNA SIRGAS PRO 7, sus módulos de cálculo y los resultados obtenidos se realiza bajo la entera responsabilidad del usuario.

El IGAC no se hace responsable por pérdidas, daños o perjuicios derivados del uso, interpretación o aplicación de los resultados generados por el software.

Responsabilidad sobre los resultados:

La calidad y precisión de los resultados dependen de la correcta selección de parámetros, sistemas de referencia y calidad de los datos de entrada.

El software ofrece herramientas de conversión, transformación y cálculo basadas en modelos y fórmulas oficiales; sin embargo, la validación final de los resultados para aplicaciones críticas es responsabilidad del usuario.

Dada la naturaleza de los cálculos geodésicos, el IGAC no garantiza la idoneidad de los resultados para aplicaciones específicas que requieran precisiones superiores a las establecidas en los estándares nacionales.

Datos y modelos utilizados:

Los modelos geoidales, de velocidades y transformación incluidos en el software corresponden a versiones oficiales publicadas por el IGAC o SIRGAS.

El IGAC puede actualizar o modificar los modelos y parámetros del software sin previo aviso, de acuerdo con la evolución de los marcos de referencia.

Disponibilidad y actualizaciones:

El IGAC podrá suspender temporalmente el acceso al software o a sus servicios cuando se requieran labores de mantenimiento, actualizaciones técnicas o por cualquier circunstancia fuera del control de la entidad.

No se garantiza la disponibilidad continua del software ni la compatibilidad con todos los sistemas operativos o dispositivos.

Uso indebido:

Está prohibida la redistribución, modificación o ingeniería inversa del software sin autorización expresa del IGAC.

Cualquier venta o comercialización del software o de servicios basados en él no se encuentra autorizada.

Aceptación expresa:

Al instalar y utilizar el software MAGNA SIRGAS PRO 7, el usuario reconoce haber leído, comprendido y aceptado estos Términos y Condiciones.

