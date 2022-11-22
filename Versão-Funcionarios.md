# Telas
As telas estão disponíveis em https://www.figma.com/community/file/1176031299741420547
- [Entrar](#entrar)
- [Novo Livro](#Novo-Livro)
- [Buscar Livros](#Buscar-Livros)
- [Editar Livro](#Editar-Livro)
- [Gerenciar Livro](#Gerenciar-Livro)
- [Exportação e Importação Livro](#Exportação-e-Importação-Livro)
- [Fazer Empréstimo](#Fazer-Empréstimo)
- [Fechar Empréstimo](#Fechar-Empréstimo)
- [Visualizar Todos Empréstimos](#Visualizar-Todos-Empréstimos)
- [Visualizar Empréstimo](#Visualizar-Empréstimo)
- [Configurações](#Configurações)
Agora  descrição de cada uma das telas, elas estão organizadas em, funcionalidade da tela, ações possíveis e estados possíveis. 
## Entrar
Nesta tela o usuário ira inserir seu login e senha, e caso ambos estejam certos ele terá acesso as outras telas.

E os estados da tela possíveis são:

## Novo Livro
Nesta telo o usuário poderá [registrar](./Funcionalidades#gerenciar-livros) os dados do livro (disponível em [Modelos de Dados](./modelos-de_dados#livro)).

E os estados da tela possíveis são:
- Erro nome duplicado
- Erro valor obrigatório nulo
- Valor invalido de ISBN

## Buscar Livros
Nesta tela o usuário poderá [buscar livros](./Funcionalidades#gerenciar-livros), com base no **nome do autor**, **nome do livro** e as **tags** que do livro, sendo o filtro por tag exclusivo. 
E nela também será possível 
Estados possíveis:
- Nenhuma tag definida
- Adicionando filtro tag
- Remover tag

## Editar Livro
Nesta tela o usuário poderá [editar](./Funcionalidades#gerenciar-livros)  os dados do livro (disponível em [Modelos de Dados](./modelos-de_dados#livro))
Estados possíveis:
- Erro nome já usado
- Erro nome vazio
- Modificando capa
- Adicionando tag
- Removendo tag

## Gerenciar Livro
Nesta tela o usuário visualizara as informações do livro e de quantos foram emprestado, e poderá:
- [Excluir o Livro](./Funcionalidades#gerenciar-livros)
- [Redireccionar para Empréstimo do livro](./Funcionalidades#Fazer-Empr%C3%A9stimo)
- [Redireccionar para Editar Livro](./Funcionalidades#gerenciar-livros)

Estados possíveis:
- Nenhum Exemplar Disponível
- Nenhum Livro no acervo
- Indisponível para fazer emprestimo

## Exportação e Importação Livro
A ser documentada

## Fazer Empréstimo
Nesta tela é onde o empréstimo é feito, será possível adicionar uma pessoa ao empréstimo, definir o livro que será emprestado e sua data de devolução vem uma data calculada por padrão. E nesta tela devera ser mostrado um histórico resumido de todos, destacando pessoas que não devolveram sem justificativa .

Estados possíveis:
- Buscando livro
- Buscando usuario
- Erro Livro indisponível
- Aviso Histórico pessoa com empréstimo não devolvido
- Pessoa já com empréstimo  

## Fechar Empréstimo
Nesta tela o usuário poderá fechar o empréstimo de duas formas
<dl>
  <dt>**Empréstimo devolvido**</dt>
  <dd>O funcionário apenas confirma a devolução do livro e o sistema registra</dd>
  <dt>**Empréstimo não devolvido justificado**</dt>
  <dd>Neste caso a pessoa afirma que não pode devolver o livro, porem informa uma justificativa valida, como ter sido roubada, então é registrado junto a justificativa que o livro foi perdido, ou não caso não haja justificativa ou simplismente a pessoa nunca mais apareça, é apenas registrado o fechamento sem devolução</dd>
  <dd></dd>
</dl>
em todos os casos o funcionário pode adicionar um comentário sobre o fechamento do imprestimo.