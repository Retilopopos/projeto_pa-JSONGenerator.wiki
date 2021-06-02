Ao correr o main contido no ficheiro tests1.kt na pastas tests é apresentada uma interface gráfica de visualização do Json. Esta é criada através da biblioteca SWT.
# Criação da árvore
É criada uma árvore a partir dos objetos instanciados e criados treeItem para cada objeto. Estes irão estar organizados pela hierarquia encontrada no Json. Esta criação é feita pela função _createTree_ presente na classe _TreeSkeleton_.
Uma das funções principais é a função _traverse_ que permite o varrimento de todos os items contidos na tree.
Uma das funcionalidades presentes na janela é a possibilidade de destacar objetos através de uma procura por palavras-chave.
# Plugins
Neste projeto é possível observar a utilização de plugins. Existem dois tipos diferentes de plugins, os que contêm a anotação `@Inject` e os que contêm a anotação `@Injectadd`.
### @Inject
Associado a este tipo de anotação temos o plugin de adição de icons aos nós e aos respetivos objetos da árvore, _iconsPlugin_.
A implementação deste plugin encontra-se na classe _Icons_ na pasta plugins. Para mudar os icones deste plugins apenas é necessário mudar os ficheiros .png na pasta icons e mudar a dimensão na classe _Icons_ se necessário.
### @Injectadd
Associado a este tipo de anotação temos a criação de ações possíveis para visualização ou mudança do json. O plugin _actionsPlugin_ é uma lista que contém 3 ações: _AddToTree_, _Export_ e _Edit_.
* A ação _AddToTree_ permite adicionar um objeto à árvore após ser selecionando um ramo da mesma.
* A ação _Export_ permite escrever o objeto selecionado para um ficheiro txt após ser feita a nomeação do mesmo.
* A ação _Edit_ permite editar os valores dos objetos da árvore, com exceção aos nós principais.
Todas estas ações são executadas através de botões criados através da função _addActions_ que gera um botão para cada ação presente na lista de ações.
### Injector
Todos estes plugins são adicionados através da função _create_ contida na classe _PluginsInjector_.
Aqui é verificado o tipo de anotação presente nas variáveis da classe _TreeSkeleton_. Ao existir um tipo de anotação esse tipo de plugin é instanciado. No caso da anotação `@Injectadd` é percorrida a lista de plugins presente no ficheiro di.properties.
Para serem adicionados plugins de ações apenas é necessária a implementação de uma nova classe que extenda a interface _Actions_ e a sua adição no ficheiro di.properties, pois é aqui que o injector vai aceder aos plugins.