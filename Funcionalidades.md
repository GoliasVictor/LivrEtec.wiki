## Funcionalidades
- [Gerenciar livros](#gerenciar-livros)
  - [CRUD Livro](#gerenciar-livros)
  - [Importar Dados Livros](#importar-dados-livros)
  - [Exportar Dados Livros](#exportar-dados-livros)
  - [Gerenciar Autores Livros](#gerenciar-autores-livros) 
    - [CRUD Autores](#gerenciar-autores-livros)
  - [Gerenciar Estante](#gerenciar-estante) 
    - [Visualizar livros](#gerenciar-estante) 
    - [Categorizar estantes](#gerenciar-estante)
- [Gerenciar Emprestimos](#Gerenciar-Emprestimos)
  - [Fazer Empréstimo](#Fazer-Empréstimo)
  - [Fechar Empréstimo](#Fechar-Empréstimo)
    - [Fechar empréstimo devolvido](#Fechar-Empréstimo) 
    - [Fechar empréstimo com perda](#Fechar-Empréstimo) 
  - [Excluir Empréstimo](#Excluir-Empréstimo)
  - [Visualizar Empréstimos](#Visualizar-Empréstimos)
- [Gerenciar pessoas](#Gerenciar-pessoas)
  - [CRUD Pessoa](#CRUD-Pessoa)

## Descrição
### Gerenciar livros
Uma das principais funções do aplicativo é o gerenciamento de quais livros estão na biblioteca, e para isso é necessário as operações básicas, criação, visualização, edição e exclusão. 
As informações que necessitam ser salva dos livros são: 
- Nome
- ISBN
- Autores
- Localização
- Tags

#### Importar Dados Livros
  Sera necessário haver a possibilidade de importar dados vindos de uma planilha Excel.
#### Exportar Dados Livros
  Devera ser possível que seja exportado dados de todos os livros para algum tipo de arquivo excel, json ou csv.
#### Gerenciar Autores Livros
  Necessário apenas funcionalidades básicas de criação, visualização, edição e exclusão.
### Gerenciar Estante  

### Gerenciar Emprestimos
  Outra funcionalidade principal sera o gerenciamento dos empréstimo, 
#### Fazer Empréstimo 
  O aluno ou professor vai até a biblioteca, escolhe o livro que deseja, solicita para o funcionário da biblioteca e ele então registra o livro, a pessoa e quando deve ser devolvido, que por padrão será alguns dias apos a data de registro, e esse tempo está definido nas configurações. E o sistema registra isto.
 No momento do registro deve ser possível ver o histórico de empréstimo daquela pessoa que está pegando emprestado o livro.
#### Fechar empréstimo
 Há dois casos de fechamento de empréstimo

- **Livro Devolvido:**
 Onde o aluno vai até a biblioteca e devolve o livro que tinha pego, estando atrasado ou não, então o funcionário registra a devolução no sistema.
 - **Livro Perdido:**
 Onde é concluído que por algum motivo ouve uma perda do livro por exemplo a pessoa não devolver depois de meses, então o funcionário registra que se perdeu o livro, junto da justificativa desta perda.
#### Visualizar Empréstimos
  Devera ser possível visualizar os empréstimos, tendo alguns filtros sendo eles:
- Por pessoa 
- Por Fechado/Abertos/Todos
- Em atraso

### Gerenciar Pessoas
Ainda precisa ser melhor analisado