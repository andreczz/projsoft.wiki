# Especificação dos Casos de Uso

## André Araújo Haritov Cizotti - 10409439

### Caso de Uso 1: Cancela Aula

**Identificador:** UC01

**Nome:** Cancela Aula

**Atores:** Responsável pelo Aluno

**Sumário:** O responsável pelo aluno acessa o sistema para cancelar uma aula particular previamente reservada. O sistema processa o cancelamento e atualiza o status da aula, em seguida, o caso de uso "Desocupa Agenda do Professor e estorna compra" é acionado.

**Complexidade:** Baixa.

**Pré-condições:** O responsável pelo aluno deve estar registrado na plataforma e ter uma aula previamente reservada.

**Pós-condição:** A aula é cancelada no sistema e o professor é notificado sobre o cancelamento.

**Pontos de Inclusão:** N/A

**Pontos de Extensão:** N/A

**Fluxo Principal:**
1. O responsável pelo aluno acessa o sistema.
2. Navega até a seção de aulas reservadas.
3. Seleciona a aula que deseja cancelar.
4. Solicita o cancelamento da aula.
5. O sistema verifica a solicitação e processa o cancelamento.
6. O professor é notificado sobre o cancelamento da aula.
7. O sistema atualiza o status da aula para 'cancelada'.

**Fluxos Alternativos:**
- Taxa de Cancelamento: Se o cancelamento ocorrer após o prazo permitido, o sistema informará sobre uma possível taxa de cancelamento.

**Fluxos de Exceção:**
- Aula Não Encontrada: Se a aula não for encontrada ou já tiver sido cancelada, o sistema informará o responsável pelo aluno.
- Permissões Insuficientes: Se o responsável pelo aluno não tiver permissões suficientes para cancelar a aula, ele será informado pelo sistema.

**Regras de Negócio:**
- Política de Cancelamento: O sistema deve seguir a política de cancelamento estabelecida, incluindo prazos e taxas.
- Notificação de Cancelamento: O professor deve ser notificado imediatamente após o cancelamento ser efetuado.

<hr>

## Giovanni Alves Lavia - 10409448

### Caso de Uso 2: Reserva Aula

**Identificador:** UC02

**Nome:** Reserva Aula

**Atores:** Responsável pelo Aluno

**Sumário:** O responsável pelo aluno acessa o sistema, identifica a aula que deseja agendar e então reserva uma aula particular com o professor e horário de preferência. Isso ocorre após a compra da aula na matéria desejada. O sistema verifica a disponibilidade do professor e confirma a reserva se possível.

**Complexidade:** Média.

**Pré-condições:** O responsável pelo aluno deve estar registrado na plataforma, ter permissões para fazer reservas e previamente ter feito a compra de uma ou mais aulas.

**Pós-condição:** A aula é reservada e o professor é notificado, ou o responsável pelo aluno é informado que não foi possível fazer a reserva.

**Pontos de Inclusão:** N/A

**Pontos de Extensão:**
- Cancela Aula - O responsável pelo aluno pode cancelar a reserva da aula.
- Compra da Aula - Após confirmar a reserva, o pagamento é processado pela instituição financeira.

**Fluxo Principal:**

1.O responsável pelo aluno acessa o sistema.
2.Seleciona a opção para reservar uma aula já comprada.
3.Escolhe um professor baseado na disponibilidade.
4.Faz uma solicitação de reserva.
5.O sistema verifica se o professor está disponível no horário solicitado.
6.Se estiver disponível, a reserva é confirmada.
7.O professor é notificado da reserva.

**Fluxos Alternativos:**
- Indisponibilidade do Professor: Se o professor não estiver disponível no horário solicitado, o sistema informa ao responsável pelo aluno para escolher outro horário ou professor e então direciona o responsável para a escolha de outro professor.

**Fluxos de Exceção:**
- Permissões Insuficientes: Se o usuário não tiver permissões suficientes para fazer uma reserva, ele será informado pelo sistema.
- Dados Inválidos: Se as informações inseridas forem inválidas ou incompletas durante o processo de reserva ou pagamento, o sistema solicitará correção antes da conclusão do processo.

**Regras de Negócio:**
- Validação dos Dados: As informações inseridas devem ser validadas para garantir que estão corretas.
- Permissões de Acesso: O responsável pelo aluno deve ter permissões adequadas para realizar a reserva.

<hr>

## Samuel Lopes Pereira - 10403767

### Caso de Uso 3: Compra da Aula

**Identificador:** UC03

**Nome:** Compra da Aula

**Atores:** Responsável pelo Aluno, Sistema de Aulas Particulares, Instituição Financeira.

**Sumário:** Após verificar o catálogo de opções de matérias e aulas, o responsável compra uma aula ou mais de acordo com sua necessidade, para depois efetuar a escolha do professor e agendar o horário. As aulas compradas ficam disponíveis em uma aba separada onde é feito a reserva da aula na agenda do professor escolhido. A compra é feita com cartão de crédito e por isso interage com a instituição financeira para completar a transação.

**Complexidade:** Média.

**Pré-condições:** O responsável deve estra cadastrado na plataforma e pré-selecionado a matéria desejada.

**Pós-condição:** O pagamento é efetuado com sucesso e a aula é confirmada no sistema.

**Pontos de Inclusão:** N/A

**Pontos de Extensão:** N/A

**Fluxo Principal:**
1. O responsável pelo aluno acessa o sistema após o cadastro.
2. Seleciona a opção para realizar o pagamento da matéria desejada.
3. Insere os detalhes de pagamento necessários (pagamento via cartão de crédito).
4. O sistema envia a solicitação de pagamento para a instituição financeira.
5. A instituição financeira processa o pagamento.
6. O sistema recebe a confirmação do pagamento.
7. A aula é confirmada e então o responsável pelo aluno pode agora selecionar o professor, data e hora de acordo com disponibilidade.

**Fluxos Alternativos:**
- Falha no Pagamento: Se o pagamento não for processado com sucesso pela instituição financeira, o sistema informará o responsável pelo aluno e solicitará uma nova tentativa de pagamento.

**Fluxos de Exceção:**
- Dados de Pagamento Inválidos: Se os detalhes de pagamento inseridos forem inválidos, o sistema solicitará que o responsável pelo aluno corrija os dados antes de prosseguir.
- Permissões Insuficientes: Se o responsável pelo aluno não tiver permissões suficientes para realizar o pagamento, ele será informado pelo sistema.
- Pagamento Duplicado: O sistema identifica a falha e estorna o valor indevido.

**Regras de Negócio:**
- Validação dos Dados de Pagamento: O sistema deve validar os detalhes de pagamento para garantir que estão corretos e completos.
- Confirmação de Pagamento: O sistema deve garantir que a confirmação do pagamento seja recebida antes de confirmar a aula no sistema.
