- [] Visão geral
- [x] Model-View-ViewModel em Mônaco
- [] Interações do usuário
    - [] Manipulador de Chave
    - [] Mouse ou Toque
    - [] Comandos
- [] Ciclo de Vida
- [] Desempenho de renderização
- [] Aprofundado no texto
    - [x] Recuo
    - [] Marcadores
    - [] Decorações
    - [] Tokens e Temas
- [] Extensibilidade
- [] Padrões e Princípios

# Visão geral

## Estrutura do código
Como outras partes do VS Code, o código é organizado pelo ambiente de tempo de execução de destino em Mônaco. Distinguimos entre os seguintes ambientes de destino

```
|-- editor
|	|-- navegador // código-fonte que requer as APIs do navegador, como acesso ao DOM
|	|-- comum // a parte central do editor, código-fonte que requer apenas APIs JavaScript básicas e é executado em todos os outros ambientes de destino
|	|-- contrib // primeira classe *extensões* do editor
|	|-- Electron-browser // código-fonte que requer as APIs do processo de renderização Electron
|	|-- node // código fonte que requer APIs nodejs
|	|-- teste
```


# Model-View-ViewModel em Mônaco

Embora não adotemos nenhum framework durante o desenvolvimento, o design do Monaco finalmente acaba sendo MVVM (Model-View-ViewModel). Com esse padrão de design em mente, podemos simplesmente separar os componentes do núcleo em três camadas:

* Visualizar: Interface do usuário. Ele exibe informações aos usuários (Texto, Cursor, Seleção, etc) e lida com as interações do usuário. Os elementos View aqui são, na verdade, nós HTML DOM.
* Modelo: fornece uma representação independente de visualização de entidades comerciais. Em Mônaco, geralmente representa o arquivo que você está editando.
* ViewModel: A ponte entre a Visualização e o Modelo. Ele recupera dados do Modelo e os manipula no formato exigido pela Visualização. Um bom **exemplo** para ajudar a entender o ViewModel é que `\t` é sempre um único caractere no Model, enquanto ocupa várias colunas no ViewModel e é determinado pela opção `tabSize`.

