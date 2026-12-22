# Requisito:
“O usuário pode cadastrar uma conta nova usando um e-mail válido, nome, senha, e escolher entre ‘criar conta com saldo’ e ‘criar conta sem saldo’.”

## Caso 01 – Criação de conta na plataforma:
•	Cenário: Usuário deseja criar conta dentro da plataforma informando os dados solicitados
•	Pré-condição: Usuário está na tela de criação da conta
•	Passos:
1.	Acessar a tela de cadastro através do site com os informes de e-mail, senha, acessar, e registrar;
2.	Clicar em “Registrar”;
3.	Informar os seguintes dados solicitados na nova tela: “E-mail”, “Nome”, “Senha”, “Confirmação de senha”, e escolher entre “Criar conta com saldo” ou “Criar conta sem saldo”;
4.	Clicar em “Cadastrar”;
5.	Receber um feedback de criação da conta, informando o número da conta através de um pop-up com o botão “Fechar”;
6.	Ao clicar em “Fechar”, retornar para a tela de login.
•	Resultado esperado: O sistema exibe uma mensagem de sucesso na criação da conta e permite ao usuário acessar a nova conta criada.

## Caso 02 – Envio com campo(s) em branco:
•	Cenário: Usuário tenta criar uma conta sem preencher todos os campos obrigatórios
•	Pré-condição: Usuário está na tela de criação da conta
•	Passos:
1.	Acessar a tela de cadastro através do site com os informes de e-mail, senha, acessar, e registrar;
2.	Clicar em “Registrar”;
3.	Não informar um ou mais dados dos que foram solicitados na nova tela;
4.	Clicar em “Cadastrar”;
5.	Receber um feedback de erro na criação da conta com os dizeres “Xxxx não pode ser vazio.”, junto a um botão de “Fechar”;
6.	Retornar para a tela de criação de conta.
•	Resultado esperado: O sistema exibe uma mensagem de erro com o nome do campo que não deveria ser deixado em branco.

## Caso 03 – Criação de conta com um e-mail já cadastrado:
•	Cenário: Usuário deseja criar conta dentro da plataforma com um e-mail já cadastrado
•	Pré-condição: Usuário já possui uma conta e está tentando criar outra com o mesmo e-mail
•	Passos:
1.	Acessar a tela de cadastro através do site com os informes de e-mail, senha, acessar, e registrar;
2.	Clicar em “Registrar”;
3.	Informar um e-mail já cadastrado previamente;
4.	Clicar em “Cadastrar”;
5.	Receber um feedback de falha na criação da conta devido à existência de uma conta já ligada ao e-mail informado;
6.	Apresentar através do pop-up de feedback a possibilidade de recuperação de senha ou login;
7.	Ao clicar em “Recuperar senha”, direcionar o usuário para uma tela que possibilite a recuperação da conta;
8.	Ao clicar em “Login”, direcionar o usuário para a tela de login.
•	Resultado esperado: O sistema exibe uma mensagem de erro na criação da conta devido à ligação de uma conta ao e-mail preenchido pelo usuário e disponibiliza as funções de recuperar senha ou fazer login com o e-mail existente.
