Configuración
======

## ["botón del minimapa"]
Esta opción se puede utilizar para ocultar el botón del minimapa de pfQuest.  
Default=1

## ["método de seguimiento"]
El método actual determina qué misiones deben mostrarse y seguirse automáticamente.  
Default=1
1. Mostrar todas las misiones
2. Mostrar misiones en seguimiento
3. Selección manual (botón «Mostrar»)
4. Desactivar todas las misiones

## ["todos los encargados de misiones"]
Si se selecciona, esta opción consultará a todos los encargados de misiones y los mostrará en el mapa.  
Default=1

## ["mostrar nivel bajo"]
Si se selecciona `todos los encargados de misiones`, esta opción puede utilizarse para ocultar del mapa las misiones de nivel bajo. Si se establece en `1`, no se aplica ningún filtro.  
Default=1

## ["mostrar identificadores"]
Si se selecciona, los botones de resultados del navegador y las descripciones emergentes de los nodos en los mapas mostrarán el ID de la unidad, el objeto, el elemento o la misión.  
Default=0

## ["dadores de misiones actuales"]
Si se selecciona, los PNJ u objetos que marcan el final de una misión aparecerán en el mapa para las misiones activas.  
Default=1

## ["nodos en el minimapa"]
Si se selecciona, se mostrarán los nodos en el minimapa.

Default=1

## ["actualización del minimapa"]
Controla la frecuencia con la que se reposicionan los marcadores del minimapa durante el movimiento. `smooth` mantiene el comportamiento original de alta frecuencia de actualización y es la opción predeterminada. `balanced` reduce las actualizaciones en niveles de zoom más amplios. `performance` las reduce aún más en zonas densas o en hardware de menor rendimiento.
Default="smooth"

## ["botones del registro de misiones"]
Si se selecciona, en el registro de misiones aparecerán botones para mostrar, limpiar y restablecer los nodos. 

Default=1

## ["menú del mapa mundial"]
Si se selecciona, aparecerá un menú desplegable en el mapa del mundo para elegir el `método de seguimiento`. 

Default=1

## ["mapa mundial transparente"]
This option represents the transparency of worldmap nodes. Can be values between 0.0 and 1.0.

Default=1.0

## ["minimapa transparente"]
Esta opción representa la transparencia de los nodos del minimapa. Puede tomar valores entre 0,0 y 1,0.  
Default=1.0

## ["probabilidad mínima de obtención"]
Esta opción define la probabilidad mínima de obtención que debe tener un objeto a partir de una unidad o elemento para que su nodo aparezca en el mapa. Los valores pueden oscilar entre 0,0 y 100,0. Si se introducen valores superiores a 100, no se mostrará ningún objeto.  
Default=0

## ["textura de mapa mundial"]
La textura predeterminada de los nodos del mapa del mundo cuando no se ha definido ninguna textura en el `meta`.  
Default="node1"

## ["textura del minimapa"]
La textura predeterminada de los nodos del minimapa cuando no se ha definido ninguna textura en el `meta`. 
Default="node2"
