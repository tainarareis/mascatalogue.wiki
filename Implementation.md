## Index 

* [Context](#context)
* [Environment configuration](#environment-configuration)
* [Class _BookSellerAgent_](#class-bookselleragent)
* [Class _BookBuyerAgent_](#class-bookbuyeragent)
## Context

O exemplo a seguir baseia-se na venda e compra de livros entre agentes vendedores (instâncias da classe _BookSellerAgent_) e agentes compradores (instâncias da classe _BookBuyerAgent_). Sob a perspectiva do agente comprador, este recebe o título do livro a ser comprado como um argumento em linha de comando e solicita periodicamente a todos os agentes vendedores que ofereçam uma oferta. Assim que uma oferta é recebida, o agente comprador aceita e emite uma ordem de compra. Se mais de um agente vendedor oferecer uma oferta, o comprador compara os preços e realiza a compra do livro mais barato. Tendo comprado o livro, o agente do comprador termina.

Sob a perspectiva do agente vendedor, este possui uma interface, através da classe _BookSellerGui_, na qual o usuário pode inserir novos títulos e seus respectivos preços. Ao receber solicitações para fornecer uma proposta para um livro, eles verificam se possui o título solicitado, podendo responder com o preço caso o possua, ou recusando-se a fazer uma proposta caso não o possua. Em caso de enviar uma proposta com o preço e de receber uma ordem de compra, o livro é vendido e removido do catálogo.

## Environment configuration

O exemplo foi rodado em sistema operacional Ubuntu 16.04, utilizando a IDE
Eclipse Neon versão 4.6.3. Os seguintes passos devem ser seguidos para rodar este exemplo:

1. Realizar o download do arquivo _jadeAll.zip_ em http://jade.tilab.com/download/jade/ e descompactá-lo, bem como descompactar as pastas que encontram-se dentro do mesmo;

2. Editar o arquivo _.bashrc_. Para isso, executar o comando _nano .bashrc_ e adicionar as
linhas abaixo ao final do arquivo. Substituir /caminho/para-o/jade com a localização da pasta jade no computador. Por fim, salvar a edição.

```shell
#jade
export JADE_LIB=/caminho/para-o/jade
export JADE_CP=$JADE_LIB/http.
jar:$JADE_LIB/iiop.
jar:$JADE_LIB/jade.
jar:$JADE_LIB/jadeTools.
jar:
$JADE_LIB/commons-codec/commons-codec-1.3.
jar
alias rJade='
java -cp $JADE_CP jade.Boot'
alias cJade='
javac -cp $JADE_CP'
```

3. Importar o código bookTrading, presente na pasta _jade/jade-examples/src/examples/bookTrading_,
para o Eclipse.

4. Selecionar Java Build Path > Libraries > Add External JARs.

5. Adicionar as seguintes bibliotecas do JADE ao projeto:

    * jade/jade-src/lib/commons-codec/commons-codec- 1.3.jar;
    * jade/jade-bin/lib/jade.jar;
    * jade/jade-examples/lib/jadeExamples.jar.

6. Selecionar Run > Run Configurations > Java Application.

7. Certificar que os seguintes parâmetros estão correspondentes aos valores a seguir:

    * Project: BookAgents
    * Main class: jade.Boot

8. Na aba Arguments inserir, em Program Arguments, o seguinte texto: 
```shell
-nomtp -gui bookSeller1:sell.BookSellerAgent; bookSeller2:sell.BookSellerAgent; bookBuyer1:sell.BookBuyerAgent(”O colecionador”);
```
9. Selecionar Aplly > Run.

## Class _BookSellerAgent_

Para criar um agente JADE, define-se, basicamente, uma subclasse da classe jade.core.Agent2 que implementa-se o método setup() e os comportamentos do agente.
Por meio da classe jade.core.Agent, os agentes podem realizar operações básicas da plataforma como registro, configuração, e troca de mensagens. Através do método setup(), um agente registra seus serviços nas páginas amarelas e adiciona seus comportamentos.

Inicialmente, cria-se um catálogo de livros e a interface gráfica para o registro dos
mesmos através da classe BookSellerGui.

```java
37 public class BookSellerAgent extends Agent {
38     // The catalogue of books for sale (maps the title of a book to its price)
39     private Hashtable catalogue;
40     // The GUI by means of which the user can add books in the catalogue
41     private BookSellerGui myGui;
42
43     // Put agent initializations here
44     protected void setup() {
45         // Create the catalogue
46         catalogue = new Hashtable();
47
48         // Create and show the GUI
49         myGui = new BookSellerGui(this);
50         myGui.showGui();
```

Em seguida, registra-se o serviço de venda de livros (um serviço do tipo Book-
selling) nas páginas amarelas para que esteja disponível para outros agentes. Para publicar
seus serviços, um agente deve inscrever-se no agente DF (Directory Facilitator agent). O
DF reune e associa descrições de serviço aos seus identificadores (AID, Agent Identifier);
de modo que os agentes visitantes possam contactá-lo à procura de agentes que prestam
os serviços de que necessitam.
O padrão FIPA estabelece que cada instância de agente é identificada pelo AID
(Agent Identifier). Na plataforma JADE, um AID é uma instância da classe jade.core.AID.
Esta provê o método getAID() que retorna o nome global do agente na plataforma no
seguinte formato: <nome_local>@<nome-plataforma>.
O agente deve, portanto, fornecer seu AID e uma lista de seus serviços fornecidos
através de uma descrição adequada, como uma instância da classe DFAgentDescription3
e, ao final, invocar o método estático register() da classe DFService4

```java
52         // Register the book-selling service in the yellow pages
53         DFAgentDescription dfd = new DFAgentDescription();
54         dfd.setName(getAID());
55         ServiceDescription sd = new ServiceDescription();
56         sd.setType("book-selling");
57         sd.setName("JADE-book-trading");
58         dfd.addServices(sd);
59         try {
60             DFService.register(this, dfd);
61         }
62         catch (FIPAException fe) {
63             fe.printStackTrace();
64         }
```

Por fim, ainda no método setup(), são adicionados os comportamentos que aten-
dem às consultas dos agentes compradores (através da classe OfferRequestsServer e os
comportamentos que atendem às ordens de compra dos agentes compradores (através da
classe PurchaseOrdersServer)

```java
66         // Add the behaviour serving queries from buyer agents
67         addBehaviour(new OfferRequestsServer());
68
69         // Add the behaviour serving purchase orders from buyer agents
70         addBehaviour(new PurchaseOrdersServer());
71     }
```

Além do método setup(), a classe possui o método takeDown() que é invocado
imediatamente antes de um agente ter encerrado seus serviços com objetivo de executar
várias operações de limpeza.

```java
73     // Put agent clean-up operations here
74     protected void takeDown() {
75     // Deregister from the yellow pages
76     try {
77         DFService.deregister(this);
78     }
79     catch (FIPAException fe) {
80         fe.printStackTrace();
81     }
82     // Close the GUI
83     myGui.dispose();
84     // Printout a dismissal message
85     System.out.println("Seller-agent "+getAID().getName()+" terminating.");
86 }
```

A classe OfferRequestsServer implementa um dos comportamentos da classe BookSellerAgent. Ao extender a classe jade.core.behaviours.CyclicBehaviour, o método action() repete-se à medida que o setup() invoque-o. Através deste comportamento, o agente vendedor pode atender aos pedidos de oferta recebidos de agentes compradores.
Uma instância da classe jade.lang.acl.MessageTemplate6 possibilita que as mensagens recebidas pelo agente vendedor sejam filtradas. Esta classe especifica templates para serem usados ao chamar o método receive(). Quando um modelo é especificado, o método receive() retorna a primeira correspondência da mensagem, se houver, e ignora todas as mensagens não correspondentes.

Cabe ressaltar que toda mensagem corresponde a instâncias da classe ACLMessage. Esta classe implementa o padrão FIPA-ACL e, assim, disponibiliza um conjunto de atributos que estão de acordo com as especificações FIPA.
Neste caso, espera-se receber a performativa CFP (Call For Proposal) onde o agentes compradores solicitam propostas aos agentes vendedores especificando o nome do livro que desejam comprar. Se o livro solicitado estiver disponível no catálogo local, o agente vendedor responde com uma mensagem PROPOSE especificando o preço. 
Caso contrário, uma mensagem REFUSE é enviada.

```java
108     private class OfferRequestsServer extends CyclicBehaviour {
109         public void action() {
110             MessageTemplate mt = MessageTemplate.MatchPerformative(ACLMessage.CFP);
111             ACLMessage msg = myAgent.receive(mt);
112             if (msg != null) {
113                 // CFP Message received. Process it
114                 String title = msg.getContent();
115                 ACLMessage reply = msg.createReply();
116
117                 Integer price = (Integer) catalogue.get(title);
118                 if (price != null) {
119                     // The requested book is available for sale. Reply with the price
120                     reply.setPerformative(ACLMessage.PROPOSE);
121                     reply.setContent(String.valueOf(price.intValue()));
122                 }
123                 else {
124                     // The requested book is NOT available for sale.
125                     reply.setPerformative(ACLMessage.REFUSE);
126                     reply.setContent("not-available");
127                 }
128                 myAgent.send(reply);
129             }
130             else {
131                 block();
132             }
133         }
134     } // End of inner class OfferRequestsServer
```

De modo semelhante, a classe PurchaseOrdersServer também especifica um comportamento do tipo CyclicBehaviour e aguarda o recebimento de uma performativa específica: ACCEPT_PROPOSAL. Esta é recebida quando o agente comprador aceita a proposta e a venda do livro pode, portanto, ser processada. O agente vendedor remove o livro comprado de seu catálogo e responde com uma mensagem INFORM para notificar o comprador de que a compra foi concluída.

```java
144     private class PurchaseOrdersServer extends CyclicBehaviour {
145         public void action() {
146             MessageTemplate mt = MessageTemplate.MatchPerformative(ACLMessage.ACCEPT_PROPOSAL);
147             ACLMessage msg = myAgent.receive(mt);
148             if (msg != null) {
149                 // ACCEPT_PROPOSAL Message received. Process it
150                 String title = msg.getContent();
151                 ACLMessage reply = msg.createReply();
152
153                 Integer price = (Integer) catalogue.remove(title);
154                 if (price != null) {
155                     reply.setPerformative(ACLMessage.INFORM);
156                     System.out.println(title+" sold to agent "+msg.getSender().getName());
157                 }
158                 else {
159                     // The requested book has been sold to another buyer in the meanwhile.
160                     reply.setPerformative(ACLMessage.FAILURE);
161                     reply.setContent("not-available");
162                 }
163                 myAgent.send(reply);
164             }
165             else {
166                 block();
167             }
168         }
169     } // End of inner class OfferRequestsServer
170 }
```

## Class _BookBuyerAgent_