Aqui gostaríamos de adotar a abordagem de fora para dentro para descrever a arquitetura de Mônaco, o relacionamento e as dependências de diferentes componentes e até mesmo a estrutura do código-fonte, de [View](#view) a [ViewModel](#viewmodel) e finalmente [Model](#model).

## Ver

![Ver componentes com detalhes](images/monaco/Monaco-View-Details.png)

Acima está o que os usuários geralmente veem enquanto trabalham em arquivos de código-fonte. Esta visualização específica é um CodeEditorWidget e consiste em várias partes de visualização, incluindo, mas não se limitando a:


1. *Números de linha*
2. *Overlay Widget*: O widget Find é um widget de sobreposição, que é renderizado na parte superior do texto.
3. *Linha de visualização*. Cada linha de texto é uma ViewLine.
4. *Decorações*: Os destaques das palavras são Decorações
5. *Widget de Conteúdo*: O widget de sugestão é um widget de conteúdo que fica alinhado com o texto e pode ser facilmente colocado **perto** de uma posição de editor.
6. *Zona de visualização*: A referência Localizar tudo é uma zona de visualização que é um retângulo horizontal completo que **empurra** o texto para baixo. O editor reserva espaço para zonas de visualização durante a renderização, por isso a linha antes do widget é no.88 e a seguinte é no.89.
7. ...

Por uma questão de desempenho e memória, nosso processo de renderização renderizará apenas os elementos de visualização (que são elementos DOM) sempre que necessário, idealmente. Além disso, todos esses elementos de visualização ouvirão eventos relacionados que ocorrem no ViewModel e serão renderizados novamente quando houver uma mudança real na visualização.

Por exemplo, a lista de sugestões muda constantemente quando os usuários digitam, mas apenas fazemos alterações no nó DOM gerado pelos Cursores e pelo widget de sugestões. As decorações de destaque de palavras também podem ter algumas atualizações, mas faremos algumas verificações para ver se são necessárias. Para outras partes, como o widget Encontrar todas as referências, o widget Encontrar, etc., eles simplesmente permanecem onde estavam para que nenhum redesenho da visualização aconteça.

Como esses componentes são gerais e relacionados ao navegador, nós os colocamos em `/vs/editor/browser` e agora temos cerca de 20 partes básicas de visualização no núcleo.

```
editor
|-- navegador
|   |-- ...
|   |-- visualizarPartes
|   |   |-- contentWidgets
|   |   |-- currentLineHighlight
|   |   |-- ...
|   |   |-- decorações
|   |   |-- ...
|   |   |-- sobreposiçãoWidgets
|   |   |-- ...
```

Uma coisa a notar é que todas essas partes básicas da visão não estão vinculadas a nenhum recurso específico. Quando queremos criar um componente de visualização que pode ser composto de várias partes de visualização diferentes e tem sua lógica de negócios especial e mecanismo de atualização de visualização, podemos estender as partes básicas da visualização e colocá-lo em `/vs/editor/contrib/` (também conhecido como extensões de primeira classe para o editor). Por exemplo, a Fin
d O widget escuta a mudança de conteúdo na caixa de pesquisa e no editor e consiste em um widget de conteúdo e várias decorações.


## VerModelo
Se estivermos desenvolvendo um aplicativo simples, é natural vincular Model diretamente à View se o mapeamento for claro e fácil de manusear, como um booleano no modelo pode ser vinculado a um CheckBox na View ou um array pode ser vinculado a uma lista suspensa. Você pode até optar por tornar a ligação de dados bidirecional ou simplesmente unidirecional.

No entanto, as aplicações do mundo real são geralmente mais complexas do que isso. É muito provável que o Modelo tenha tipos que não podem ser mapeados diretamente para elementos visuais (você pode imaginar que precisa levar em consideração os Elementos HTML ao projetar a estrutura de dados?) E a Visualização pode executar operações complexas que não necessariamente modificam o modelo. É basicamente por isso que precisamos do ViewModel aqui.

Em Mônaco, a Visão não tem como falar diretamente com a Modelo. Em vez disso, ele solicita dados ou eventos ao ViewModel e informa o ViewModel sobre as ações do usuário. Portanto, o ViewModel contém a referência ao Modelo, o estado da Visualização, manipuladores e distribuidores de eventos e transformadores que podem converter dados do Modelo em informações da Visualização e vice-versa.

Podemos dar uma olhada na interface do ViewModel em Mônaco para ter uma ideia melhor

```
interface de exportação IViewModel estende IEventEmitter {
	getTabSize(): número;
	getLineCount(): número;
	mayContainRTL(): booleano;
	mayContainNonBasicASCII(): boolean;
	getLineContent(lineNumber: número): string;
	getLineIndentGuide(lineNumber: número): número;
	...
	getSelections(): Seleção[];

	// Visualizar -> Conversão de modelo e métodos relacionados
	convertViewPositionToModelPosition(viewLineNumber: número, viewColumn: número): Posição;
	convertViewRangeToModelRange(viewRange: Range): Range;

	// Modelo -> Ver conversão e métodos relacionados
	getModelLineContent(lineNumber: número): string;
	getModelLineMaxColumn(modelLineNumber: número): número;
	validarModelPosition(posição: IPosition): Posição;
	convertModelPositionToViewPosition(modelLineNumber: número, modelColumn: número): Posição;
	convertModelSelectionToViewSelection(modelSelection: Seleção): Seleção;
	modelPositionIsVisible(posição: Posição): booleano;
}
```

Os métodos da primeira metade são wrappers de modelo, configuração do editor e estado de visualização. A segunda metade são conversores de informações de visualização e modelo. Lembra do primeiro exemplo de largura de tabulação e coluna que mencionamos no início deste tópico? `convertModelPositionToViewPosition` e sua contraparte `convertViewRangeToModelRange` são os métodos corretos para chamar e ficam no ViewModel, mas não em outras camadas.

Além disso, tanto Model quanto ViewModel são implementados como `EventEmitter`, o que nos permite lidar com eventos com facilidade.

## Modelo
Modelo são os dados e a lógica de negócios, que são completamente independentes da UI. Até certo ponto, é a parte central do editor de Mônaco. Ele contém conteúdo e metadados de arquivos, tokens e marcadores que fornecem uma representação estruturada e específica do idioma de texto simples, decorações para metadados de efeitos visuais personalizados, etc.

Monaco tem um modelo de extensibilidade rico e você pode estendê-lo de várias maneiras. No entanto, não fornecemos acesso direto ao View ou ViewModel às extensões. Tentamos continuamente otimizar o uso das tecnologias web subjacentes para oferecer um editor sempre disponível e altamente responsivo e continuaremos a ajustar nosso uso do DOM à medida que essas tecnologias e nosso produto evoluem. Para manter o desempenho e a compatibilidade, executamos extensões em seu próprio processo host e evitamos o acesso direto às informações relacionadas à visualização. Em vez disso, alimentamos extensões com Modelo que é mais estável e muito improvável de mudar muito e quebrar extensões externas.

O Monaco já inclui um conjunto integrado de componentes de UI para cenários comuns, como o IntelliSense, para que essas experiências sejam consistentes em linguagens de programação e extensões, e os desenvolvedores de extensões não precisem criar as suas próprias. Esses componentes de UI são principalmente colocados em `/vs/editor/contrib/` e é aí que devemos ir se quisermos adicionar novos componentes de UI que são bons de ter no editor, mas não fundamentais para o núcleo.
