Esta página é uma coleção de itens de informação (FYI) e aprendizado de hoje (TIL) que destacam utilitários ou padrões de programação úteis que não são óbvios ou são pouco conhecidos. Considere-os como uma sugestão e não como algo obrigatório.

### Utilitários descartáveis

* A classe base `Disposable` facilita para as subclasses o registro de valores que devem ser descartados quando a instância for descartada.

* `DisposableStore` gerencia com segurança uma coleção de valores descartáveis. É preferível a `IDisposable[]`.
* `DisposableMap` gerencia um mapa onde os valores são descartáveis. Isso ajuda a evitar alguns bugs complicados de ciclo de vida em comparação com a implementação de um `Map<K, IDisposable>` por conta própria.

* `MutableDisposable` gerencia com segurança um valor descartável que pode ser alterado. Isso evita bugs em que você se esquece de descartar o valor antigo ao sobrescrevê-lo com um novo valor.

### Estruturas de dados

* Os tipos nativos `Map` e `Set` são ordenados pela [ordem de inserção](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map#description) 💡 Isso é pouco conhecido, mas pode ser útil
* [`ResourceMap`](https://github.com/microsoft/vscode/blob/8c946e23f45f39fdd982cff1e1fce02a8e3dc719/src/vs/base/common/map.ts#L771) e [`ResourceSet`](https://github.com/microsoft/vscode/blob/8c946e23f45f39fdd982cff1e1fce02a8e3dc719/src/vs/base/common/map.ts#L862) que são mapas/conjuntos normais, mas indexados por `URI`
* [`LRUCache`](https://github.com/microsoft/vscode/blob/8c946e23f45f39fdd982cff1e1fce02a8e3dc719/src/vs/base/common/map.ts#L1313) é um mapa com recursos de recência e remoção de elementos aleatórios
* [`TernarySearchTree`](https://github.com/microsoft/vscode/blob/8c946e23f45f39fdd982cff1e1fce02a8e3dc719/src/vs/base/common/map.ts#L333) é semelhante a um mapa com a capacidade de pesquisar substrings e superstrings (útil para contenção de caminhos)
* [`SkipList`](https://github.com/microsoft/vscode/blob/8c946e23f45f39fdd982cff1e1fce02a8e3dc719/src/vs/base/common/skipList.ts#L20) é um mapa que é classificado com base em uma função de comparação personalizada
* [`LinkedList`](https://github.com/microsoft/vscode/blob/8c946e23f45f39fdd982cff1e1fce02a8e3dc719/src/vs/base/common/linkedList.ts#L21) é semelhante a arrays, mas com remoção/inserção mais rápida.

### Utilitários para strings/arrays

Os módulos `src/vs/base/common/arrays.ts` e `src/vs/base/common/strings.ts` possuem diversos utilitários muito úteis para lidar com arrays ou strings.

### Iteráveis

O módulo `src/vs/base/common/iterator.ts` contém utilitários para trabalhar com iteráveis. Iteráveis ​​podem ser uma alternativa melhor do que arrays, pois impõem o modo somente leitura por padrão, economizando chamadas a `Array.slice`.

### Lazy, Async, Idle

Temos utilitários para atrasar certas operações ou valores.
* [`Lazy<T>`](https://github.com/microsoft/vscode/blob/bf8adecc347d4228bbc9d53fd44ece304b398583/src/vs/base/common/lazy.ts#L20) um valor preguiçoso é calculado apenas quando acessado pela primeira vez
* [`IdleValue<T>`](https://github.com/microsoft/vscode/blob/bf8adecc347d4228bbc9d53fd44ece304b398583/src/vs/base/common/async.ts#L1167) é semelhante a `Lazy`, mas usa os tempos ociosos do navegador para calcular seu valor imediatamente. Implementa o padrão "ocioso até que seja urgente", veja: https://philipwalton.com/articles/idle-until-urgent/
* [`runWhenIdle`](https://github.com/microsoft/vscode/blob/bf8adecc347d4228bbc9d53fd44ece304b398583/src/vs/base/common/async.ts#L1116) é o nosso wrapper para a função [`window.requestIdleCallback`](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestIdleCallback) dos navegadores
* Os métodos `scheduleAtNextAnimationFrame` e `runAtThisOrScheduleAtNextAnimationFrame` permitem entrar neste ou no próximo quadro de animação do navegador.

