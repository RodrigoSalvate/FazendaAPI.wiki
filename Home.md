Bem vindo a FazendaAPI wiki!


-- Idealizado como uma forma de prover uma ferramenta customizada para o controle dos animais em uma fazenda e estudar as tecnologias e estratégias de negócio que envolvem o projeto.

-- Abaixo cito as definições básicas do padrões, framework e tecnologias utilizadas como forma de fixação, aprendizado e documentação.

# -- Padrões, Framework e tecnologias utilizadas.  -- 

** UnityOfWork, em tradução livre, Unidade de Trabalho**

###   Definições básicas e vantagens
 - Referência : https://martinfowler.com/eaaCatalog/unitOfWork.html
 - Para um estudo completo : Patterns of Enterprise Application Architecture
by Martin Fowler, with Dave Rice, Matthew Foemmel, Edward Hieatt, Robert Mee, and Randy Stafford

  - Este padrão permite manter uma lista dos objetos afetados por uma transação de negócio e coordenar a escrita das mudanças realizadas e a resolução de possíveis problemas.
  - Amplamente utilizado com o padrão de repositório.
  - Seu uso permite evitar que cada repositório faça uma chamada ao banco de dados. A unidade de trabalho todos os repositórios necessários para a transação e, ao final, identifica tudo que precisa ser feito para alterar o banco de dados.
  - Mantém diversas operações em uma única transação, evita inconsistência nas leituras em objetos que estão sendo rastreados, evita múltiplas chamadas ao banco de dados pelos diversos repositórios.

** Repository Pattern, em tradução livre, Padrão de repositório**

###   Definições básicas e vantagens


** AutoMapper, em tradução livre, Mapeamento automático**

###   Definições básicas e vantagens


** Rest API **

###   Definições básicas e vantagens

** Migrattions **

###   Definições básicas e vantagens