== Generar labels y atlas ==

Como se comentaba en el apartado [[recon-all]], del preprocesado Freesurfer se obtienen los valores estructurales para cada uno de los vértices del grid creado en base a la segmentación de la materia blanca y la superficie pial. Una vez obtenidos estos valores, se aplica el atlas Destrieux y Desiklan para obtener medidas estructurales de regiones concretas del cerebro. Sin embargo, una de las ventajas que nos ofrece Freesurfer es que los valores estructurales están calculados en base a los vértices del grid y por tanto esto nos permite aplicar otras regiones u otros atlas a los datos obtenidos. No obstante, aunque esto suene maravilloso es necesario ejecutar un par de pasos para poder aplicar labels personalizadas a los datos de Freesurfer.

Como es esperable que nuestro atlas o label este definido en volumen, debemos tener en cuenta que Freesurfer trabaja en superficie, por tanto nuestro primer objetivo va a ser llevar nuestra label o atlas a dicha dimensión. Para esto freesurfer utiliza distintas funciones que se incluyen en el proceso de recon all. Sin embargo, esta migración a superficie requiere la segmentación de materia blanca que como podéis comprender no es posible hacer en un atlas o un label, por tanto vamos a necesitar darle una guía a nuestra imagen para poder migrar a superficie. Para empezar este proceso necesitaremos el template o sujeto (T1) en el cual se ha definido el label o atlas y la ROI o el atlas en formato de imagen .nii o cualquier otro formato compatible, en el cual figure la segmentación del cerebro con máscaras que tienen un valor determinado para cada región (29=Insula izquierda, 1=giro precentral izquierdo, etc.). A continuacion vamos a realizar un recon all en el template o sujeto donde se calculó la ROI o el atlas (con sus respectivas 8 horas de proceso). El siguiente paso será migrar nuestro atlas o ROI a la superficie siguiendo el modelo que recon all generó en nuestro template/sujeto. Para ello se debe ejecutar el siguiente comando:

 >>''mri_vol2surf --src “ruta hasta la imagen” /Atlas.nii --regheader MNI (nombre de sujeto empleado en el recon all del template) --projfrac 0.5 --hemi lh/rh --out'' 
 ''“ruta donde quieras tener el atlas en superficie/(lh o rh)Atlas.mgh”''

- Ten en cuenta que FreeSurfer trabaja con hemisferios separados, si tu región o atlas está en ambos hemisferios genera una imagen en el hemisferio izquierdo con –hemi lh y otro en el derecho con –hemi rh

Una vez que tengas el atlas/label registrado en la superficie necesitas generar los labels de forma individual en formato ''.label'' . Para ello vamos a emplear el comando mri_cor2label con la opción de superficie:
 >>''mri_cor2label --i “ruta hasta el atlas en superficie”/(lh o rh)Atlas.mgh --surf MNI lh/rh --id X --l “ruta donde quieras que se genere el label”/Insula_lh.label''
[[Archivo:Colorlut.JPG|900x1600px|miniaturadeimagen|derecha|Tabla de texto donde figura el ID de cada label en el atlas así como la combinación de colores asociados a esa ID]]

* En la opción –surf deberás indicar la carpeta del sujeto template donde definiste la ROI/atlas y elegir el hemisferio donde se localizará tu label
* En el ID debes marcar que valor en tu atlas corresponde a tu label, si trabajas con una ROI este será 1 y si es un atlas puedes mirar qué valor tiene cada una de las labels. Si quieres pasar el atlas entero deberás ejecutar este comando una vez por cada label

Finalmente, si estas generando un atlas vamos a reagrupar todos los archivos .label generados anteriormente y un archivo de texto con los nombres, orden y color de cada región para construir un archivo .annot que resuma todos estos datos en un atlas que FreeSurfer pueda aplicar a los datos procesados. Ten en cuenta que solo podrás incluir regiones de un mismo hemisferio, en caso de querer hacerlo para ambos hemisferios tendrás que hacer 2 atlas distintos. Para redactar el archivo de texto puedes copiar el formato de la tabla que usa Freesurfer, la cual encontraras en la raíz de la carpeta de freesurfer con el nombre FreeSurferColorLUT.txt. En este texto tendrás que indicar tanto el nombre de la región como la cantidad de rojo, verde y azul que tendrá dicha región.

Finalmente, una vez redactada tu tabla, puedes emplear el siguiente comando para generar tu atlas.

 >>''mris_label2annot --s MNI(Nombre del sujeto donde has generado las etiquetas y donde se generara el atlas) --h rh (hemisferio) --ctab'' 
 ''“ruta hasta la tabla de ROIs que has generado”/AALColorLUT2_rh.txt --a AAL_rh (nombre con el que se generara el atlas)'' 
 ''--l “ruta hasta la ROI nº1”/Angular_rh.label --l “ruta hasta la ROI nº2”/Calcarine_rh.label --l “ruta hasta la ROI nº3”/Caudate_rh ………….'' 
 ''--nhits nhits.mgh.''
