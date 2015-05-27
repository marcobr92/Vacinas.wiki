**Vacinas**

**Descrição**

Vacinas nasceu da necessidade de se modernizar o modelo atual de carteiras de vacinação. 
Percebemos que devido a perda, mal armazenamento, falhas de registro ou incerteza se determinada vacina foi tomada, diversas pessoas acabam tendo que tomar novamente ou imaginam estar protegidas erroneamente.
Focando em atuar nessa necessidade, desenvolvemos um sistema que será utilizado em clinicas e postos de vacinação, realizando o registro de usuários e as vacinas tomadas, focando inicialmente em vacinas da gripe.

**Uso**

O sistema é utilizado pela enfermeira ou atendente do posto de saúde, que cadastra o usuário com seu nome, cpf (que será utilizado como login) e uma senha numérica.
Para cada usuário, temos:

* Registro de uma vacina tomada, informando a data para registro e criando um código de identificação para a dose tomada.
* Listagem de vacinas, exibindo código e data.
* Modificação de vacina, informando o código e a data correta para alteração.
* Exclusão de vacina, informado o código da dose.

**Desenvolvimento**

O sistema foi desenvolvido em java e gerado um arquivo . jar para execução em qualquer plataforma.
Para executar, basta ir ao local do arquivo via terminal e utilizar o comado "java -jar vacinas.jar".

O banco utilizado foi o sql server e realizado a comunicação de login e CRUD de doses com JDBC.
Foram criado duas tabelas:
* usuario
  com os valores: nome[varchar], cpf[varchar], senha[varchar]
* dose
  com os valores: idDose[int], data[varchar], cpf[varchar]

**Versionamento e produção**

Para o versionamento do sistema utilizamos o GitHub e o codigo esta disponivel em: https://github.com/marcobr92/Vacinas 

Desenvolvido por Marco Aurélio Martins Beraldi e Thiago Mendes de Souza.
