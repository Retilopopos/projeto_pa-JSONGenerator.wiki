Na pasta src/main/kotlin/relation encontramos 3 classes: Parent, Children e Element. 
# Element
A classe abstrata Element, é a classe de hierarquia superior que representa todos os objetos do projeto. Esta classe contem a função abstrata _accept_ que recebe como argumento um visitor. É a base da arquitetura de visitors.
# Parent
A classe Parent extende a classe abstrata Element e é utilizada pelos objetos principais do Json: MainObject e ObjectIsArray.
### MainObject
Este objeto recebe uma lista de pares string e element. A string representa o nome do objeto a ser representado, e o element o valor do objeto em si. Esta é a classe que no fim irá representar o json completo através do método _toString()_
### ObjectIsArray
Este objeto recebe uma lista de elementos e representa-os em Json também através do _toString()_
# Children
Esta classe representa todos os objetos que mais tarde irão ser utilizados pelas classes acima referidas para a criação do Json: ObjectIsBoolean, ObjectIsEnum, ObjectIsNull, ObjectIsNumber e ObjectIsString.
Todas estas classes representam tipos básicos de representação de valores lógicos.
# Visitor
Foi criado um visitor por forma a ser possível o varrimento de todos os objetos e para ser efetuada uma procura apartir de uma condição.
A procura através da arquitetura de visitor encontra-se na classe NameVisitor. Nesta classe é possível a visita tanto a objetos Children como a objetos Parent. 
Quando o objeto Parent é visitado este é adicionado à lista e a função visit devolve true. O objeto Parent percorre a lista de objetos Children criados e para cada um é feita uma visita. Ao serem visitados os objetos Children são adicionados à lista de procura. Desta forma o visitor percorre todos os objetos instanciados.