Antes de lanzarlo es importante tener en cuenta 2 cosas:
* 2 regiones no pueden tener la misma combinación de colores, aunque sea sutil debe existir alguna diferencia. 
* El orden en el que insertes las ROI en tu código debe ser el mismo que seguiste al crear el archivo de texto.
 
Una vez finalizado se habrá generado un archivo .annot en la carpeta labels del sujeto seleccionado

== Editar una label o atlas ==

Cuando hayas generado tus ROIs o atlas en superficie es bastante probable que si las examinas no te acabe de convencer lo que se ha generado. Si este es el caso te va a tocar mancharte las manos y retocar las regiones creadas y aquí te voy a enseñar como visualizarlas y editarlas si fuese necesario.

Primero cargamos nuestro sujeto en TkSurfer con el siguiente comando 

 >>''--tksurfer MNI(sujeto donde hayas generado tu atlas) rh inflated(imagen inflada del hemisferio que elijas) -overlay nhits.mgh -fthresh 1.5'' 

Una vez dentro de TkSurfer vamos a File-->Label-->Load label (ROI)/Import Annotation (atlas) y seleccionamos la región o atlas creados. Para poder manejarnos en este entorno tienes que tener en cuenta unas nociones básicas. En primer lugar puedes ver las ROI rellenadas o con los bordes (0), alternar entre vista en superficie (1) materia blanca (2) y pial (3) para observar mejor donde está empezando y acabando tu ROI, probablemente en la forma inflada no te orientes igualmente (suponiendo que tienes idea de neuroanatomía). Por otro lado puedes girar tu imagen en los distintos planos para ver las caras mediales o inferiores (4) y puedes cambiar el ángulo de rotación que estará por defecto en 90º (5). También puedes desplazar la imagen hacia la derecha, izquierda, arriba o abajo usando las flechas (6) y aumentar o disminuir el tamaño de la imagen para poder seleccionar con más precisión algunos detalles (7). En la esquina inferior derecha podrás observar la región a la que pertenece el vértice donde se sitúa tu puntero. 

[[Archivo:Interfaztksurfer1.jpeg|430x700px|miniaturadeimagen|derecha|0. labels coloreadas, 1. imagen inflada, 2. superficie materia blanca, 3. superficie pial, 4 rotaciones en los distintos planos, 5. grados de rotación, 6. flechas de movimiento, 7. zoom, 8. cerrar una selección, 9. rellenar la selección, 10. eliminar la selección]]

Una vez cargadas las regiones para editar debes hacer una serie de clicks izquierdos a lo largo de la superficie, delimitando una región concreta que vayas a modificar. Una vez realizados estos clicks puedes generar una superficie cerrada en el botón Make closed path (8). A continuación seleccionamos dentro de la región acotada hasta que el borde pase de rojo a amarillo. Es importante hacer hacer click dentro de la región y no fuera ya que si no podemos hacer los cambios en el resto del cerebro en lugar de en la región seleccionada. Por otro lado, si la selección esta justo en el borde tampoco vamos a apreciar los cambios. Una vez seleccionada la región vamos a Custom Fill (9) y en la ventana emergente debemos seleccionar la opción Up to and including paths y primero borramos todas las regiones implicadas en la selección que hemos hecho (en nuestro caso frontal superior y frontal medial). Examinamos que no haya ningún rastro de ninguna otra. Para ello en la sección Action seleccionamos Remove from label y elegimos la región en la pestaña desplegable que está en la parte de abajo y pulsamos el botón Fill. Finalmente seleccionamos la opción Add to existing label y elegimos la región a la cual queramos añadir nuestra selección, en este ejemplo frontal superior. Para deshacer la selección pulsando Remove selected path (10). Si te equivocas a la hora de hacer los clicks para determinar la región puedes ir a Edit-->Unmark all vértices y desmarcaras todos los clicks realizados. Si tienes mucha paciencia y mañana acabaras dejando algo perfilado y decente como el AAL que ya tenemos creado. 

* Para evitar desgracias ve guardando tu progreso poco a poco: File-->Label-->Save Selected Label (ROI)/Export Annotation (atlas)


[[Archivo:Editinglabels.JPG|800x1600 px|miniaturadeimagen|centro|Cambios en la edición de labels]]

== Redimensión de Superficies, Labels y Atlas ==

