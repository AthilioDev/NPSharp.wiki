Esta página lista algumas ferramentas para investigar e entender o desempenho do NP Sharp. Elas complementam as abas Desempenho, Perfil de CPU e Memória integradas das ferramentas de desenvolvedor e geralmente exigem alterações no código (que normalmente não devem ser confirmadas).

As seguintes ferramentas estão disponíveis para o "núcleo" do NP Sharp, por exemplo, os processos main, renderer, shared e host de extensão, mas não para as extensões.

### Visualização/Editor de Desempenho

O editor de desempenho de inicialização (F1 > Desenvolvedor: Desempenho de Inicialização) oferece uma boa visão geral de aspectos importantes para a inicialização, como:

* agregação de alto nível de indicadores de desempenho (veja abaixo para mais detalhes)
* estatísticas de ativação de extensão (motivo da ativação, tempo de carregamento do código, tempo para concluir a chamada de ativação)
* estatísticas de carregamento de código (somente para desenvolvedores)

A captura de tela abaixo mostra um exemplo e destaca alguns pontos interessantes, como carregamento de código, processamento de contribuições de extensão e estatísticas de extensão. As durações são derivadas de indicadores de desempenho conhecidos. A maneira mais simples é procurá-los no código-fonte [aqui](https://github.com/Notepad-Sharp/NPSharp/blob/main/src/vs/workbench/services/timer/browser/timerService.ts#L666).

<img width="1202" alt="Screenshot 2022-09-15 at 14 27 37" src="https://user-images.githubusercontent.com/1794099/190404112-326503e4-f888-4e3c-947d-6861d2d1072f.png">
### Marcadores de Desempenho

Temos o utilitário [`performance.mark`](https://github.com/microsoft/vscode/blob/a3192fbad7bb02871ae8b6d3703c8bfc5433e661/src/vs/base/common/performance.d.ts#L11) que funciona de forma muito semelhante à função padrão [`mark`](https://developer.mozilla.org/en-US/docs/Web/API/Performance/mark). A diferença é que você pode usá-lo em qualquer contexto (node, electron, navegador ou worker) e que ele funciona com timestamps Unix. Isso permite que sejam comparados entre diferentes processos.

Os marcadores de desempenho devem ser usados ​​para pontos significativos da execução do programa e geralmente vêm em pares de `willXYZ` e `didXYZ`.



```ts
// Cria a janela
mark('code/willCreateCodeWindow');

const createdWindow = window = this.instantiationService.createInstance(CodeWindow, {
state,

extensionDevelopmentPath: configuration.extensionDevelopmentPath,

- *Observação*: os nomes das marcas devem começar com `code/` - outras marcas não são consideradas para ferramentas de nível inferior (editor de desempenho, telemetria)
- *Observação*: as marcas em torno de código assíncrono podem medir mais do que você imagina, porque ceder o loop de eventos dá a qualquer código agendado a chance de ser executado.

As marcas de desempenho podem ser usadas das seguintes maneiras:

- Todas as marcas de todos os contextos são enviadas como eventos de telemetria. Isso permite agregá-las e aprender quanto tempo as coisas levam no "mundo real".

- Todas as marcas de todos os contextos são listadas no editor "Desempenho de Inicialização". Elas são formatadas para que você possa copiá-las e colá-las no Excel e incluem o _nome_, o _timestamp_ absoluto (época Unix), o _delta_ em relação às marcas anteriores e o tempo _total_ desde a origem do tempo.

isExtensionTestHost: !!configuration.extensionTestsPath
});

mark('code/didCreateCodeWindow');
```

<img width="578" alt="Captura de tela 2022-09-14 às 09:07:21" src="https://user-images.githubusercontent.com/1794099/190085435-2c60c873-49b8-4776-ab6e-f3aa747abb99.png">

- As marcas do renderizador são visíveis na aba Desempenho ao gravar durante a recarga, como mostrado abaixo.
<img width="471" alt="Captura de tela 2022-09-14 às 09:04:30" src="https://user-images.githubusercontent.com/1794099/190084419-c04cf172-7ba1-4127-bbc0-130005f14ddb.png">

### Eventos

Emitir eventos pode ser uma fonte de problemas de desempenho. Imagine um evento com 100 ouvintes: se o ouvinte médio leva 2 ms para executar, então cada disparo custa 200 ms. Isso torna seu componente mais lento, mas está fora do seu controle. Um exercício interessante é analisar cada ouvinte para ver o que ele faz ou para criar um perfil de disparo. Isso também é bastante trabalhoso e, portanto, você pode obter uma visão geral de alto nível por meio de [`EmitterOptions._profName`](https://github.com/microsoft/vscode/blob/cd2381c266c162b144fdab91f91ec49542e07dea/src/vs/base/common/event.ts#L492). Faça o seguinte:

* Ao criar seu emissor, passe a opção `_profName`. ❗Isso é apenas para desenvolvimento e NÃO DEVE ser incluído no commit.
* Recarregue ou execute o código em questão.
* Execute "F1 > Imprimir Perfis do Emissor".
* No console das ferramentas de desenvolvedor, você verá um resumo incluindo a contagem de ouvintes, a contagem de invocações, a duração total e a duração média.

### Criação de perfil de CPU direcionado

(Isso não é específico do NP Sharp, mas sim das ferramentas de desenvolvedor)

Saiba que você pode usar `console.profile` e `console.profileEnd` para criar um perfil apenas de um trecho de código. Isso é útil para manter os perfis pequenos e focados em uma área específica, como a emissão de eventos, a leitura de contribuições etc.

* Abra as ferramentas de desenvolvedor
* No menu `︙`, selecione "Mais ferramentas > JavaScript Profiler"
* Insira e execute o código abaixo
* A aba JavaScript Profiler será preenchida com os perfis

```ts
console.profile('Hi');

// algum trecho de código que você deseja analisar em detalhes
console.profileEnd('Hi');

```

### Criação de perfil na inicialização

Você pode iniciar o NP Sharp com a flag `--prof-startup` e ele capturará automaticamente um perfil do processo principal, do processo de renderização e do processo host de extensão. Após a conclusão, ele solicitará que você reinicie o programa e armazenará os arquivos no seu diretório inicial. Isso é ótimo para analisar toda a startup, especialmente o produto desenvolvido.

### Serviços com Atraso

Utilizamos injeção de dependência e serviços na maior parte do VS Code. Os serviços concretos são registrados por meio da função [`registerSingleton`](https://github.com/microsoft/vscode/blob/cd2381c266c162b144fdab91f91ec49542e07dea/src/vs/platform/instantiation/common/extensions.ts#L25) e, quando um consumidor de serviço (ações, contribuições para o ambiente de trabalho ou editor, etc.) está sendo criado, nosso serviço de instanciação garante que os serviços necessários também sejam criados. Isso geralmente é um desperdício, pois a maioria dos consumidores não precisa do serviço imediatamente — por exemplo, seus construtores simplesmente armazenam a instância do serviço para uso posterior. Para contrariar isso, um serviço concreto pode se marcar como compatível com [instanciação atrasada](https://github.com/microsoft/vscode/blob/f3f9f7a10d877fd2177daec3e1f6054706c7e5bc/src/vs/platform/instantiation/common/extensions.ts#L22) - nesse caso, o serviço de instanciação fornece aos consumidores um proxy do serviço real que se torna "real" quando necessário ou quando há algum tempo ocioso.

É altamente recomendável registrar serviços com suporte para instanciação atrasada. Os serviços geralmente são adequados para isso — um bom indicativo é um construtor praticamente vazio e a não dependência de eventos para construir algum estado, mas sim a construção de estado a partir de outro estado, usando eventos apenas para atualizações.

### Rastreamento de Instanciação

O serviço de instanciação suporta um modo de rastreamento. Ele registra todas as invocações de `createInstance` e `invokeFunction` e conhece o custo total de tal chamada e quais criações ela causou. Para usar, faça o seguinte:

* Descomente [esta linha](https://github.com/microsoft/vscode/blob/b24fefc5403ae8152db6d79eb80333f77e199a6f/src/vs/platform/instantiation/common/instantiationService.ts#L15) ❗ NÃO DEVE ser commitada e escrita de forma tão estranha que isso não aconteça por acidente
* Execute "F1 > Imprimir Rastreamentos de Serviço"
* No console das ferramentas de desenvolvedor, você verá um rastreamento para cada instanciação e chamada

### Registrar Comunicação com o Host de Extensão

Você pode registrar toda a comunicação que ocorre entre o renderizador e seus hosts de extensão. Isso fornece informações sobre o quão frequente e intensa é a comunicação. Faça o seguinte
* Altere [esta linha](https://github.com/microsoft/vscode/blob/f3f9f7a10d877fd2177daec3e1f6054706c7e5bc/src/vs/workbench/services/extensions/common/extensionHostManager.ts#L32) ❗ NÃO DEVE ser commitada

* No console das ferramentas de desenvolvedor, você verá um rastreamento para cada mensagem RPC.

### Máquina de Desempenho

Por último, mas não menos importante, temos as máquinas de desempenho. Usamos um laptop Windows, um Mac mini e um mini PC Linux como hardware para testar o VS Code Insiders e o Exploration, aproveitando o módulo https://github.com/Microsoft/vscode-perf-bot.

Usando o tempo real, sabemos que o VS Code pode ser iniciado em uma determinada duração e precisamos comprovar isso. Usamos o melhor resultado de N execuções e enviamos uma mensagem no Slack para o canal de desempenho com os resultados.

Observe que você NÃO PRECISA ter acesso à máquina de desempenho. É apenas um computador normal e, se ela estiver mais lenta, as coisas também ficarão mais lentas localmente. Provavelmente não será tão drástico porque ela tem cerca de 10 anos, mas ainda assim será mais lenta e você pode encontrar algo parecido localmente. Raramente depende do sistema operacional: a máquina de desempenho roda Windows 10 e macOS 12.x.

### Contribuições Lentas do Workbench

Começamos a registrar as contribuições do workbench (`registerWorkbenchContribution`) que bloqueiam a inicialização por mais de 5 ms antes que os editores sejam restaurados, para que possamos analisá-las em detalhes. Fique atento a mensagens no console das ferramentas de desenvolvedor semelhantes a esta:

```
AVISO: A contribuição do workbench WalkThroughSnippetContentProvider bloqueou a fase de restauração em 7 ms.

```

Nesse caso, a ideia é mover a contribuição para uma fase posterior ou identificar o que está demorando na contribuição.

Painel de Bots de Desempenho

Mantemos um painel para exibir as métricas de desempenho dos nossos bots de desempenho para Windows e macOS: https://dataexplorer.azure.com/dashboards/2e20491b-d517-40b5-bab4-269607f05221

![image](https://github.com/microsoft/vscode/assets/900690/91211231-fd0e-41b9-b1a2-2c19e8682ae3)

Para obter dados de todas as versões Insider e estáveis, além de opções para analisar cenários não padronizados, você pode Visite:

https://msit.powerbi.com/groups/2bb9c256-c8ed-47a3-b1be-ebf0c050fb85/reports/2f5bed71-2607-4e0c-8a83-d0f9de023342/ReportSection2a538e7da53fa84953d6?experience=power-bi

<img width="1848" alt="Screenshot 2023-05-24 at 10 36 50" src="https://github.com/microsoft/vscode/assets/1794099/bd5b63eb-5e5d-4665-9915-b48040f6c316">