# Roteiro de Teste de Usabilidade

## 1. Telas analisadas

As telas analisadas são 4 que seguem o fluxo de criação de nova ocorrência e utilização do algoritmo pelos operadores:

**1. Criação de Nova Ocorrência**

**2. Execução do Algoritmo**

**3. Visualização Sankey**

**4. Aceite da Recomendação**

### Tela 1 - Formulário de Nova Ocorrência

![Formulário de ocorrência](nova_ocorrencia.png)

### Tela 2 - Resultado do Algoritmo com Diagrama Sankey

![Recomendação do algoritmo](sugestao_algoritmo.png)

### Tela 3 - Ocorrência Aceita com Visualização Completa

![Detalhe da ocorrência aceita com timeline](sugestao_aceita.png)

### Tela 4 - Liberação de Recursos

![Tela de liberação de recursos e finalização](liberar_recursos.png)

A tela de Nova Ocorrência é o fluxo principal do sistema LowProFires. O operador da central de combate a incêndios preenche a localização do fogo e define as quantidades de equipamentos necessários. Ao clicar no botão "Rodar algoritmo", o sistema calcula a alocação ótima e exibe uma tabela de recomendações junto com um diagrama Sankey interativo, como demonstrado na tela 2, que mostra o fluxo de recursos, de Rastreio a Recurso a UP. O operador pode então aceitar a sugestão e criar a ocorrência, e por fim liberar os recursos e finalizar.

## 2. Tipo de teste

**Tipo:** Tarefa e Visualização de dados

No caso de teste de usabilidade específico, será testada a capacidade do usuário de completar o fluxo de registro de uma nova ocorrência de incêndio, a partir do preenchimento do formulário de localização e seleção de equipamentos, passando pela execução do algoritmo de otimização, até a interpretação correta do diagrama Sankey que apresenta a recomendação de alocação de recursos. Nesse caso vale ressaltar que o tese visa compreender não apenas a execução dos passos, mas o entendimento do usuário dos visuais utilizados, como a tabela, diagrama, e etc.

## 3. Conjunto de perguntas

### Pergunta 1

**Imagine que você é um operador da central de combate a incêndios e acabou de receber um alerta de fogo. Usando o sistema, o que você faria para registrar essa ocorrência e obter uma recomendação de recursos?**

**Justificativa:** A Pergunta 1 é mais ampla e exploratória, que permite observar como o usuário navega naturalmente pelo sistema sem direcionamento, revelando a intuitividade do fluxo.

### Pergunta 2

**Ao olhar para o resultado gerado pelo sistema após rodar o cálculo, o que você entende que está sendo mostrado no diagrama colorido?**

**Justificativa:** A pergunta 2 é aberta, mas exibe um foco nm se o usuário compreende o diagrama Sankey sem explicação pelos membros do grupo, testando a comunicabilidade do tipo de visualização de dados.

### Pergunta 3

**Olhando para o diagrama, você consegue identificar de qual base sai a maior quantidade de recursos? E qual tipo de equipamento é mais utilizado na recomendação?**

**Justificativa:** A pergunta 3 é específica, e testa se o usuário consegue extrair informações concretas da visualização, verificando a legibilidade e utilidade prática do Sankey.

### Pergunta 4

**Após ver a recomendação, você se sentiria confiante para aceitar essa sugestão e liberar os recursos? O que te faria hesitar?**

**Justificativa:** A pergunta 4 é mais direcionada, e avalia a confiança do usuário na recomendação algorítmica e identifica possíveis barreiras de adoção da ferramenta, algo de extrema relevância para a aplicabildiade da plataforma.

### Pergunta 5

**Em uma escala de 1 a 5, quão fácil foi completar todo o processo de criar a ocorrência e entender a recomendação? O que poderia ser mais claro?**

**Justificativa:** A pergunta 5 é fechada, a de encerramento que coleta uma avaliação quantitativa da experiência e abre espaço para sugestões concretas de melhoria.

## 4. Objetivo do teste

Descobrir se o operador consegue completar o fluxo de registro de ocorrência de forma autônoma e se os métodos de visualização utilizados, o diagrama de Sankey e a tablea, comunicam de maneira clara e confiável a recomendação de alocação de recursos, permitindo uma tomada de decisão rápida e informada.

## 5. Ação ou entendimento esperado

O usuário deve conseguir preencher o formulário de nova ocorrência, executar o algoritmo e interpretar corretamente a visualização de dados, especialmente o diagrama de Sankey, identificando quais bases enviam quais recursos e em que quantidade, passando alta segurança para aceitar ou utilizar em parte as recomendações do algorítmo.
