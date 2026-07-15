# Spec: Cadastro e Login

## Contexto

Primeira feature do app. Estabelece os dois perfis de usuário (cliente e
barbeiro/admin) e o mecanismo de autenticação que todas as outras features
vão depender.

## User stories

- Como cliente, quero me cadastrar com nome, e-mail/telefone e senha, para
  poder agendar horários.
- Como cliente, quero fazer login, para acessar meus agendamentos.
- Como barbeiro/admin, quero fazer login com uma conta com permissões
  diferentes, para gerenciar minha agenda.
- Como usuário (qualquer perfil), quero recuperar minha senha caso esqueça.

## Critérios de aceitação (EARS)

**Cadastro**
- Quando um novo usuário se cadastra com e-mail já existente, o sistema deve
  rejeitar o cadastro com erro `EMAIL_ALREADY_EXISTS`.
- Quando o cadastro é feito com sucesso, o sistema deve armazenar a senha
  com hash (nunca texto plano) e retornar um par de tokens (access + refresh).
- Se a senha informada tiver menos de 8 caracteres, o sistema deve rejeitar
  o cadastro com erro `WEAK_PASSWORD`.
- O sistema deve, por padrão, criar todo novo cadastro feito pelo app com o
  papel `cliente`. Contas com papel `barbeiro`/`admin` só podem ser criadas
  por um admin já autenticado (não há autocadastro de barbeiro).

**Login**
- Quando um usuário informa e-mail e senha corretos, o sistema deve retornar
  um access token válido por 15 minutos e um refresh token.
- Quando a senha está incorreta, o sistema deve retornar erro genérico
  `INVALID_CREDENTIALS` (não revelar se o e-mail existe ou não).
- Após 5 tentativas de login incorretas seguidas para o mesmo e-mail em um
  intervalo de 15 minutos, o sistema deve bloquear novas tentativas
  temporariamente (`TOO_MANY_ATTEMPTS`).

**Sessão**
- Quando o access token expira, o app deve usar o refresh token para obter
  um novo access token sem pedir login novamente ao usuário.
- Quando o refresh token também está expirado ou é inválido, o sistema deve
  exigir novo login.

**Recuperação de senha**
- Quando o usuário solicita recuperação de senha, o sistema deve enviar um
  link/código de redefinição para o e-mail cadastrado, válido por 30 minutos.
- O sistema não deve informar se o e-mail existe ou não na base (evitar
  enumeração de usuários).

## Fora de escopo desta spec

- Login social (Google/Apple) — feature futura.
- Verificação de e-mail por confirmação (pode ser adicionado depois sem
  quebrar o modelo atual).
- Painel de criação de contas de barbeiro (fica como spec separada, depende
  de existir um admin logado).

## Perguntas em aberto

- Login por e-mail, telefone, ou os dois? (assumindo e-mail como identificador
  único nesta versão; telefone pode ser campo opcional de contato)
