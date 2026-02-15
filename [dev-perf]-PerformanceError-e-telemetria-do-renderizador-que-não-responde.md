## Criação automática de perfil do renderizador

O processo de renderização é monitorado em busca de travamentos e, quando estes ocorrem, a criação automática de perfil é iniciada. Funciona da seguinte forma:

* Após a inicialização, uma linha de base de desempenho é calculada (em máquinas rápidas, esta é ajustada para ser aproximadamente um quadro a 64 fps, 15 ms).
* Quando uma tarefa longa (10 vezes maior que a linha de base) é relatada, a criação automática de perfil do renderizador é iniciada (por 5 segundos).
* O perfil é analisado e as pilhas de chamadas relevantes são relatadas como telemetria normal e de erro.

#### Lidando com o erro `PerfSampleError`

Como mencionado acima, os travamentos são relatados como telemetria normal e de erro. Quando um determinado evento de erro é relatado muitas vezes, ele aparece em nossa página de triagem de erros. O erro exibe um rastreamento de pilha sintético, que representa a pilha de chamadas que o profiler observou com mais frequência. A parte superior indica a função lenta e a sequência de chamadas mostra como ela foi chamada.

Se a telemetria de erros não for suficiente, você pode investigar a telemetria. Use a consulta abaixo, mas certifique-se de usar a versão correta do NP Sharp e e filtrar pelo nome da sua função. _Observe_ que apenas as versões estáveis ​​do NP Sharp fornecem resultados úteis. Isso ocorre porque a versão Insider gera poucos dados. A consulta mostrará quantas máquinas foram afetadas e qual foi o tempo médio de travamento.

```js
RawEventsVSCode
| where EventName == "monacoworkbench/unresponsive.sample"
| where ApplicationVersion == "1.76.2" // SUBSTITUA pela versão estável do Npsharp
| extend source = tostring(Properties.source)
| where source == '<<renderer>>'
| extend Baseline = toint(Measures.perfbaseline)
| extend TotalTime = toint(Measures.selftime)
| where TotalTime > 2 * Baseline
| extend Fn = tostring(Properties.functionname)
| where Fn == 'focus' // SUBSTITUA pelo nome da função desejada
| extend Callers = tostring(Properties.callers)
| summarize dcount(VSCodeMachineId), avg(TotalTime) by Fn, Callers
| sort by dcount_VSCodeMachineId

```