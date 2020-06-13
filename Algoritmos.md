# Algoritmos

## _VSPointer_

**Overload del operador *:** En este algoritmo se sobrecarga el operador * para que al aplicarlo a un VSPointer este obtenga como resultado el dato que dicho puntero contiene.

**Overload del operador ->:** Esta funcion realiza la sobrecarga del operador -> para que los miembros del VSPointer puedan ser accesados como un puntero.

**Overload del operador =:** Este método reemplaza el elemento izquierdo por el elemento derecha, para que ambos sean iguales en terminos del valor que contienen y del ID.

## _Garbage Collector_

**sendData:** Esta función guarda la informacion de todos los VSPointer creados por el usuario en un archivo .json

**getInstance:** Este método es para la implementacion del patron de diseño Singleton, lo cual unicamente permite la existencia de un objeto del tipo Garbage Collector.

**freeMemory:** Esta funcion realiza la operación principal del Garbage Collector, esta de encarga de revisar de forma continua las referencias de los VSPointer, para que cuando alguno de estos no posea ninguna el puntero pueda ser liberado y asi evitar memory leaks.

**save address, generate ID, setValues:** Estos tres métodos guardan los valores respectivos dirección, identificación y valor de cada VSPointer en arrays. Donde la llave de un VSPointer es la ubicación de cada uno de sus atributos.

## _Client Socket_

Esta clase inicializa el cliente en el caso de que el usuario haya seleccionado utilizar la memoria virtual. Asimismo, envia la información necesaria al servidor.

## _VSPtr Server_ 

Esta clase es el servidor de la librería, este lee la información enviada por el cliente y la guarda.

## _Interfaz de usuario (parte Typescript)_ 

Contiene las funcionalidades propias del API WebView necesarias para comunicarse con el garbage collector y el json que contiene los datos necesarios para implementar la interfaz de usuario, además de la conexion con la interfaz de usuario propiamete.

## _Interfaz de Usuario (parte HTML)_

En ensa sección está tanto la interfaz como varias funcionalidades del Webview Api para poder usar la misma, en esta hay codigo de Javascript comunicandose con el HTML.