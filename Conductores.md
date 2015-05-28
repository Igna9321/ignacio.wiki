Ejecución del código Java en el nodo conductor

La etapa Java Integration da soporte a la ejecución de código Java en el nodo conductor durante la inicialización y la finalización de las etapas.
Para ejecutar el código Java en el conductor, el código Java llama al método setIsRunOnConductor de la clase Capabilities. Durante la inicialización de la etapa, la clase Processor llama a los siguientes métodos:

    getCapabilities()
    validateConfiguration()
    initialize()

Durante la inicialización, algunos de los métodos adicionales de la clase Processor son invocados en los siguientes escenarios:

    Si el método validateConfiguration devuelve false, se llama al método getConfigurationErrors.
    Si la propagación de columnas en tiempo de ejecución está habilitada en un enlace de entrada y el método getBeanForOutput se ha implementado para devolver el objeto JavaBean, se llama a los siguientes métodos de la clase Processor durante la inicialización:
        getCapabilities()
        validateConfiguration()
        getBeanForOutput()
        getAdditionalOutputColumns()
    Si la capacidad que ejecuta el código Java en el nodo conductor y la propagación de columnas en tiempo de ejecución están habilitadas ambas en al menos un enlace de salida asociado al objeto JavaBean, se llama a los siguientes métodos de la clase Processor, en el orden especificado, durante la inicialización. El método validateConfiguration se invoca dos veces en el nodo conductor.
        getCapabilities()
        validateConfiguration()
        getBeanForOutput()
        getAdditionalOutputColumns()
        validateConfiguration()
        initialize()

Durante la finalización de una etapa, se llama al método terminate() de la clase Processor.

El siguiente ejemplo de código Java se utiliza para establecer la capacidad para ejecutar los métodos de la clase Processor en el nodo conductor para la inicialización y finalización de la etapa.

public Capabilities getCapabilities()
{
   Capabilities capabilities = new Capabilities();
   capabilities.setIsRunOnConductor(true); 
   return capabilities;
}

El código Java comprueba el valor de retorno del método getNodeNumber de la clase Configuration para identificar si el método se invoca en el nodo conductor o los nodos reproductor. Si el valor de retorno es -1 el método se ejecuta en el nodo conductor. Si el valor de retorno es cualquier otro número, por ejemplo 0 o 1, el método se invoca en los nodos reproductor.