Una vez cuentes con un label o atlas definido en un sujeto o template concreto te será útil transformar estas superficies y llevarlas al espacio sujeto de cada individuo, ya que FreeSurfer trabaja en este espacio. Para ello puedes emplear el siguiente comando:
 >''>mri_surf2surf --s fsaverage (sujeto o template en el que esta definida tu superficie) --trgsubject elGranBerto (sujeto a cuyo espacio quieres redimensionar tu superficie)'' 
 ''--hemi (hemisferio) --sval-annot /usr/local/freesurfer/subjects/fsaverage/rh.myAAL.annot (ruta hasta el atlas definido) --tval /usr/local/freesurfer/subjects/elGranBerto/label/rh.myAAL.annot'' 
 ''(ruta donde quieres guardar tu superficie redimensionada)'' 
* Después del flag --sval, solo se necesita -annot si se está redimensionando un atlas.
* Puedes emplear este comando para redimensionar cualquier otro tipo de superficies que encontraras en la carpeta surf o label de tus sujetos de FreeSurfer

== Volumetría de Materia Blanca ==

A lo largo del procesamiento automático de FreeSurfer se realiza una segmentación de la materia blanca en función de los atlas que maneja este programa, creando una imagen llamada wmaseg.mgz de la cual se pueden extraer los datos volumétricos. Sin embargo, estas segmentaciones se realizan en volumen y no en superficie, por tanto no podremos utilizar los datos calculados en el [[recon-all]] del sujeto si queremos aplicar otras labels distintas a las utilizadas por FreeSurfer. De este modo, vamos a segmentar la materia blanca en función de los labels o atlas creados. Para ello puedes emplear el siguiente comando, pero ten en cuenta que tendrás que hacerlo sujeto a sujeto:
 >>''mri_aparc2aseg --s elGranBerto --labelwm --hypo-as-wm --rip-unknown --volmask --o /usr/local/freesurfer/subjects/elGranBerto/mri/wmmyAAL.mgz (ruta donde quieres generar tu volumen segmentado)''
 ''--annot myAAL (nombre de tu atlas sin indicar hemisferio ni el .annot, lo buscará automáticamente en la carpeta label del sujeto)''
De este modo, vas a mapear los labels de tu atlas mediante una segmentación automatica de volumen, encontrando cada voxel marcado como cortex y asignándolo en el label del vertex cortical más próximo. Si se emplea el flag --labelwm --hypo-as-wm realiza además una proyección de estos labels a la máteria blanca. El resultado de este proceso será un volumen segmentado con las siguientes características:
* En función de los IDs de tu atlas (p.e ínsula = 40) se generarán segmentaciones de la corteza con el ID 10'''ID''' y 20'''ID''' para el hemisferio izquierdo y derecho respectivamente (p.e insula = 40 --> ctx-ínsula_lh = 1040 y ctx-ínsula_rh = 2040)
* En función de los IDs de tu atlas (p.e ínsula = 40) se generarán segmentaciones de la materia blanca con el ID 30'''ID''' y 40'''ID''' para el hemisferio izquierdo y derecho respectivamente (p.e insula = 40 --> wm-ínsula_lh = 3040 y wm-ínsula_rh = 4040)

Para poder visualizarlos correctamente deberás crear una tabla de IDs ColorLut tal y como se indicaba en el apartado '''Generar labels y atlas''' donde figure cada ID creada según lo explicado y una combinación de colores para dicha ID. Puedes usar como ejemplo la tabla creada para la materia blanca del AAL que tenemos en el Drive del laboratorio Virtual Machines/Archivos/fsaerage_atlas/wmAALColorLut.txt

== Extracción de datos FreeSurfer ==
'''<big>Generar archivos .stats</big>'''

Una vez dispongas de las superficies calculadas por el [[recon-all]] (volumen, thickness, curvature, etc.) y las segmentaciones (materia blanca, labels o atlas) para cada sujeto vamos a extraer estos datos en un archivo de texto para poder leerlos fácilmente. En el caso de que estés interesado en las segmentaciones automáticas de FreeSurfer no necesitarás seguir estos pasos, ya que se realizan dentro del [[recon-all]]. Para extraer los datos estructurales de superficie (volumen, curvatura, grosor cortical...) utilizando un label o atlas (annotation) creados por ti mismo debes emplear el siguiente comando:
 
 >>''mris_anatomical_stats -a /usr/local/freesurfer/subjects/elGranBerto/label/rh.myAAL.annot (ruta hasta el archivo con las segmentaciones en el espacio sujeto) -f'' 
 ''/usr/local/freesurfer/subjects/elGranBerto/stats/rh.myAAL.stats (ruta donde deseas guardar el archivo .stats con los datos estructurales del sujeto) -b elGranBerto rh (hemisferio)''

* Si deseas emplear un label en lugar de un atlas cambia el flag -a por -l seguido de la ruta hasta el archivo .label

