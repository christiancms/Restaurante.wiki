![FATEC ADS](http://www.senacrs.com.br/imagens/logo_senac_impressao.png)

Curso: Análise e Desenvolvimento de Sistemas

Discente: Christian Medeiros de Souza

Orientador Informal: Prof. Me Ângelo Gonçalves da Luz

E-mail: christian.souza@gmail.com

***
### 1. Introdução
O EzzySoft - Controle de pedidos para restaurante é um facilitador tecnológico no segmento de alimentação com ênfase em restaurantes com atendimento por comanda. Os processos são _online_, e isso agiliza a comunicação entre as partes envolvidas e minimiza erros/falhas de comunicação.
Divide-se principalmente em duas frentes: retaguarda ou caixa e coletor de pedidos com acesso aos produtos disponíveis em tempo real.

***
### 2. Motivação / Justificativa
A facilidade na aquisição de dispositivos móveis gerou uma mudança no comportamento das pessoas e isso torna-se mais perceptível na forma de comunicação. Um ótimo caminho para aproximar clientes e consumidores pode ser explorado, fazendo com que abra um lacuna no mercado para o desenvolvimento de uma aplicação capaz de controlar mesas, pedidos, produtos e garçons, estes mesmos que registram as solicitações diretamente nas mesas. Por outro lado chamar uma garçom ou consultar o pedido pelo dispositivo móvel pode aumentar o conforto do cliente e o mantém dentro deste comportamento social.

### 3. Objetivos
* **Objetivo Geral**<br />
Facilitar o controle e aumentar a clareza da comunicação entre cozinha e os pedidos fazendo assim com que reduzam-se os erros de produção por falha de comunicação e auxiliar o **gestor** no andamento da  produção dos alimentos e disponibilidade de bebidas conforme o consumo.

* **Objetivos Específicos**<br />
Para alcançar o objetivo geral será necessário:
1. **Realizar** estudo sobre as tecnologias utilizadas;
2. **Verificar** a comunicação e entre a produção e o garçom assim como entre o mesmo e o cliente;
3. **Projetar** as telas do sistema;
4. **Identificar** qual a melhor forma de realizar os pedidos;
5. **Modelagem** do diagrama ER;
6. **Gerar** Relatórios Gerenciais;
7. **Analisar** a estrutura que recebe as informações e como são organizadas;
8. **Apresentar** relatório para correção de possíveis de falhas;
9. **Implementar** a aplicação;
10 **Efetuar** testes.

### 4. Levantamento de Requisitos
O solicitante expôs as dificuldades e nenhuma ideia foi descartada para o projeto inicial.

* **Requisitos Funcionais**

O projeto possui os seguintes requisitos funcionais:
1. [RF 001] Cadastro, alteração e exclusão de funcionários;
2. [RF 002] Cadastro, alteração e exclusão de mesas;
3. [RF 003] Pedido pelo dispositivo móvel;
4. [RF 004] Notificação de pedido pronto;
5. [RF 005] Alterar margem de lucro por produto;
6. [RF 006] Reservar e liberar mesas;
7. [RF 007] Controle de mesas ocupadas;
8. [RF 008] Visualizar cardápio;
9. [RF 009] Enviar pedido para cozinha;
10. [RF 010] Confirmação de pedidos;
11. [RF 011] Relatórios financeiro de vendas;
12. [RF 012] Relatório de produto por consumo;
13. [RF 013] Relatório de consumo por marca.

* **Requisitos Não Funcionais**

O projeto possui os seguintes requisitos não funcionais:
1. [RNF 001] Interface Amigável;
2. [RNF 002] Tempo de resposta rápido;
3. [RNF 003] Permitir vários usuários simultâneos;
4. [RNF 004] Definir perfis;
5. [RNF 005] Compatível com monitores de toque.

### 5. Tecnologias que serão utilizadas
* [Java](https://www.google.com.br/url?sa=t&rct=j&q=&esrc=s&source=web&cd=3&cad=rja&uact=8&ved=0ahUKEwjirvye9LvWAhVEIpAKHQK8BP0QFgg0MAI&url=http%3A%2F%2Fwww.oracle.com%2Ftechnetwork%2Fjava%2Fjavase%2Fdownloads%2Findex.html&usg=AFQjCNG9HwUyCVwOIeJtJFVQ2YKXrRFNmg) e [Glassfish](https://www.google.com.br/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwiWj8mu9LvWAhWGGZAKHQksBysQFggnMAA&url=http%3A%2F%2Fwww.oracle.com%2Ftechnetwork%2Fmiddleware%2Fglassfish%2Foverview%2Findex.html&usg=AFQjCNGzWLdJ_m8dY5CmTpghqKj7pIwVMQ)
* [MySQL](https://www.google.com.br/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwjXxP2-9LvWAhVFkJAKHZXXDicQFggnMAA&url=https%3A%2F%2Fwww.mysql.com%2F&usg=AFQjCNGCxc1T7h30vd06QX6Hatei7ctdUw)
* [Android](https://www.google.com.br/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwj3vKnO9LvWAhVEGZAKHRIfDwkQFggqMAA&url=https%3A%2F%2Fdeveloper.android.com%2Findex.html&usg=AFQjCNGkXxtm9O-DuiENgyL-cthUfKwegw) e/ou [Cordova](https://www.google.com.br/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwih_dnZ9LvWAhXBvJAKHWcbBEQQFggnMAA&url=http%3A%2F%2Fphonegap.com%2F&usg=AFQjCNG1ra7Js9Qo6QGHtSOloIx4qGEnOA)
* [PrimeFaces](https://www.google.com.br/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwiI393k9LvWAhXIIJAKHfonDesQFggnMAA&url=https%3A%2F%2Fwww.primefaces.org%2F&usg=AFQjCNFHO88XBpeqzaNG2DtOVFhcff1f_A)
* [JS](https://www.google.com.br/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwip16Xx9LvWAhUGTZAKHS9XCsEQFggnMAA&url=https%3A%2F%2Fwww.javascript.com%2F&usg=AFQjCNGCee6O6hzOZ5e_LfIIET3TV_Ewig)
* [CSS](https://www.google.com.br/url?sa=t&rct=j&q=&esrc=s&source=web&cd=4&cad=rja&uact=8&ved=0ahUKEwif7pr89LvWAhWJIZAKHdk3CkQQFgg3MAM&url=https%3A%2F%2Fwww.w3schools.com%2Fcss%2F&usg=AFQjCNEvXkLuuNEtmpmIQfqbK4eHEEga0g)

### 6. Diagramas
* **Modelo ER**
![DIAGRAMAER](https://github.com/christiancms/Restaurante/blob/master/src/main/java/br/com/ezzysoft/restaurante/util/diagrama/diagramaER.png)
 Figura 1 - Modelo de Entidade e Relacionamento
* **Caso de Uso**
![Diagrama de Caso de Uso](https://github.com/christiancms/Restaurante/blob/master/layout/novo/tcc2.png)
 Figura 2 - Diagrama de Casos de Uso

### 7. Leiaute do Sistema<br />
![Tela de Entrada](https://github.com/christiancms/Restaurante/blob/master/layout/novo/login.png)
Figura 3 - Tela de autenticação do Sistema<br />
O usuário deve identificar-se para obter acesso a tela principal do sistema.<br /> 

![Tela de Menu](https://github.com/christiancms/Restaurante/blob/master/layout/novo/menu.png)
Figura 4 - Tela de menu do Sistema<br />
Menu de navegação do recursos, agrupado por categoria.<br />

![ProdutoCad](https://github.com/christiancms/Restaurante/blob/master/layout/novo/produtoCad.png)
Figura 5 - Tela de cadastro de produto<br />
Formulário de preenchimento dos dados que descrevem o produto no sistema.<br />

![Gráfico](https://github.com/christiancms/Restaurante/blob/master/layout/novo/grafProdxMarca.png)
Figura 6 - Modelo de gráfico gerado pelo sistema<br />
Gráfico de representação das vendas de produtos por marcas.<br />

![PDV](https://github.com/christiancms/Restaurante/blob/master/layout/novo/pdv.png)
Figura 7 - Tela do PDV (Ponto de Venda)<br />
Ponto de Venda para receber entrada manual do pedidos e operações de caixa.<br />

![Login Android](https://github.com/christiancms/Restaurante/blob/master/layout/novo/loginAndroid.png)<br />
Figura 8 - Tela de login do Android<br />
O colaborador/garçom deve identificar-se para obter acesso a tela principal do sistema auxiliar.<br />

![Menu Android](https://github.com/christiancms/Restaurante/blob/master/layout/novo/menuAndroid.png)<br />
Figura 9 - Tela de menu do Android<br />
Menu de navegação das principais funcionalidades.<br />

![Cardápio Android](https://github.com/christiancms/Restaurante/blob/master/layout/novo/produtoWS.png)<br />
Figura 10 - Tela de lista de produtos disponíveis<br />
Tela de pedidos de produtos e informação da mesa solicitane.<br />

### 8. Integração
* Consumir web service de produtos no dispositivo móvel
* Produzir web service de pedidos no dispositivo móvel


### 9. Referencial Teórico
* Informações e Conhecimento<br />
    O produto desenvolvido é um software, que será utilizado no ambiente web através do navegador de internet e a sua integração para os pedidos acontecerá no dispositivo móvel Android<SUP>1</SUP>. Visando o apoio a [TI Sustentável](http://www.devmedia.com.br/ti-sustentavel-conceito-solucoes-e-consequencias/29394) os pedidos são realizados sem a necessidade de papéis pelo garçom no dispositivo móvel que pode enviá-los para a aplicação de retaguarda.

* Aplicações Similares<br />
    [Gestão e controle de pedidos, vendas e clientes](https://play.google.com/store/apps/details?id=br.com.meuspedidos&hl=pt_BR)<br />
[Scopi](https://www.scopi.com.br/)<br />
[Goomer](https://goomer.com.br/)<br />
* Tecnologias<br />
    Java - é uma linguagem de programação que usa como paradigma a orientação a objeto.
    IDE Netbeans(Ambiente de Desenvolvimento de Interface), uma estrutura de suporte, que permite que outro projeto de software possa ser organizado e desenvolvido. Assim como Android Studio é um ambiente de desenvolvimento integrado para criação de software em Java para dispositivos móveis.<br />
Algumas funcionalidades disponíveis nas IDE's: <br />
 Editor modo gráfico interativo; <br />
 Integração com o banco de dados; <br />
 Plug-ins que aumentam as funcionalidades da IDE. <br />
Ferramenta de controle de versão GIT que é um repositório de arquivos para o código-fonte de um programa em desenvolvimento. <br />
Armazenagem de dados:<br />
Basicamente é um arquivo ou conjunto de arquivos que guardam algum tipo de informação e que estão relacionadas entre si no formato SQL(Linguagem de Consulta Estruturada).
***
Android<SUP>1</SUP> é o sistema operacional mais usado no mundo conforme [GlobalStats](http://gs.statcounter.com/os-market-share) e geralmente os dispositivos móveis são mais acessíveis financeiramente e isso torna a solução com um custo total menor.

### 10. Cronograma
Atividade | Abr  | Mai | Jun | Jul| Ago | Set | Out | Nov | Dez
------------ | :-------------: | :-------------: | :-------------: | :-------------: | :------------: | :-------------: | :---------: | :--------: | :---------:
Realizar um aprofundamento nas tecnologias utilizadas | V |V | | | | | |
Projetar as telas do sistema | | V | | | | 
Aprimorar as funcionalidades e o design do sistema | |V| | | | | | | |
Desenvolver a modelagem do Diagrama ER | | | V | | | | | | |
Analisar a estrutura | | | V | | | | | | |
Detalhar o processo de comunicação interna | | | V | | | | | | |
Relatório | | | A | | | | | |
Desenvolver o sistema | | | |V| X|X|X|X|
Efetuar testes no sistema | | | | | | | | |X|
Gerar gráfico | | | | | | | | |X|]

### Datas e Prazos
| Mês  | Mar  | Abr  | Mai  |  Jun |
|---|---|---|---|---|
| Anteprojeto | Dia:27  |   |   |   |
|  1º Seminário |   | Dia:01  |   |   |
| 2º Seminário  |   |   |  Dia:13 |   |
| E. Artigo  |   |   |   | Dia:19  |
| S. Final  |   |   |   | Dia:26  |

Legenda:
<br />Concluído: V
<br />Pendente: X
<br />Atrasado: A

### 11. Considerações da Banca
* **Primeira Banca**

|Professor|Consideração|Ajuste|
|---|---|---|
|Ângelo|Faltou indicar as tecnologias a serem utilizadas;<br />Integrar sistemas diferentes?<br />Definir funcionalidades/integração com outros sistemas|Feito|
|Edécio| -Linguagem? (Java e Android)<br />-Cronograma x Objetivos Específicos (iguais)<br />-Android?<br />-Introdução nos itens|Feito|
|Gladimir|-Colocar introdução nos Requisitos Funcionais;<br />-Colocar introdução nos Requisitos Não Funcionais;<br />-Colocar ponto final (ao invés de ponto e vírgula) ao final dos Objetivos Específicos;<br />-Colocar ponto final (ao invés de ponto e vírgula) ao final dos Requisitos Funcionais.|Feito|
* **Segunda Banca**

|Professor|Consideração|Ajuste|
|---|---|---|
|Ângelo|Mostrar a licença.<br />Escrever o README.md|Feito|
|Gladimir|Sugestão: Log de ação ||
### 12. Referências
[Luckow 2015] Luckow,D.H. e De Melo, A.A(2015). Programação Java para Web<br />
[Glauber 2015] Glauber, N.(2015). Dominando o Android - do Básico ao Avançado 2ª Ed<br />
[Deitel 2016] Deitel, P. e Deitel, H(2016). Java 8 - Como programar - 10ª Ed<br />
[Cordeiro 2012] Cordeiro G.(2012) Aplicações Java para a web com JSF e JPA <br />

[Artigo](https://www.overleaf.com/read/hjzncczrcngc#/40282257/)