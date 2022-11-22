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
## Entrar
Nesta tela o usuário ira inserir seu login e senha, e caso ambos estejam certos ele terá acesso as outras telas.

## Novo Livro
Nesta telo o usuário poderá criar os dados do livro (disponível em [Modelos de Dados](./modelos-de_dados#livro)).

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

## Exportação e Importação Livro
A ser documentada


## Fazer Empréstimo
Nesta tela será possível adicionar uma pessoa ao empréstimo, definir o livro que será emprestado e sua data de devolução que vem uma data calculada por padrão.
