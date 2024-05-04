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

### Caso de Uso 2: Atualiza Currículo 

**Identificador:** UC02

**Nome:** Atualiza Currículo

**Atores:** Professor, Sistema de Aulas Particulares

**Sumário:** O professor acessa a plataforma e atualiza seu currículo, permitindo que os responsáveis pelos alunos vejam suas qualificações e experiências atualizadas.

**Complexidade:** Baixa.

**Pré-condições:** O professor deve estar registrado na plataforma e ter permissões para editar seu perfil.

**Pós-condição:** O currículo do professor é atualizado no sistema, refletindo as alterações feitas.

**Pontos de Inclusão:** N/A

**Pontos de Extensão:** N/A

**Fluxo Principal:** O professor acessa a plataforma. Ele navega até a seção do perfil e seleciona a opção para editar o currículo. O professor faz as alterações necessárias e salva as mudanças. O sistema atualiza o currículo no perfil do professor.

**Fluxos Alternativos:**
Falha na Atualização - Se ocorrer um erro técnico que impeça a atualização, o sistema deve informar o professor e sugerir uma nova tentativa mais tarde.
Visualização - Os responsáveis pelos alunos podem visualizar o currículo atualizado do professor ao visitar seu perfil.

**Fluxos de Exceção:**
Permissões Insuficientes - Se o professor não tiver permissões suficientes para editar seu currículo, ele será informado pelo sistema.
Dados Inválidos - Se as informações inseridas não forem válidas ou estiverem incompletas, o sistema informará o professor para corrigi-las antes de salvar.

**Regras de Negócio:**
Validação dos Dados - As informações inseridas devem ser validadas pelo sistema para garantir que estão no formato correto.
Permissões de Acesso - O professor deve ter permissões adequadas para realizar alterações em seu próprio currículo.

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