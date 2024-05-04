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

### Caso de Uso 2: Reserva Aula

**Identificador:** UC02

**Nome:** Reserva Aula

**Atores:** Responsável pelo Aluno

**Sumário:** O responsável pelo aluno acessa o sistema para reservar uma aula particular. O sistema verifica a disponibilidade do professor e confirma a reserva se possível.

**Complexidade:** Média.

**Pré-condições:** O responsável pelo aluno deve estar registrado na plataforma e ter permissões para fazer reservas.

**Pós-condição:** A aula é reservada e o professor é notificado, ou o responsável pelo aluno é informado que não foi possível fazer a reserva.

**Pontos de Inclusão:** N/A

**Pontos de Extensão:**
- Cancela Aula - O responsável pelo aluno pode cancelar a reserva da aula.
- Compra da Aula - Após confirmar a reserva, o pagamento é processado pela instituição financeira.

**Fluxo Principal:**
1. O responsável pelo aluno acessa o sistema.
2. Seleciona a opção para reservar uma aula.
3. Escolhe um professor baseado na disponibilidade.
4. Faz uma solicitação de reserva.
5. O sistema verifica se o professor está disponível no horário solicitado.
6. Se estiver disponível, a reserva é confirmada.
7. O professor é notificado da reserva.
8. O pagamento é processado através da instituição financeira associada.

**Fluxos Alternativos:**
- Indisponibilidade do Professor: Se o professor não estiver disponível no horário solicitado, o sistema informa ao responsável pelo aluno para escolher outro horário ou professor.
- Falha no Pagamento: Se houver um problema com o processamento do pagamento, o sistema informa ao responsável pelo aluno sobre a falha na transação.

**Fluxos de Exceção:**
- Permissões Insuficientes: Se o usuário não tiver permissões suficientes para fazer uma reserva, ele será informado pelo sistema.
- Dados Inválidos: Se as informações inseridas forem inválidas ou incompletas durante o processo de reserva ou pagamento, o sistema solicitará correção antes da conclusão do processo.

**Regras de Negócio:**
- Validação dos Dados: As informações inseridas devem ser validadas para garantir que estão corretas.
- Permissões de Acesso: O responsável pelo aluno deve ter permissões adequadas para realizar a reserva.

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

