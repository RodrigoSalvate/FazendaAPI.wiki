Bem vindo a FazendaAPI wiki!


-- Idealizado como uma forma de prover uma ferramenta customizada para o controle dos animais em uma fazenda e estudar as tecnologias e estratégias de negócio que envolvem o projeto.

-- Abaixo cito as definições básicas do padrões, framework e tecnologias utilizadas como forma de fixação, aprendizado e documentação. 

# -- Padrões, Framework e tecnologias utilizadas.  -- 

## UnityOfWork, em tradução livre, Unidade de Trabalho

###   Definições básicas e vantagens 

  - Este padrão permite manter uma lista dos objetos afetados por uma transação de negócio e coordenar a escrita das mudanças realizadas e a resolução de possíveis problemas.
  - Amplamente utilizado com o padrão de repositório.
  - Seu uso permite evitar que cada repositório faça uma chamada ao banco de dados. A unidade de trabalho todos os repositórios necessários para a transação e, ao final, identifica tudo que precisa ser feito para alterar o banco de dados.
  - Mantém diversas operações em uma única transação, evita inconsistência nas leituras em objetos que estão sendo rastreados, evita múltiplas chamadas ao banco de dados pelos diversos repositórios.

## Repository Pattern, em tradução livre, Padrão de repositório

###   Definições básicas e vantagens

  - Encapsula o conjunto de objetos persistidos em um banco de dados e as operações realizadas sobre eles.
  - Permite realizar a persistência dos objetos e separar a lógica de acesso a dados na camada de domínio. Esse comportamento entrega um desacoplamento da camada de Domínio da camada de acesso a dados.
  - Sua implementação consiste em gerar uma inteface de repositório para cada entidade do domínio e defirnir lógica que deverá existir nas classes que as implementam.
  - Amplamente utilizada com recurso de generalização. Isso faz com que seja possível criar uma única interface com a lógica de acesso a dados que deverá ser implementada. As classes podem implementar essa interface de forma especializada, passando o tipo (neste caso, qual entidade será especializada) para a interface. Uma outra abordagem é generalizar também a classe de implementação, fazendo com que a lógica base de acesso a dados seja implementada uma única vez.
 

## AutoMapper, em tradução livre, Mapeamento automático

###   Definições básicas e vantagens

  - Biblioteca simples e funcional utilizada para facilitar e evitar a repetição da codificação de mapeamento de um objeto para o outro. Usado neste projeto para mapear um Objeto de Transferência de Dados (DTO - Data transfer Object) em uma entidade de domínio.
 - Sua funcionalidade não se limita à isso, diversas formas de mapeamento objeto - objeto podem ser realizadas e/ou customizadas. Incluindo a customização de mapeamento de propriedades entre os objetos.

## Objeto de transferência de Dados (DTO - Data transfer Object)

###   Definições básicas e vantagens


** Rest API **

###   Definições básicas e vantagens

** Migrattions **

###   Definições básicas e vantagens

# Referências 

 - https://martinfowler.com/eaaCatalog/unitOfWork.html
 - Para um estudo completo : Patterns of Enterprise Application Architecture
by Martin Fowler, with Dave Rice, Matthew Foemmel, Edward Hieatt, Robert Mee, and Randy Stafford
 - http://www.macoratti.net/15/07/net_amap1.htm
 - https://automapper.org
 
