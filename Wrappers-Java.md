En ocasiones es muy conveniente poder tratar los datos primitivos (int, boolean, etc.) como objetos. Por ejemplo, los contenedores definidos por el API en el package java.util (Arrays dinámicos, listas enlazadas, colecciones, conjuntos, etc.) utilizan como unidad de almacenamiento la clase Object. Dado que Object es la raíz de toda la jerarquía de objetos en Java, estos contenedores pueden almacenar cualquier tipo de objetos. Pero los datos primitivos no son objetos, con lo que quedan en principio excluidos de estas posibilidades.

Para resolver esta situación el API de Java incorpora las clases envoltorio (wrapper class), que no son más que dotar a los datos primitivos con un envoltorio que permita tratarlos como objetos. Por ejemplo podríamos definir una clase envoltorio para los enteros, de forma bastante sencilla, con:

        public class Entero {
            private int valor;
            
            Entero(int valor) {
                this.valor = valor;
            } 


            int intValue() {
                return valor;
            }
        }

 La API de Java hace innecesario esta tarea al proporcionar un conjunto completo de clases envoltorio para todos los tipos primitivos. Adicionalmente a la funcionalidad básica que se muestra en el ejemplo las clases envoltorio proporcionan métodos de utilidad para la manipulación de datos primitivos (conversiones de / hacia datos primitivos, conversiones a String, etc.)

Las clases envoltorio existentes son:

    Byte para byte.
    Short para short.
    Integer para int.
    Long para long.
    Boolean para boolean
    Float para float.
    Double para double y
    Character para char.

Observese que las clases envoltorio tienen siempre la primera letra en mayúsculas.

Las clases envoltura se usan como cualquier otra:

        Integer i = new Integer(5);
        int x = i.intValue();

Hay que tener en cuenta que las operaciones aritméticas habituales (suma, resta, multiplicación ...) están definidas solo para los datos primitivos por lo que las clases envoltura no sirven para este fin.

Las variables primitivas tienen mecanismos de reserva y liberación de memoria más eficaces y rápidos que los objetos por lo que deben usarse datos primitivos en lugar de sus correspondientes envolturas siempre que se pueda.

int="4"Las tontas de las interfaces de usuario siempre le ponen comillas doble a cualquier primitivo que tu metas

Las clases wrapper o envoltorio sirven para envolver un String que parece primitivo a su equivalente numérico pero como objeto, no como primitivo. Las clases wrapper son las siguientes

    Integer: Para convertir de un String a un objeto int
    Byte: Para convertir de un String a un objeto byte
    Short: para convertir de un String a un objeto short
    Long: Para convertir de un String a un objeto long
    Float: Para convertir de un String a un objeto float
    Double: Para convertir de un String a un objeto double
    Boolean: Para convertir de un String a un objeto boolean