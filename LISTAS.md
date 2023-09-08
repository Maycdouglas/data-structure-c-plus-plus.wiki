# LISTAS

Uma lista é uma estrutura linear, composta de um conjunto de n elementos x1, x2, ..., xn chamados nós, organizados de forma a manter uma relação entre eles, isto é:
* Se n = 0, então a lista está vazia
* Se n > 0 então,
  * x1 é o primeiro nó;
  * xn é o último nó;
  * para k pertencente ao conjunto de números inteiros e 1 < k < n, o nó xk é precedido pelo nó xk-1 e seguido pelo nó xk+1

Uma lista é uma estrutura de dados dinâmica, isto é, o seu comprimento (número de nós) pode ser alterado em tempo de execução.

## LISTAS CONTÍGUAS
Neste tipo de lista é utilizada a alocação contígua (ou sequencial), na qual os nós da lista são alocados fisicamente em posições consecutivas da memória. Os vetores são comumentes utilizados como meio de alocação de posições consecutivas, onde podem ser armazenados os n nós de uma lista. Por ser uma estrutura de dados dinâmica, é mais usual trabalhar com um vetor de max elementos, sendo max >= n.

![listacont](https://github.com/Maycdouglas/data-structure-c-plus-plus/assets/65413165/5fcf8184-ecb2-4b8e-adcf-3eaf02647b0a)

### Vantagens
* `Acesso Aleatório Eficiente:` Como os elementos estão armazenados em uma única área contígua de memória e cada elemento pode ser acessado diretamente por meio de um índice, o acesso aos elementos é muito eficiente. Isso torna as listas contíguas ideais para operações de acesso aleatório. Ou seja, se deseja acessar elementos localizados no meio da lista, não terá que pecorrer os outros elementos como na lista encadeada.
* `Menor Overhead (Sobrecarga) de Armazenamento:` Em comparação com algumas estruturas de dados dinâmicas, como listas ligadas, as listas contíguas têm menos sobrecarga de armazenamento. Elas não requerem nós adicionais para manter referências a elementos subsequentes, economizando espaço em memória.
* `Alocação Contígua de Memória:` Como os elementos são armazenados em uma área contígua de memória, as listas contíguas têm melhor aproveitamento do cache do processador, o que pode levar a melhorias de desempenho em operações de leitura/escrita frequentes.
* `Maior localidade de Referência:` Devido à alocação contígua de memória, os elementos adjacentes na lista contígua tnedem a estar próximos uns dos outros na memória física. Isso resulta em uma maior localidade de referência, o que é benéfico para o desempenho da memória.
* `Operações de Inserção e Remoção Eficientes no Final:` Inserir ou remover elementos no final de uma lista contígua geralmente é uma operação eficiente, desde que não haja necessidade de redimensionar o array subjacente. Isso ocorre porque você pode acessar diretamente a posição do último elemento.
* `Uso de Memória Previsível:` Alocar uma lista contígua permite prever com relativa facilidade o uso de memória, já que o tamanho do array é conhecido antecipadamente. Isso é útil em sistemas com restrições de memória.
* `Iteração Simples:` A iteração por meio de uma lista contígua é simples, uma vez que você pode usar um loop com índice para percorrer os elementos.
* `Suporte a Operações de Baixo Nível:` Em liguagens de programação que permitem operações de baixo nível, como C e C++, você pode acessar diretamente os elementos da lista contígua por meio de ponteiros, o que pode ser útil para implementar algoritmos específicos de baixo nível.
### Desvantagens
* `Redimensionamento Ineficiente:` As listas contíguas têm um tamanho fixo após a alocação inicial. Se você precisar adicionar mais elementos do que o espaço alocado permite, será necessário redimensionar a lista. Isso geralmente envolve a alocação de um novo array com um tamanho maior, a cópia dos elementos existentes para o novo array e a desalocação do array antigo. O redimensionamento pode ser uma operação cara em termos de tempo, especialmente quando a lista é grande.
* `Inserções e Remoções no Meio São Caras:` Inserir ou remover elementos no meio de uma lista contígua requer o deslocamento de todos os elementos subsequentes. Isso pode ser uma operação custosa, especialmente quando a lista é grande. Estruturas de dados como listas ligadas podem ser mais eficientes para inserções e remoções no meio.
* `Desperdício de Memória:` Se você aloca um array contíguo com um tamanho inicial grande, mas não o preenche completamente, pode haver desperdício de memória. Isso ocorre porque o espaço não utilizado não pode ser facilmente recuperado.
* `Fragmentação da Memória:` Se você redimensionar uma lista contígua várias vezes, pode ocorrer fragmentação da memória, onde você tem vários blocos de memória alocados separadamente para a mesma lista. Isso pode levar a uma utilização ineficientes da memória.
* `Limitações de Tamanho Máximo:` O tamanho de uma lista contígua é limitado pelo tamanho máximo do array que você pode alocar na memória. Se você precisar de uma coleção dinâmica de elementos muito grande, uma lista contígua pode não ser adequada devido a restrições de memória.
* `Complexidade na Reordenação:` Reordenar os elementos de uma lista contígua, por exemplo, classificá-los, pode ser mais complexo e envolver mais operações do que em estruturas de dados específicas para essa finalidade, como árvores binárias de busca.
* `Necessidade de Saber o Tamanho Antecipadamente:` Ao contrário de algumas estruturas de dados dinâmicas, como listas ligadas, onde você pode adicionar elementos conforme necessário, com uma lista contígua, você geralmente precisa ter uma ideia aproximada do tamanho máximo antecipadamente.
* `Alocação Contígua de Memória:` A necessidade de alocação contígua de memória pode ser um desafio em sistemas com restrições severas de memória ou quando o espaço de memória está fragmentado.

## LISTAS ENCADEADAS