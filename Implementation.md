## Index 

* [Context](#context)
* [Environment configuration](#environment-configuration)
* [Class _BookSellerAgent_](#class-bookselleragent)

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
38 // The catalogue of books for sale (maps the title of a book to its price)
39 private Hashtable catalogue;
40 // The GUI by means of which the user can add books in the catalogue
41 private BookSellerGui myGui;
42
43 // Put agent initializations here
44 protected void setup() {
45 // Create the catalogue
46 catalogue = new Hashtable();
47
48 // Create and show the GUI
49 myGui = new BookSellerGui(this);
50 myGui.showGui();
```
