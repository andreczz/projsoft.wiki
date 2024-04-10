# Especificação dos Casos de Uso

## André Araújo Haritov Cizotti - 10409439

### Caso de Uso 1: Ocupa agenda do professor

Identificador: UC01

Nome: Ocupa Agenda do Professor

Atores: Responsável pelo aluno, Professor

Sumário: O responsável pelo aluno realiza o pagamento e ocupa a agenda do professor para uma aula particular.

Complexidade: Média.

Regras de Negócio: A agenda só pode ser ocupada após a confirmação do pagamento.

Pré-condições: O responsável deve ter solicitado a aula e efetuado o pagamento.

Pós-condição: A agenda do professor é atualizada, indicando ocupação no horário específico.

Pontos de Inclusão: Realiza Pagamento.

Pontos de Extensão: Desocupa Agenda, Estorna Pagamento em caso de cancelamento.

<hr>

## Giovanni Alves Lavia - 10409448

### Caso de Uso 2: Atualiza currículo

<br>

Identificador: UC02

Nome: Atualiza Currículo.

Atores: Professor.

Sumário: Professor atualiza seu currículo na plataforma para informar os responsáveis pelos alunos.

Complexidade: Baixa.

Regras de Negócio: As informações devem ser verificadas antes da publicação.

Pré-condições: Professor logado na conta.

Pós-condição: Informações atualizadas visíveis para os responsáveis.

<hr>

## Samuel Lopes Pereira - 10403767

### Caso de Uso 3: Realiza pagamento.

<br>

Identificador: UC03

Nome: Realiza Pagamento.

Atores: Responsável pelo Aluno, Sistema Bancário (secundário).

Sumário: Responsável realiza pagamento da aula particular pela plataforma online.

Complexidade: Média.

Regras de Negócio: Pagamentos processados por gateway seguro, notificação enviada ao professor após a confirmação.

Pré-condições: Responsável deve estar logado e ter solicitado a aula.

Pós-condição: Pagamento processado e confirmado, notificação enviada.