## Description

O Contract Net é um protocolo que atende aos critérios definidos para caracterizar-se como padrão arquitetural organizacional. Trata-se de um protocolo para comunicação entre agentes voltado ao controle distribuído de tarefas em execução envolvendo negociação entre agentes. Seu detalhamento, enquanto padrão, é realizado a seguir, baseando-se no FIPA-Contract-Net .

## Problem

Um agente, o Initiator (ou iniciador), que deseja ter alguma tarefa executada por um ou mais agentes, os Responders (ou participantes), e ainda deseja otimizar uma função que caracteriza a tarefa. Esta função é comumente expressa, por exemplo, como custo, tempo até a conclusão, e a distribuição justa das tarefas
(BELLIFEMINE; CAIRE; GREENWOOD, 2007).

## Solution

Para uma determinada tarefa, qualquer número de participantes pode responder com uma proposta; os demais devem recusar. As negociações prosseguem com os Participantes que propuseram. O Iniciador solicita um número m de propostas de outros agentes através da emissão de um convite à apresentação de propostas (Call for Proposals), que especifica a tarefa e quaisquer condições que o Iniciador coloca sobre a execução da tarefa.

Os participantes que recebem o convite à apresentação de propostas são vistos como potenciais contratados e são capazes de gerar um número n de respostas. Destes, j são o número de propostas para realizar a tarefa, especificada como proposta. A proposta do Participante inclui as pré-condições que o Participante está definindo
para a tarefa, que pode ser o preço, o tempo em que a tarefa será feita, dentre outras.

Alternativamente, os Participantes podem se recusar a propor. Uma vez passado o prazo, o Iniciador avalia o valor recebido.

## Associated protocols

O FIPA-Contract-Net está associado a este padrão e pode ser representado pela figura abaixo. O FIPA-Contract-Net permite que o Initiator envie um Call for Proposal (CFP) a um conjunto de Responders, avalie suas propostas e, por fim, realize sua escolha aceitando uma das propostas ou até mesmo rejeitando a todas (BELLIFEMINE et al., 2002).

![a](http://i.imgur.com/TxXBDCC.png)

A mensagem CFP contém a ação a ser realizada e, se necessário, condições de execução. Os Responders podem responder com as seguintes mensagens: Propose - sua proposta composta por pré-condições, custo e tempo -, Refuse para recusa - ou Not-Understood em caso de falhas de comunicação.

Após avaliar todas as propostas, o Initiator realiza sua escolha e informa quais foram rejeitadas e quais foram aceitas (através da mensagem Accept Proposal). Estes, assim que completam suas tarefas, respondem com Inform o resultado de sua ação - como finalizada ou como Failure.

O Initiator pode decidir cancelar o protocolo, enviando uma mensagem Cancel antes da ação ter sido realizada e a última mensagem ter sido recebida. O FIPA-Contract-Net é implementado por dois comportamentos: ContractNetInitiator1 e ContractNetResponder2. O primeiro, atua sob o ponto de vista do Initiator e cuida do tempo limite de espera das propostas; além de prover os métodos callback para cada estado do protocolo. O comportamento ContractNetResponder atua sob o ponto de vista do Responder, e é responsável principalmente por avaliar a ação solicitada, enviar propostas ou recusar o envio de propostas.


## Model
Este padrão pode ser representado pela figura abaixo.

![aa](http://i.imgur.com/a1lgpSF.png)

## Implementation 

A fim de demonstrar o padrão FIPA-Contract-Net , é descrito o exemplo Book Trading fornecido pela plataforma JADE. Todos os detalhes da implementação, configuração de ambiente e passos para execução são descritos no Apêndice B.1.

## References

BELLIFEMINE, F. L.; CAIRE, G.; GREENWOOD, D. Developing multi-agent systems with JADE. [S.l.]: John Wiley & Sons, 2007. v. 7. 

BELLIFEMINE, F. et al. Jade programmer’s guide. Jade version, v. 3, 2002. Disponível em: <http://jade.tilab.com/doc/programmersguide.pdf>.