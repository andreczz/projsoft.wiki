# Especificação dos Casos de Uso

## André Araújo Haritov Cizotti - 10409439

###  Caso de Uso 1: Ocupa Agenda do Professor
 **Identificador:** UC01

 **Nome:** Ocupa Agenda do Professor

 **Atores:** Responsável pelo aluno, Instituição Financeira

 **Sumário:** O responsável pelo aluno adiciona o cartão na plataforma e confirma a aula, ocupando a agenda do professor após a confirmação do pagamento.

 **Complexidade:** Média.

**Pré-condições:**
O responsável deve ter escolhido o professor e solicitado a aula.
Adicionou o cartão na plataforma e confirmou a solicitação da aula.
A instituição financeira confirmou o pagamento.

**Pós-condição:**
A agenda do professor é atualizada, indicando ocupação no horário específico para realizar as atividades educacionais planejadas.

**Pontos de Inclusão:** 
Confirma Pagamento pela Instituição Financeira.
Escolhe Professor e Solicita Aula pelo Responsável pelo Aluno.

**Pontos de Extensão:**
Desocupa Agenda em caso de cancelamento da aula ou falha na confirmação do pagamento.
Estorna Pagamento em caso de cancelamento da solicitação da aula ou falha técnica.

**Fluxo Principal:**
O responsável pelo aluno escolhe o professor e solicita a aula.
O responsável adiciona o cartão na plataforma e confirma a solicitação da aula.
A instituição financeira confirma o pagamento.
A agenda do professor é atualizada, indicando ocupação no horário específico para realizar as atividades educacionais planejadas.

**Fluxos Alternativos:**
Alteração de Horários: O responsável pelo aluno pode optar por alterar apenas alguns horários, sem necessidade de ocupar toda a agenda.
Cancelamento: O responsável pelo aluno pode cancelar a ocupação a qualquer momento antes da confirmação final.

**Fluxos de Exceção:**
Falha na Ocupação: Se ocorrer um erro técnico que impeça a ocupação, o sistema deve informar o responsável pelo aluno e sugerir uma nova tentativa mais tarde.
Falha na Confirmação do Pagamento: Se a instituição financeira não conseguir confirmar o pagamento, o sistema deve informar o responsável pelo aluno e sugerir uma nova tentativa mais tarde.

**Regras de Negócio:**
Validação de Dados: As informações inseridas devem ser validadas para garantir que estão no formato correto.
Permissões de Acesso: O responsável pelo aluno deve ter permissões adequadas para realizar ocupações na agenda.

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

* Fluxo Principal:
1. O usuário acessa a seção de currículo.
1. Seleciona a opção para atualizar informações.
1. Insere as novas informações nos campos relevantes.
1. Confirma a atualização dos dados.
* Fluxos Alternativos:
1. Alteração de Informações: O usuário pode optar por alterar apenas algumas informações, sem necessidade de atualizar todo o currículo.
1. Cancelamento: O usuário pode cancelar a atualização a qualquer momento antes da confirmação final.
* Fluxos de Exceção:
1. Falha na Atualização: Se ocorrer um erro técnico que impeça a atualização, o sistema deve informar o usuário e sugerir uma nova tentativa mais tarde.
* Regras de Negócio:
1. Validação de Dados: As informações inseridas devem ser validadas para garantir que estão no formato correto.
1. Permissões de Acesso: O usuário deve ter permissões adequadas para realizar atualizações no currículo.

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

* Fluxo Principal:
1. O usuário acessa a seção de pagamento.
1. Seleciona a opção para realizar um pagamento.
1. Insere as informações necessárias nos campos relevantes (por exemplo, valor, método de pagamento).
1. Confirma a realização do pagamento.
* Fluxos Alternativos:
1. Alteração de Método de Pagamento: O usuário pode optar por alterar o método de pagamento antes de confirmar a transação.
1. Cancelamento: O usuário pode cancelar o pagamento a qualquer momento antes da confirmação final.
* Fluxos de Exceção:
1. Falha no Pagamento: Se ocorrer um erro técnico que impeça o pagamento, o sistema deve informar o usuário e sugerir uma nova tentativa mais tarde.
* Regras de Negócio:
1. Validação de Dados: As informações inseridas devem ser validadas para garantir que estão no formato correto.
1. Permissões de Acesso: O usuário deve ter permissões adequadas para realizar pagamentos.