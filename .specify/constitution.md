# Constituição do Projeto — App Barbearia

Este documento define os princípios não negociáveis do projeto. Toda spec, plano
e tarefa criada daqui em diante deve respeitar o que está aqui. Se uma decisão
técnica contradiz este documento, o documento é atualizado primeiro — e só
depois o código muda.

## 1. Stack

- **Backend:** Go (framework leve, ex. Chi ou net/http puro), PostgreSQL,
  migrations com `golang-migrate`.
- **Mobile:** React Native + Expo (TypeScript).
- **Autenticação:** JWT (access token curto + refresh token).
- **Comunicação:** REST/JSON, versionado (`/api/v1/...`), documentado em OpenAPI.
- **Repositórios:** backend e mobile em repositórios separados. A única forma
  de comunicação entre eles é a API REST versionada — nunca acesso direto a
  banco, nem lógica duplicada.

## 2. Perfis de usuário

O app tem dois perfis desde o início:

- **Cliente**: agenda, cancela e acompanha seus atendimentos.
- **Barbeiro/Admin**: gerencia agenda, serviços e visualiza atendimentos do dia.

Perfis diferentes têm permissões diferentes na API (autorização por papel/role,
não só autenticação).

## 3. Princípios de desenvolvimento

- Nenhuma feature de negócio começa a ser implementada sem uma `spec.md`
  aprovada. Specs pequenas, uma por feature — nunca uma spec para "o app
  inteiro".
- Toda entidade de domínio (Cliente, Barbeiro, Serviço, Agendamento) tem
  testes automatizados no backend cobrindo as regras descritas na spec,
  especialmente casos de borda (concorrência, cancelamento, conflito de
  horário).
- Regra de negócio vive no backend. O app mobile só exibe estado e dispara
  chamadas de API — nunca decide, por exemplo, se um cancelamento é "tardio"
  ou se um horário está disponível.
- Erros da API seguem um formato padrão:
  ```json
  { "error": { "code": "SLOT_CONFLICT", "message": "Horário já reservado", "field": null } }
  ```
- Toda mudança de contrato de API (novo campo, novo endpoint, mudança de
  formato) é refletida primeiro no `plan.md` da feature correspondente, antes
  de qualquer código no backend ou no mobile.

## 4. Qualidade e segurança

- Senhas nunca em texto plano — hash com bcrypt ou argon2.
- Tokens JWT com expiração curta (ex. 15 min) + refresh token armazenado de
  forma segura no app (secure storage, não AsyncStorage puro).
- Toda entrada de usuário validada no backend, independente de validação já
  existir no mobile.
- Logs não devem conter dados sensíveis (senha, token completo, dados de
  pagamento quando existirem).

## 5. Fora de escopo por enquanto

- Pagamento online.
- Fila de espera / lista de espera.
- Multi-unidade (mais de uma barbearia no mesmo sistema) — pode virar spec
  futura, mas o modelo de dados inicial não precisa suportar isso ainda.