Por otro lado, si quieres extraer las segmentaciones en volumen para la materia blanca o la materia gris cortical vas a necesitar la imagen segmentada creada a través del proceso descrito en '''Volumetría de materia blanca''' y la tabla ColorLut de IDs indicada en este mismo apartado. Antes de empezar debes tener en cuenta que en función de los IDs que figuren en tu tabla se computarán unos volúmenes u otros. Si quieres calcular solamente el volumen de materia blanca a partir de esta segmentación será suficiente con que tu tabla cuente con IDs y combinaciones de colores para la segmentación de materia blanca, ya que si añades los IDs de la segmentación cortical también extraerá estos valores en el archivo .stats. Para obtener estos valores introduce el siguiente comando:

 >>''mri_segstats --seg /usr/local/freesurfer/subjects/elGranBerto/mri/wmmyAAL.mgz (ruta hasta la imagen segmentada creada en el apartado '''Volumetría de materia blanca''')'' 
 ''--ctab /home/neuroimage/fsl/FreeSurfer/wmAALColorLUT.txt (ruta hasta la tabla de IDs) --sum /usr/local/freesurfer/subjects/elGranBerto/stats/wmmyAAL.stats (ruta donde guardarás el archivo .stats)''
 ''--pv /usr/local/freesurfer/subjects/elGranBerto/mri/norm.mgz --excludeid 0 --brainmask /usr/local/freesurfer/subjects/elGranBerto/mri/brainmask.mgz --in /usr/local/freesurfer/subjects/elGranBerto/mri/norm.mgz'' 
 ''--in-intensity-name norm --in-intensity-units MR --subject elGranBerto --surf-wm-vol --etiv''

'''<big>Creación de tablas</big>'''

Recordemos que Freesurfer cuenta con sus propias etiquetas, obteniendo resultados que se basan en el atlas Desiklan y Destrieux y por otro lado nosotros podemos generar nuestras propias segmentaciones. Para poder extraer los valores estructurales de dichas segmentaciones podemos irnos a la carpeta stats de cada sujeto donde encontraremos los resultados del procesamiento para cada sujeto. Claro que eso implicaría ir sujeto por sujeto y si tu muestra es medio decente esto implica mucho trabajo. Por fortuna para ahorrarnos tiempo y esfuerzo existe a tu disposición una serie sencilla de comandos que extraerán todos los datos de cada participante en una sencilla tabla que podrás exportar a Matlab, Excel o SPSS directamente. Para obtener los datos corticales puedes utilizar el siguiente comando:
 >> ''aparcstats2table --subjects ElGranBerto myLittleBru MrTin AlbertoNeb (lista de los sujetos cuyos datos quieras agrupar) --hemi lh/rh  --parc myAAL (nombre de tu segmentación sin el hemisferio ni el .annot)''
 ''--meas curvind (medida deseada) --tablefile /home/neuroimage/fsl/stats/rh_curvindAAL.txt (ruta donde deseas guardar tu tabla)''

* --meas = Aquí puedes elegir la medida representada en la tabla que puede ser '''area, volumen. thickness, thicknessstd, meancurv, gauscurv, foldind, curvind'''
* Si no añades el flag --parc realizara la extracción de datos en base a las segmentaciones automáticas de FreeSurfer.

Para obtener los valores de materia blanca y de la materia gris en regiones subcorticales deberás ejecutar el siguientes comando: 
 >>''asegstats2table --subjects ElGranBerto myLittleBru MrTin AlbertoNeb --meas volume --tablefile aseg_stats.txt''

* Para obtener los resultados de materia blanca segmentada automaticamente por FreeSurfer basta con añadir --stats wmparc.stats antes de --tablefile
* Si quieres emplear tu propia segmentación de materia blanca sustituye --subjects ElGranBerto myLitleBru MrTin AlbertoNeb por -i seguido de la ruta hasta el archivo .stats de cada sujeto (por ejemplo (-i /usr/local/freesurfer/subjects/elGranBerto/stats/wmmyAAL.stats -i /usr/local/freesurfer/subjects/myLittleBru/stats/wmmyAAL.stats etc.)

Exportar a Matlab será extremadamente sencillo con la función readtable, sin embargo leer estas tablas en Excel y SPSS tiene un pequeño problema ya que los decimales estarán indicados con “.” y no como “,” que les gusta a estos programas. La solución es irte a notepad + y reemplazar todos los puntos por comas. Casi todos los datos (grosor, curvatura etc) pueden pasarse directamente a la estadística, sin embargo los datos puramente volumétricos deben ser corregidos por volumen intracraneal, un dato que encontrareis dentro de estas tablas. La corrección es tan sencilla como dividir el volumen de un área en concreto por el volumen intracraneal del sujeto. Ten en cuenta que existen otras correcciones de volumen que son mejores que esta.
