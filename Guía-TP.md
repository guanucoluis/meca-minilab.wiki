# Introducción
El objetivo del Trabajo Práctico es lograr armar una placa electrónica con diferentes tipos de componentes y a su vez montar las mismas en una base que servirá como plataforma de trabajo para otras materias de la Carrera. En esta Wiki se realizarán recomendaciones para alcanzar el armado de la placa para quienes nunca hayan realizado el montaje de dispositivos electrónicos en una placa (PCB) comercial. 

# Requerimientos previos
Lo primero es disponer de todos los componentes que se encuentran en listados en este [PDF](https://github.com/guanucoluis/meca-minilab/blob/main/board/BOM/BOM_minilab.pdf). Seguramente debe disponer de algunos de los materiales. Para aquellos que nunca hayan comprado, el documento tiene imágenes de referencia para comprar los elementos correctos. Además de los componentes debe contar con las herramientas ya utilizadas en las primeras prácticas:
* Soldador 
* Estaño
* Alicate
* Pinza
* Cinta de desoldar

Por último, es fundamental que genere un espacio de trabajo con buena iluminación, ventilación y liberado de cualquier objeto que no sea parte de la actividad. No se recomienda realizar soldaduras en lugares donde existan objetos inflamables. Lo ideal es disponer de pedazo de goma/caucho para aislar la mesa de posibles quemaduras. 

# Soldadura de componentes 
Podría comenzar a realizar las soldaduras sobre la placa sin más reparo pero vamos a recomendar algunas cuestiones que seguramente les puede servir a quienes no tienen experiencia.
## Montaje de placa en base
Se recomienda montar la placa en una base para el proceso de soldadura. Esto implica que no necesariamente se debe utilizar un acrílico o madera que sí se pide en la presentación final del TP. Se podría utilizar cualquier cartón o madera reutilizada con un espesor entre 5mm a 10mm. Se utiliza los tornillos y separadores plásticos para montarlo en la base elegida. A continuación se muestran dos imágenes de referencia:

<img src="https://media.istockphoto.com/photos/high-technology-and-modern-automatic-robot-for-pcb-assembly-machine-picture-id1128922698" width="425" height="295">

<img src="https://http2.mlstatic.com/D_NQ_NP_2X_873889-MLA50248391230_062022-F.webp" width="425" height="295">

La primera imagen es una placa montada en un proceso de soldadura automática e industrial. Mientras que la segunda imagen es una herramienta comercial de bajo costo para fijar placas electrónicas. Aquí se deja el enlace del producto en [MercadoLibre](https://articulo.mercadolibre.com.ar/MLA-708358035-soporte-regulable-soldador-placa-plaqueta-robusto-lujo-zd11e-_JM).

## Orden de soldadura
* Ubicar y soldar los componentes de menor tamaño y que se encuentren lo más cercanos al plano de la placa. Por ejemplo, los cables-puente y los resistores axiales ubicados en forma horizontal deberían ser soldados antes que los capacitores electrolíticos verticales. Soldar los conectores header macho/hembra entre los últimos elementos. Así también, considerar soldar el potenciómetro en último lugar. 
* Planificar qué grupo de elementos se van a soldar. Sí elige soldar resistores, opte por hacer un seguimiento de cuales está soldando y terminar de ubicarlos a todos para luego seguir con otro elemento. 
* Se recomienda cortar y presentar los conectores hembras antes de soldar. Se comparte el siguiente [vídeo](https://www.youtube.com/watch?v=pPy3J7Cg0Ww) como una guía para cortar los conectores ya que las tiras vienen, en general, de 40 pines. 
