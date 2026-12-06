# ETAPA 2: BACKLOG DO PRODUTO REFINADO

> Nesta etapa, as dez funcionalidades do Product Backlog (v1) do **TaskEasy** foram desdobradas em **31 histórias de usuário** no formato Connextra, com critérios de aceitação em BDD (Gherkin), estimativas em Planning Poker, dependências, wireframes de baixa fidelidade e validação INVEST.

---

## 1. Artefatos da Etapa 1

Consulte os seguintes artefatos da etapa anterior para alinhar o contexto e as decisões que fundamentam esta etapa.

| Artefato | Localização | Propósito |
| :---- | :---- | :---- |
| **Visão do Produto** | [`../01_descoberta/01_visao_do_produto.md`](../01_descoberta/01_visao_do_produto.md) | Estabelece a proposta de valor e diferencial competitivo |
| **Personas** | [`../01_descoberta/02_personas.md`](../01_descoberta/02_personas.md) | Define os públicos-alvo, dores e expectativas |
| **Product Backlog (v1)** | [`../01_descoberta/03_product_backlog.md`](../01_descoberta/03_product_backlog.md) | Lista as funcionalidades preliminares e sua priorização |

### 1.1 Rastreabilidade entre a Etapa 1 e a Etapa 2

| Funcionalidade (Etapa 2) | Item do Backlog v1 | Onda | Histórias |
| :-- | :-- | :--: | :-- |
| **FN-01** Conta de usuário | F1 | 1 | HU-001 a HU-004 |
| **FN-02** Cadastro de tarefa | F2 | 1 | HU-005 a HU-007 |
| **FN-03** Data de vencimento | F3 | 1 | HU-008 a HU-010 |
| **FN-04** Lista de tarefas | F4 | 2 | HU-011 a HU-013 |
| **FN-05** Edição de tarefa | F5 | 2 | HU-014 a HU-016 |
| **FN-06** Exclusão de tarefa | F6 | 2 | HU-017 a HU-019 |
| **FN-07** Conclusão de tarefa | F7 | 3 | HU-020 a HU-022 |
| **FN-08** Filtro por situação | F8 | 3 | HU-023 a HU-025 |
| **FN-09** Ordenação por vencimento | F9 | 4 | HU-026 a HU-028 |
| **FN-10** Contadores de tarefas | F10 | 4 | HU-029 a HU-031 |

**Personas utilizadas nas histórias:**

- **Marina Costa** — estudante universitária, 21 anos; precisa acompanhar prazos de trabalhos e saber rapidamente o que fazer hoje.
- **Pedro Almeida** — assistente administrativo, 30 anos; precisa de algo simples para separar tarefas pendentes e concluídas.

---

## 2. BACKLOG DO PRODUTO REFINADO

> **Esta tabela consolida todas as histórias de usuário** do MVP, priorizada por funcionalidades e sequência de desenvolvimento (ondas definidas na Etapa 1).

### 2.1 Legenda de prioridade da tabela

- 🔴 **CRÍTICA**: Essencial para MVP; sem ela o produto não funciona
- 🟠 **ALTA**: Muito importante; afeta experiência do usuário ou negócio significativamente
- 🟡 **MÉDIA**: Importante; agrega valor complementar
- 🟢 **BAIXA**: Implementar se houver tempo no sprint

**Legenda de status:** ⬜ Não iniciado | 🔄 Em Progresso | ✅ Concluído | ⛔ Bloqueado

### 2.2 Tabela Consolidada

| ID | Funcionalidade | História de Usuário (Connextra) | Prioridade | Estimativa | Status |
| :---- | :---- | :---- | :---- | :---- | :---- |
| **HU-001** | FN-01 | Como uma estudante (Marina), eu quero criar uma conta com e-mail e senha, para que minhas tarefas fiquem guardadas em um espaço só meu. | 🔴 CRÍTICA | 5 | ⬜ Não iniciado |
| **HU-002** | FN-01 | Como um trabalhador (Pedro), eu quero entrar no sistema com meu e-mail e senha, para que eu acesse minhas tarefas de qualquer computador. | 🔴 CRÍTICA | 3 | ⬜ Não iniciado |
| **HU-003** | FN-01 | Como um trabalhador (Pedro), eu quero sair da minha conta, para que outras pessoas que usam o mesmo computador não vejam minhas tarefas. | 🟠 ALTA | 2 | ⬜ Não iniciado |
| **HU-004** | FN-01 | Como um trabalhador (Pedro), eu quero que somente eu tenha acesso às tarefas que cadastrei, para que minhas atividades profissionais e pessoais fiquem privadas. | 🔴 CRÍTICA | 3 | ⬜ Não iniciado |
| **HU-005** | FN-02 | Como uma estudante (Marina), eu quero cadastrar uma tarefa com título e descrição, para que eu não dependa de anotações espalhadas em papéis. | 🔴 CRÍTICA | 3 | ⬜ Não iniciado |
| **HU-006** | FN-02 | Como um(a) usuário(a) do TaskEasy, eu quero ser avisado quando o título não for informado ou for longo demais, para que eu corrija o cadastro antes de salvar. | 🟠 ALTA | 2 | ⬜ Não iniciado |
| **HU-007** | FN-02 | Como uma estudante (Marina), eu quero adicionar uma tarefa digitando apenas o título na própria lista, para que eu registre atividades rapidamente entre uma aula e outra. | 🟡 MÉDIA | 2 | ⬜ Não iniciado |
| **HU-008** | FN-03 | Como uma estudante (Marina), eu quero definir uma data de vencimento ao cadastrar uma tarefa, para que eu saiba até quando cada trabalho deve ser entregue. | 🟠 ALTA | 2 | ⬜ Não iniciado |
| **HU-009** | FN-03 | Como uma estudante (Marina), eu quero ser avisada quando informar uma data de vencimento inválida, para que eu não registre prazos errados. | 🟠 ALTA | 2 | ⬜ Não iniciado |
| **HU-010** | FN-03 | Como uma estudante (Marina), eu quero ver um destaque nas tarefas que vencem hoje ou que já venceram, para que eu não perca datas de entrega. | 🟡 MÉDIA | 3 | ⬜ Não iniciado |
| **HU-011** | FN-04 | Como um(a) usuário(a) do TaskEasy, eu quero visualizar minhas tarefas em uma lista com título, vencimento e situação, para que eu saiba rapidamente o que precisa ser feito. | 🔴 CRÍTICA | 3 | ⬜ Não iniciado |
| **HU-012** | FN-04 | Como um(a) novo(a) usuário(a), eu quero ver uma mensagem orientativa quando não houver tarefas, para que eu entenda como começar a usar o sistema. | 🟠 ALTA | 1 | ⬜ Não iniciado |
| **HU-013** | FN-04 | Como um trabalhador (Pedro), eu quero abrir os detalhes de uma tarefa, para que eu consulte a descrição completa da atividade. | 🟡 MÉDIA | 2 | ⬜ Não iniciado |
| **HU-014** | FN-05 | Como um trabalhador (Pedro), eu quero editar o título e a descrição de uma tarefa, para que as informações continuem corretas quando a demanda mudar. | 🟠 ALTA | 3 | ⬜ Não iniciado |
| **HU-015** | FN-05 | Como uma estudante (Marina), eu quero alterar ou remover a data de vencimento de uma tarefa, para que o prazo acompanhe mudanças no calendário das aulas. | 🟡 MÉDIA | 2 | ⬜ Não iniciado |
| **HU-016** | FN-05 | Como um(a) usuário(a) do TaskEasy, eu quero cancelar uma edição sem salvar, para que alterações feitas por engano sejam descartadas. | 🟢 BAIXA | 1 | ⬜ Não iniciado |
| **HU-017** | FN-06 | Como um trabalhador (Pedro), eu quero excluir uma tarefa após confirmar a ação, para que a lista mantenha apenas atividades que ainda importam. | 🟠 ALTA | 2 | ⬜ Não iniciado |
| **HU-018** | FN-06 | Como um trabalhador (Pedro), eu quero desistir da exclusão na tela de confirmação, para que eu não perca uma tarefa por um clique acidental. | 🟠 ALTA | 1 | ⬜ Não iniciado |
| **HU-019** | FN-06 | Como um trabalhador (Pedro), eu quero ser avisado quando uma exclusão não puder ser concluída, para que eu saiba que a tarefa continua registrada. | 🟡 MÉDIA | 2 | ⬜ Não iniciado |
| **HU-020** | FN-07 | Como uma estudante (Marina), eu quero marcar uma tarefa como concluída, para que eu acompanhe o que já finalizei. | 🟠 ALTA | 2 | ⬜ Não iniciado |
| **HU-021** | FN-07 | Como uma estudante (Marina), eu quero reabrir uma tarefa marcada como concluída por engano, para que ela volte a aparecer como pendente. | 🟡 MÉDIA | 1 | ⬜ Não iniciado |
| **HU-022** | FN-07 | Como um trabalhador (Pedro), eu quero que tarefas concluídas tenham aparência diferente das pendentes, para que eu distinga as duas situações de relance. | 🟠 ALTA | 2 | ⬜ Não iniciado |
| **HU-023** | FN-08 | Como um trabalhador (Pedro), eu quero filtrar a lista para exibir somente tarefas pendentes ou somente concluídas, para que eu foque no que interessa no momento. | 🟡 MÉDIA | 3 | ⬜ Não iniciado |
| **HU-024** | FN-08 | Como um trabalhador (Pedro), eu quero voltar a exibir todas as tarefas após aplicar um filtro, para que eu tenha novamente a visão completa da lista. | 🟡 MÉDIA | 1 | ⬜ Não iniciado |
| **HU-025** | FN-08 | Como um(a) usuário(a) do TaskEasy, eu quero ver uma mensagem quando o filtro escolhido não tiver tarefas, para que eu não pense que meus dados foram perdidos. | 🟡 MÉDIA | 1 | ⬜ Não iniciado |
| **HU-026** | FN-09 | Como uma estudante (Marina), eu quero ordenar as tarefas pela data de vencimento, da mais próxima para a mais distante, para que eu priorize as entregas urgentes. | 🟡 MÉDIA | 3 | ⬜ Não iniciado |
| **HU-027** | FN-09 | Como uma estudante (Marina), eu quero que tarefas sem data de vencimento apareçam ao final da ordenação, para que elas não escondam as tarefas com prazo. | 🟡 MÉDIA | 1 | ⬜ Não iniciado |
| **HU-028** | FN-09 | Como uma estudante (Marina), eu quero alternar entre a ordenação por vencimento e a ordem de cadastro, para que eu escolha a visualização mais útil no momento. | 🟢 BAIXA | 2 | ⬜ Não iniciado |
| **HU-029** | FN-10 | Como um trabalhador (Pedro), eu quero ver a quantidade de tarefas pendentes e concluídas, para que eu tenha uma visão rápida do andamento das minhas atividades. | 🟡 MÉDIA | 2 | ⬜ Não iniciado |
| **HU-030** | FN-10 | Como um trabalhador (Pedro), eu quero que os contadores sejam atualizados após cadastrar, concluir, reabrir ou excluir tarefas, para que os números sempre reflitam a lista real. | 🟡 MÉDIA | 2 | ⬜ Não iniciado |
| **HU-031** | FN-10 | Como uma estudante (Marina), eu quero clicar em um contador para ver as tarefas daquela situação, para que eu chegue mais rápido ao que preciso. | 🟢 BAIXA | 2 | ⬜ Não iniciado |

**Resumo do esforço por onda:**

| Onda | Funcionalidades | Histórias | Pontos |
| :--: | :-- | :--: | :--: |
| 1 | FN-01, FN-02, FN-03 | 10 | 27 |
| 2 | FN-04, FN-05, FN-06 | 9 | 17 |
| 3 | FN-07, FN-08 | 6 | 10 |
| 4 | FN-09, FN-10 | 6 | 12 |
| **Total** | **10** | **31** | **66** |

> Nenhuma história recebeu estimativa de 8 ou 13 pontos. A maior história (HU-001, 5 pontos) concentra validações de cadastro e o armazenamento seguro da senha (RNF.5); ainda assim cabe em um sprint.

---

## 2.3. ESPECIFICAÇÃO DETALHADA DAS HISTÓRIAS DE USUÁRIO

> **Regras gerais adotadas nos critérios:** o título da tarefa é obrigatório e tem até 100 caracteres; a descrição é opcional e tem até 500 caracteres; a data de vencimento é opcional, no formato `dd/mm/aaaa`; toda tarefa nasce com a situação **Pendente**; a data de referência dos exemplos é **10/03/2027**.

---

### FN-01: Conta de Usuário

> **Valor de Negócio:** Sem conta não há como associar as tarefas a uma pessoa. O cadastro, o acesso e a saída da conta garantem que Marina e Pedro encontrem as próprias tarefas em qualquer dispositivo e que essas informações não sejam vistas por terceiros (RNF.5 e RNF.6). É a base de todas as demais funcionalidades.

#### HU-001: Criar conta de usuário

**Descrição (Padrão Connextra):**

```
Como uma estudante (Marina),
eu quero criar uma conta com e-mail e senha,
para que minhas tarefas fiquem guardadas em um espaço só meu.
```

**Dependências:**

- [x] Nenhuma (história independente)
- [ ] Depende de: —

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** 🔴 CRÍTICA

**Wireframe:** [wireframe-conta-de-usuario.png](./img/wireframe-conta-de-usuario.png) — tela "Criar conta"

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Criar conta de usuário

  Cenário 1: Usuária cria conta com dados válidos
    Dado que a usuária está na página "Criar conta"
    E o e-mail "marina@email.com" não está registrado no sistema
    Quando a usuária preenche os campos:
      | Campo                | Valor            |
      | E-mail               | marina@email.com |
      | Senha                | Estudo@2027      |
      | Confirmação de Senha | Estudo@2027      |
    E clica no botão "Criar conta"
    Então o sistema cria a conta com a senha armazenada como hash
    E exibe a mensagem "Conta criada com sucesso!"
    E redireciona a usuária para a página "Entrar"

  Cenário 2: E-mail já registrado [Exceção]
    Dado que o e-mail "pedro@email.com" já está registrado
    Quando a usuária tenta criar uma conta com o e-mail "pedro@email.com"
    Então o sistema exibe a mensagem de erro "E-mail já registrado"
    E não cria uma nova conta
    E mantém a usuária na página "Criar conta"

  Cenário 3: Senha com menos de 8 caracteres [Validação]
    Dado que a usuária está na página "Criar conta"
    Quando preenche a senha e a confirmação com "123"
    E clica no botão "Criar conta"
    Então o sistema exibe a mensagem de erro "A senha deve ter no mínimo 8 caracteres"
    E não cria uma nova conta

  Cenário 4: Senhas não conferem [Validação]
    Dado que a usuária está na página "Criar conta"
    Quando preenche a senha com "Estudo@2027" e a confirmação com "Estudo@2028"
    E clica no botão "Criar conta"
    Então o sistema exibe a mensagem de erro "As senhas não conferem"
    E não cria uma nova conta
```

---

#### HU-002: Entrar no sistema

**Descrição (Padrão Connextra):**

```
Como um trabalhador (Pedro),
eu quero entrar no sistema com meu e-mail e senha,
para que eu acesse minhas tarefas de qualquer computador.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: HU-001 (é preciso existir uma conta)

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** 🔴 CRÍTICA

**Wireframe:** [wireframe-conta-de-usuario.png](./img/wireframe-conta-de-usuario.png) — tela "Entrar"

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Entrar no sistema

  Cenário 1: Login com credenciais válidas
    Dado que existe uma conta com o e-mail "pedro@email.com" e a senha "Trabalho@30"
    E o usuário está na página "Entrar"
    Quando informa o e-mail "pedro@email.com" e a senha "Trabalho@30"
    E clica no botão "Entrar"
    Então o sistema inicia a sessão do usuário
    E redireciona para a página "Minhas tarefas"
    E exibe o e-mail "pedro@email.com" no cabeçalho

  Cenário 2: Senha incorreta [Exceção]
    Dado que existe uma conta com o e-mail "pedro@email.com"
    Quando o usuário informa o e-mail "pedro@email.com" e a senha "SenhaErrada1"
    E clica no botão "Entrar"
    Então o sistema exibe a mensagem "E-mail ou senha inválidos"
    E mantém o usuário na página "Entrar"

  Cenário 3: E-mail não cadastrado [Exceção]
    Dado que o e-mail "naoexiste@email.com" não está registrado
    Quando o usuário tenta entrar com esse e-mail
    Então o sistema exibe a mesma mensagem "E-mail ou senha inválidos"
    E não informa se o e-mail existe ou não

  Cenário 4: Campos obrigatórios em branco [Validação]
    Dado que o usuário está na página "Entrar"
    Quando clica no botão "Entrar" sem preencher e-mail e senha
    Então o sistema exibe a mensagem "Informe e-mail e senha"
    E não tenta autenticar o usuário
```

---

#### HU-003: Sair da conta

**Descrição (Padrão Connextra):**

```
Como um trabalhador (Pedro),
eu quero sair da minha conta,
para que outras pessoas que usam o mesmo computador não vejam minhas tarefas.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: HU-002 (é preciso haver uma sessão iniciada)

**Estimativa (Planning Poker):** `2` pontos

**Prioridade:** 🟠 ALTA

**Wireframe:** [wireframe-conta-de-usuario.png](./img/wireframe-conta-de-usuario.png) — botão "Sair" no cabeçalho

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Sair da conta

  Cenário 1: Usuário encerra a sessão
    Dado que o usuário "pedro@email.com" está autenticado na página "Minhas tarefas"
    Quando clica no botão "Sair" no cabeçalho
    Então o sistema encerra a sessão
    E redireciona para a página "Entrar"
    E exibe a mensagem "Você saiu da sua conta"

  Cenário 2: Acesso à lista após sair [Segurança]
    Dado que o usuário encerrou a sessão
    Quando tenta acessar diretamente o endereço da página "Minhas tarefas"
    Então o sistema redireciona para a página "Entrar"
    E nenhuma tarefa do usuário é exibida

  Cenário 3: Voltar no navegador após sair [Segurança]
    Dado que o usuário encerrou a sessão
    Quando clica no botão "Voltar" do navegador
    Então o sistema não exibe a lista de tarefas
    E solicita um novo login
```

---

#### HU-004: Acessar somente as próprias tarefas

**Descrição (Padrão Connextra):**

```
Como um trabalhador (Pedro),
eu quero que somente eu tenha acesso às tarefas que cadastrei,
para que minhas atividades profissionais e pessoais fiquem privadas.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: HU-002 (sessão autenticada) e HU-005 (existência de tarefas)

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** 🔴 CRÍTICA

**Wireframe:** [wireframe-conta-de-usuario.png](./img/wireframe-conta-de-usuario.png) — lista restrita ao usuário autenticado

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Isolamento das tarefas por usuário

  Cenário 1: Cada usuário vê apenas as próprias tarefas
    Dado que "pedro@email.com" cadastrou a tarefa "Enviar relatório mensal"
    E "marina@email.com" cadastrou a tarefa "Estudar para prova de Cálculo"
    Quando "pedro@email.com" acessa a página "Minhas tarefas"
    Então o sistema exibe a tarefa "Enviar relatório mensal"
    E não exibe a tarefa "Estudar para prova de Cálculo"

  Cenário 2: Tentativa de abrir tarefa de outro usuário pelo endereço [Segurança]
    Dado que "pedro@email.com" está autenticado
    E a tarefa de código 42 pertence a "marina@email.com"
    Quando Pedro tenta acessar o endereço da tarefa de código 42
    Então o sistema exibe a mensagem "Tarefa não encontrada"
    E não revela nenhum dado da tarefa

  Cenário 3: Acesso sem autenticação [Segurança]
    Dado que nenhum usuário está autenticado
    Quando alguém tenta acessar a página "Minhas tarefas"
    Então o sistema redireciona para a página "Entrar"
```

---

#### **Especificação de Interface para a Funcionalidade (Wireframe):**

> **Localização da imagem:** `02_refinamento/img/wireframe-conta-de-usuario.png`

![Wireframe - Conta de Usuário](./img/wireframe-conta-de-usuario.png)

---

### FN-02: Cadastro de Tarefa

> **Valor de Negócio:** Registrar tarefas é a ação central do TaskEasy e resolve a principal dor das personas: atividades espalhadas em papéis e aplicativos diferentes. Um cadastro simples (título obrigatório e descrição opcional) e um atalho de cadastro rápido reforçam o diferencial do produto — uso direto, sem configurações complexas.

#### HU-005: Cadastrar tarefa com título e descrição

**Descrição (Padrão Connextra):**

```
Como uma estudante (Marina),
eu quero cadastrar uma tarefa com título e descrição,
para que eu não dependa de anotações espalhadas em papéis.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: HU-002 (a tarefa é associada ao usuário autenticado)

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** 🔴 CRÍTICA

**Wireframe:** [wireframe-cadastro-de-tarefa.png](./img/wireframe-cadastro-de-tarefa.png) — formulário "Nova tarefa"

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Cadastrar tarefa

  Cenário 1: Cadastro com título e descrição
    Dado que a usuária "marina@email.com" está autenticada
    E clicou no botão "+ Nova tarefa"
    Quando preenche os campos:
      | Campo     | Valor                                   |
      | Título    | Trabalho de Engenharia de Software      |
      | Descrição | Escrever as histórias de usuário da Etapa 2 |
    E clica no botão "Salvar"
    Então o sistema cria a tarefa associada à conta de Marina
    E define a situação da tarefa como "Pendente"
    E exibe a mensagem "Tarefa cadastrada com sucesso"
    E a tarefa "Trabalho de Engenharia de Software" aparece na lista

  Cenário 2: Cadastro apenas com o título
    Dado que a usuária está no formulário "Nova tarefa"
    Quando preenche apenas o título "Comprar material de desenho"
    E clica no botão "Salvar"
    Então o sistema cria a tarefa com a descrição vazia
    E a tarefa aparece na lista com a situação "Pendente"

  Cenário 3: Desistir do cadastro
    Dado que a usuária está no formulário "Nova tarefa" com o título preenchido
    Quando clica no botão "Cancelar"
    Então o sistema fecha o formulário
    E nenhuma tarefa é criada
```

---

#### HU-006: Validar o título da tarefa

**Descrição (Padrão Connextra):**

```
Como um(a) usuário(a) do TaskEasy,
eu quero ser avisado quando o título não for informado ou for longo demais,
para que eu corrija o cadastro antes de salvar.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: HU-005 (formulário de cadastro)

**Estimativa (Planning Poker):** `2` pontos

**Prioridade:** 🟠 ALTA

**Wireframe:** [wireframe-cadastro-de-tarefa.png](./img/wireframe-cadastro-de-tarefa.png) — mensagem de erro abaixo do campo "Título"

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Validar título da tarefa

  Cenário 1: Título em branco [Validação]
    Dado que o usuário está no formulário "Nova tarefa"
    Quando deixa o campo "Título" em branco
    E clica no botão "Salvar"
    Então o sistema exibe a mensagem "O título é obrigatório" abaixo do campo
    E não cria a tarefa
    E mantém os demais dados preenchidos no formulário

  Cenário 2: Título formado apenas por espaços [Validação]
    Dado que o usuário está no formulário "Nova tarefa"
    Quando preenche o campo "Título" somente com espaços
    E clica no botão "Salvar"
    Então o sistema exibe a mensagem "O título é obrigatório"
    E não cria a tarefa

  Cenário 3: Título com mais de 100 caracteres [Validação]
    Dado que o usuário está no formulário "Nova tarefa"
    Quando informa um título com 101 caracteres
    E clica no botão "Salvar"
    Então o sistema exibe a mensagem "O título deve ter no máximo 100 caracteres"
    E não cria a tarefa
```

---

#### HU-007: Cadastro rápido pela lista

**Descrição (Padrão Connextra):**

```
Como uma estudante (Marina),
eu quero adicionar uma tarefa digitando apenas o título na própria lista,
para que eu registre atividades rapidamente entre uma aula e outra.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: HU-005 (regras de cadastro) e HU-011 (página da lista)

**Estimativa (Planning Poker):** `2` pontos

**Prioridade:** 🟡 MÉDIA

**Wireframe:** [wireframe-cadastro-de-tarefa.png](./img/wireframe-cadastro-de-tarefa.png) — campo "Adicionar tarefa rápida" no topo da lista

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Cadastro rápido de tarefa

  Cenário 1: Adicionar tarefa pressionando Enter
    Dado que a usuária está na página "Minhas tarefas"
    Quando digita "Ler capítulo 3 de Física" no campo "Adicionar tarefa rápida"
    E pressiona a tecla Enter
    Então o sistema cria a tarefa "Ler capítulo 3 de Física" com a situação "Pendente"
    E a tarefa aparece na lista sem recarregar a página
    E o campo "Adicionar tarefa rápida" é limpo

  Cenário 2: Enter com o campo vazio [Validação]
    Dado que o campo "Adicionar tarefa rápida" está vazio
    Quando a usuária pressiona a tecla Enter
    Então nenhuma tarefa é criada
    E o sistema exibe a dica "Digite um título para adicionar"

  Cenário 3: Completar dados depois do cadastro rápido
    Dado que a usuária criou a tarefa "Ler capítulo 3 de Física" pelo cadastro rápido
    Quando abre a tarefa na lista
    Então pode informar a descrição e a data de vencimento pela edição da tarefa
```

---

#### **Especificação de Interface para a Funcionalidade (Wireframe):**

> **Localização da imagem:** `02_refinamento/img/wireframe-cadastro-de-tarefa.png`

![Wireframe - Cadastro de Tarefa](./img/wireframe-cadastro-de-tarefa.png)

---

### FN-03: Data de Vencimento

> **Valor de Negócio:** A principal dor de Marina é esquecer datas de entrega. Associar um prazo à tarefa e destacar o que vence hoje ou já venceu transforma a lista em uma ferramenta de acompanhamento, não só de registro. Também é pré-requisito para a ordenação por vencimento (FN-09).

#### HU-008: Definir data de vencimento

**Descrição (Padrão Connextra):**

```
Como uma estudante (Marina),
eu quero definir uma data de vencimento ao cadastrar uma tarefa,
para que eu saiba até quando cada trabalho deve ser entregue.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: HU-005 (formulário de cadastro)

**Estimativa (Planning Poker):** `2` pontos

**Prioridade:** 🟠 ALTA

**Wireframe:** [wireframe-data-de-vencimento.png](./img/wireframe-data-de-vencimento.png) — campo "Vencimento" com seletor de data

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Definir data de vencimento

  Cenário 1: Cadastro com data de vencimento
    Dado que hoje é 10/03/2027
    E a usuária está no formulário "Nova tarefa"
    Quando preenche o título "Entregar resenha de Sociologia"
    E seleciona a data de vencimento "15/03/2027"
    E clica no botão "Salvar"
    Então o sistema salva a tarefa com o vencimento "15/03/2027"
    E a lista exibe "Vence em 15/03/2027" junto à tarefa

  Cenário 2: Cadastro sem data de vencimento
    Dado que a usuária está no formulário "Nova tarefa"
    Quando preenche apenas o título "Organizar anotações"
    E clica no botão "Salvar"
    Então o sistema salva a tarefa sem data de vencimento
    E a lista exibe "Sem prazo" junto à tarefa

  Cenário 3: Data de vencimento igual a hoje
    Dado que hoje é 10/03/2027
    Quando a usuária cadastra uma tarefa com vencimento "10/03/2027"
    Então o sistema aceita a data
    E salva a tarefa normalmente
```

---

#### HU-009: Validar data de vencimento

**Descrição (Padrão Connextra):**

```
Como uma estudante (Marina),
eu quero ser avisada quando informar uma data de vencimento inválida,
para que eu não registre prazos errados.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: HU-008 (campo de vencimento)

**Estimativa (Planning Poker):** `2` pontos

**Prioridade:** 🟠 ALTA

**Wireframe:** [wireframe-data-de-vencimento.png](./img/wireframe-data-de-vencimento.png) — mensagem de erro abaixo do campo "Vencimento"

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Validar data de vencimento

  Cenário 1: Data anterior a hoje [Validação]
    Dado que hoje é 10/03/2027
    E a usuária está no formulário "Nova tarefa"
    Quando informa o vencimento "05/03/2027"
    E clica no botão "Salvar"
    Então o sistema exibe a mensagem "A data de vencimento não pode ser anterior a hoje"
    E não salva a tarefa

  Cenário 2: Data inexistente [Validação]
    Dado que a usuária está no formulário "Nova tarefa"
    Quando digita o vencimento "31/02/2027"
    E clica no botão "Salvar"
    Então o sistema exibe a mensagem "Informe uma data válida no formato dd/mm/aaaa"
    E não salva a tarefa

  Cenário 3: Correção da data após o erro
    Dado que o sistema exibiu um erro no campo "Vencimento"
    Quando a usuária corrige o vencimento para "20/03/2027"
    E clica no botão "Salvar"
    Então a mensagem de erro deixa de ser exibida
    E a tarefa é salva com o vencimento "20/03/2027"
```

---

#### HU-010: Destacar tarefas vencidas ou que vencem hoje

**Descrição (Padrão Connextra):**

```
Como uma estudante (Marina),
eu quero ver um destaque nas tarefas que vencem hoje ou que já venceram,
para que eu não perca datas de entrega.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: HU-008 (datas de vencimento) e HU-011 (lista de tarefas)

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** 🟡 MÉDIA

**Wireframe:** [wireframe-data-de-vencimento.png](./img/wireframe-data-de-vencimento.png) — rótulos "Vence hoje" e "Vencida" na lista

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Destacar prazos na lista

  Cenário 1: Tarefa que vence hoje
    Dado que hoje é 10/03/2027
    E existe a tarefa pendente "Entregar lista de exercícios" com vencimento "10/03/2027"
    Quando a usuária acessa a página "Minhas tarefas"
    Então a tarefa exibe o rótulo "Vence hoje"

  Cenário 2: Tarefa pendente com prazo vencido
    Dado que hoje é 10/03/2027
    E existe a tarefa pendente "Pagar taxa da biblioteca" com vencimento "08/03/2027"
    Quando a usuária acessa a página "Minhas tarefas"
    Então a tarefa exibe o rótulo "Vencida"

  Cenário 3: Tarefa concluída não recebe destaque de atraso
    Dado que hoje é 10/03/2027
    E a tarefa "Pagar taxa da biblioteca" com vencimento "08/03/2027" está "Concluída"
    Quando a usuária acessa a página "Minhas tarefas"
    Então a tarefa não exibe o rótulo "Vencida"

  Cenário 4: Tarefa com prazo futuro ou sem prazo
    Dado que existe uma tarefa com vencimento "20/03/2027" e outra sem vencimento
    Quando a usuária acessa a página "Minhas tarefas"
    Então nenhuma das duas tarefas exibe os rótulos "Vence hoje" ou "Vencida"
```

---

#### **Especificação de Interface para a Funcionalidade (Wireframe):**

> **Localização da imagem:** `02_refinamento/img/wireframe-data-de-vencimento.png`

![Wireframe - Data de Vencimento](./img/wireframe-data-de-vencimento.png)

---

### FN-04: Lista de Tarefas

> **Valor de Negócio:** É a tela principal do TaskEasy e responde à expectativa de Marina: "abrir uma lista e saber rapidamente o que preciso fazer hoje". Exibir título, vencimento e situação em um só lugar materializa a proposta de valor do produto. A mensagem de lista vazia e a tela de detalhes reduzem dúvidas no primeiro uso.

#### HU-011: Visualizar lista de tarefas

**Descrição (Padrão Connextra):**

```
Como um(a) usuário(a) do TaskEasy,
eu quero visualizar minhas tarefas em uma lista com título, vencimento e situação,
para que eu saiba rapidamente o que precisa ser feito.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: HU-005 (tarefas cadastradas)

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** 🔴 CRÍTICA

**Wireframe:** [wireframe-lista-de-tarefas.png](./img/wireframe-lista-de-tarefas.png) — página "Minhas tarefas"

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Visualizar lista de tarefas

  Cenário 1: Lista com tarefas cadastradas
    Dado que a usuária "marina@email.com" possui as tarefas:
      | Título                            | Vencimento | Situação  |
      | Trabalho de Engenharia de Software | 15/03/2027 | Pendente  |
      | Comprar material de desenho        |            | Concluída |
    Quando acessa a página "Minhas tarefas"
    Então o sistema exibe as duas tarefas
    E cada tarefa mostra título, vencimento (ou "Sem prazo") e situação

  Cenário 2: Lista exibida logo após o login
    Dado que o usuário informou credenciais válidas
    Quando o login é concluído
    Então a página "Minhas tarefas" é a primeira tela exibida

  Cenário 3: Tempo de resposta da consulta [Desempenho]
    Dado que o usuário possui 200 tarefas cadastradas
    Quando acessa a página "Minhas tarefas" em condições normais de uso
    Então a lista é exibida em até 5 segundos (RNF.1)
```

---

#### HU-012: Mensagem de lista vazia

**Descrição (Padrão Connextra):**

```
Como um(a) novo(a) usuário(a),
eu quero ver uma mensagem orientativa quando não houver tarefas,
para que eu entenda como começar a usar o sistema.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: HU-011 (página da lista)

**Estimativa (Planning Poker):** `1` ponto

**Prioridade:** 🟠 ALTA

**Wireframe:** [wireframe-lista-de-tarefas.png](./img/wireframe-lista-de-tarefas.png) — estado vazio

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Lista vazia

  Cenário 1: Usuário sem tarefas
    Dado que o usuário "pedro@email.com" não possui tarefas cadastradas
    Quando acessa a página "Minhas tarefas"
    Então o sistema exibe a mensagem "Você ainda não tem tarefas. Que tal cadastrar a primeira?"
    E exibe o botão "+ Nova tarefa" em destaque

  Cenário 2: Lista fica vazia após excluir a última tarefa
    Dado que o usuário possui apenas uma tarefa
    Quando exclui essa tarefa
    Então o sistema exibe a mensagem de lista vazia

  Cenário 3: Mensagem some após o primeiro cadastro
    Dado que o sistema exibe a mensagem de lista vazia
    Quando o usuário cadastra a tarefa "Responder e-mails do setor"
    Então a mensagem de lista vazia deixa de ser exibida
    E a tarefa aparece na lista
```

---

#### HU-013: Visualizar detalhes da tarefa

**Descrição (Padrão Connextra):**

```
Como um trabalhador (Pedro),
eu quero abrir os detalhes de uma tarefa,
para que eu consulte a descrição completa da atividade.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: HU-011 (lista de tarefas)

**Estimativa (Planning Poker):** `2` pontos

**Prioridade:** 🟡 MÉDIA

**Wireframe:** [wireframe-lista-de-tarefas.png](./img/wireframe-lista-de-tarefas.png) — painel "Detalhes da tarefa"

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Detalhes da tarefa

  Cenário 1: Abrir detalhes pelo título
    Dado que existe a tarefa "Enviar relatório mensal" com a descrição "Consolidar planilha de compras e enviar ao gerente"
    Quando o usuário clica no título da tarefa na lista
    Então o sistema exibe título, descrição completa, vencimento, situação e data de cadastro
    E exibe os botões "Editar", "Excluir" e "Voltar"

  Cenário 2: Tarefa sem descrição
    Dado que a tarefa "Ligar para o fornecedor" não possui descrição
    Quando o usuário abre os detalhes da tarefa
    Então o sistema exibe o texto "Sem descrição"

  Cenário 3: Voltar para a lista
    Dado que o usuário está nos detalhes de uma tarefa
    Quando clica no botão "Voltar"
    Então o sistema retorna à página "Minhas tarefas"
    E mantém o filtro e a ordenação que estavam selecionados
```

---

#### **Especificação de Interface para a Funcionalidade (Wireframe):**

> **Localização da imagem:** `02_refinamento/img/wireframe-lista-de-tarefas.png`

![Wireframe - Lista de Tarefas](./img/wireframe-lista-de-tarefas.png)

---

### FN-05: Edição de Tarefa

> **Valor de Negócio:** Demandas mudam — um prazo é adiado, uma descrição precisa de detalhes. Sem edição, Pedro e Marina teriam de excluir e recadastrar a tarefa, perdendo tempo e histórico. A edição mantém os dados atualizados com pouco esforço (RNF.7).

#### HU-014: Editar título e descrição

**Descrição (Padrão Connextra):**

```
Como um trabalhador (Pedro),
eu quero editar o título e a descrição de uma tarefa,
para que as informações continuem corretas quando a demanda mudar.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: HU-005 (tarefa cadastrada) e HU-011 (acesso pela lista)

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** 🟠 ALTA

**Wireframe:** [wireframe-edicao-de-tarefa.png](./img/wireframe-edicao-de-tarefa.png) — formulário "Editar tarefa"

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Editar tarefa

  Cenário 1: Edição com dados válidos
    Dado que existe a tarefa "Enviar relatório" com a descrição "Planilha de compras"
    E o usuário clicou no ícone "Editar" da tarefa
    Quando altera o título para "Enviar relatório mensal de compras"
    E altera a descrição para "Planilha de compras de março"
    E clica no botão "Salvar alterações"
    Então o sistema atualiza a tarefa
    E exibe a mensagem "Tarefa atualizada com sucesso"
    E a lista mostra o novo título

  Cenário 2: Formulário abre com os dados atuais
    Dado que existe a tarefa "Enviar relatório" com vencimento "15/03/2027"
    Quando o usuário clica no ícone "Editar"
    Então o formulário exibe título, descrição e vencimento atuais já preenchidos

  Cenário 3: Remover o título na edição [Validação]
    Dado que o usuário está editando a tarefa "Enviar relatório"
    Quando apaga todo o conteúdo do campo "Título"
    E clica no botão "Salvar alterações"
    Então o sistema exibe a mensagem "O título é obrigatório"
    E mantém o título anterior salvo

  Cenário 4: Situação preservada
    Dado que a tarefa "Enviar relatório" está "Concluída"
    Quando o usuário edita a descrição e salva
    Então a tarefa continua com a situação "Concluída"
```

---

#### HU-015: Alterar ou remover a data de vencimento

**Descrição (Padrão Connextra):**

```
Como uma estudante (Marina),
eu quero alterar ou remover a data de vencimento de uma tarefa,
para que o prazo acompanhe mudanças no calendário das aulas.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: HU-008 (vencimento) e HU-014 (formulário de edição)

**Estimativa (Planning Poker):** `2` pontos

**Prioridade:** 🟡 MÉDIA

**Wireframe:** [wireframe-edicao-de-tarefa.png](./img/wireframe-edicao-de-tarefa.png) — campo "Vencimento" e link "Remover prazo"

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Alterar vencimento

  Cenário 1: Adiar o prazo
    Dado que hoje é 10/03/2027
    E a tarefa "Entregar resenha de Sociologia" vence em "15/03/2027"
    Quando a usuária altera o vencimento para "22/03/2027" e salva
    Então a lista exibe "Vence em 22/03/2027" para a tarefa

  Cenário 2: Remover o prazo
    Dado que a tarefa "Entregar resenha de Sociologia" vence em "15/03/2027"
    Quando a usuária clica em "Remover prazo" e salva
    Então a tarefa passa a exibir "Sem prazo"

  Cenário 3: Nova data anterior a hoje [Validação]
    Dado que hoje é 10/03/2027
    Quando a usuária altera o vencimento para "01/03/2027" e salva
    Então o sistema exibe a mensagem "A data de vencimento não pode ser anterior a hoje"
    E mantém o vencimento anterior salvo
```

---

#### HU-016: Cancelar edição

**Descrição (Padrão Connextra):**

```
Como um(a) usuário(a) do TaskEasy,
eu quero cancelar uma edição sem salvar,
para que alterações feitas por engano sejam descartadas.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: HU-014 (formulário de edição)

**Estimativa (Planning Poker):** `1` ponto

**Prioridade:** 🟢 BAIXA

**Wireframe:** [wireframe-edicao-de-tarefa.png](./img/wireframe-edicao-de-tarefa.png) — botão "Cancelar" e aviso de descarte

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Cancelar edição

  Cenário 1: Cancelar sem alterações
    Dado que o usuário abriu a edição da tarefa "Enviar relatório"
    E não alterou nenhum campo
    Quando clica no botão "Cancelar"
    Então o sistema fecha o formulário e retorna à lista

  Cenário 2: Cancelar com alterações não salvas
    Dado que o usuário alterou o título da tarefa para "Relatório final"
    Quando clica no botão "Cancelar"
    Então o sistema pergunta "Descartar as alterações?"
    E, ao confirmar "Descartar", a tarefa mantém o título "Enviar relatório"

  Cenário 3: Continuar editando
    Dado que o sistema perguntou "Descartar as alterações?"
    Quando o usuário clica em "Continuar editando"
    Então o formulário permanece aberto com as alterações digitadas
```

---

#### **Especificação de Interface para a Funcionalidade (Wireframe):**

> **Localização da imagem:** `02_refinamento/img/wireframe-edicao-de-tarefa.png`

![Wireframe - Edição de Tarefa](./img/wireframe-edicao-de-tarefa.png)

---

### FN-06: Exclusão de Tarefa

> **Valor de Negócio:** Tarefas que deixaram de ser necessárias poluem a lista e dificultam encontrar o que importa — uma dor explícita de Pedro. A exclusão com confirmação mantém a lista enxuta e evita perdas acidentais; o aviso de falha garante consistência dos dados (RNF.7).

#### HU-017: Excluir tarefa com confirmação

**Descrição (Padrão Connextra):**

```
Como um trabalhador (Pedro),
eu quero excluir uma tarefa após confirmar a ação,
para que a lista mantenha apenas atividades que ainda importam.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: HU-005 (tarefa cadastrada) e HU-011 (acesso pela lista)

**Estimativa (Planning Poker):** `2` pontos

**Prioridade:** 🟠 ALTA

**Wireframe:** [wireframe-exclusao-de-tarefa.png](./img/wireframe-exclusao-de-tarefa.png) — ícone de lixeira e janela de confirmação

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Excluir tarefa

  Cenário 1: Solicitar exclusão
    Dado que existe a tarefa "Reunião com fornecedor"
    Quando o usuário clica no ícone "Excluir" da tarefa
    Então o sistema exibe a pergunta "Excluir a tarefa 'Reunião com fornecedor'? Esta ação não pode ser desfeita."
    E exibe os botões "Excluir" e "Cancelar"

  Cenário 2: Confirmar exclusão
    Dado que a janela de confirmação está aberta para "Reunião com fornecedor"
    Quando o usuário clica no botão "Excluir"
    Então o sistema remove a tarefa definitivamente
    E exibe a mensagem "Tarefa excluída"
    E a tarefa deixa de aparecer na lista

  Cenário 3: Exclusão pela tela de detalhes
    Dado que o usuário está nos detalhes da tarefa "Reunião com fornecedor"
    Quando clica em "Excluir" e confirma
    Então o sistema remove a tarefa
    E retorna à página "Minhas tarefas"
```

---

#### HU-018: Cancelar exclusão

**Descrição (Padrão Connextra):**

```
Como um trabalhador (Pedro),
eu quero desistir da exclusão na tela de confirmação,
para que eu não perca uma tarefa por um clique acidental.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: HU-017 (janela de confirmação)

**Estimativa (Planning Poker):** `1` ponto

**Prioridade:** 🟠 ALTA

**Wireframe:** [wireframe-exclusao-de-tarefa.png](./img/wireframe-exclusao-de-tarefa.png) — botão "Cancelar" da janela de confirmação

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Cancelar exclusão

  Cenário 1: Clicar em Cancelar
    Dado que a janela de confirmação está aberta para "Reunião com fornecedor"
    Quando o usuário clica no botão "Cancelar"
    Então o sistema fecha a janela
    E a tarefa permanece na lista sem alterações

  Cenário 2: Fechar com a tecla Esc
    Dado que a janela de confirmação está aberta
    Quando o usuário pressiona a tecla Esc
    Então a janela é fechada
    E nenhuma tarefa é excluída

  Cenário 3: Clicar fora da janela
    Dado que a janela de confirmação está aberta
    Quando o usuário clica fora da janela
    Então a janela é fechada
    E nenhuma tarefa é excluída
```

---

#### HU-019: Aviso de falha na exclusão

**Descrição (Padrão Connextra):**

```
Como um trabalhador (Pedro),
eu quero ser avisado quando uma exclusão não puder ser concluída,
para que eu saiba que a tarefa continua registrada.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: HU-017 (fluxo de exclusão)

**Estimativa (Planning Poker):** `2` pontos

**Prioridade:** 🟡 MÉDIA

**Wireframe:** [wireframe-exclusao-de-tarefa.png](./img/wireframe-exclusao-de-tarefa.png) — mensagem de erro no topo da lista

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Falha na exclusão

  Cenário 1: Falha de comunicação com o servidor [Exceção]
    Dado que o usuário confirmou a exclusão de "Reunião com fornecedor"
    E o servidor não responde
    Quando o tempo de espera da operação termina
    Então o sistema exibe a mensagem "Não foi possível excluir a tarefa. Tente novamente."
    E a tarefa continua visível na lista

  Cenário 2: Tarefa já excluída em outra aba [Exceção]
    Dado que a tarefa "Reunião com fornecedor" foi excluída em outra aba do navegador
    Quando o usuário tenta excluí-la novamente
    Então o sistema exibe a mensagem "Esta tarefa não existe mais"
    E atualiza a lista

  Cenário 3: Dados consistentes após a falha [Confiabilidade]
    Dado que uma exclusão falhou
    Quando o usuário recarrega a página "Minhas tarefas"
    Então a tarefa continua cadastrada com os mesmos dados (RNF.7)
```

---

#### **Especificação de Interface para a Funcionalidade (Wireframe):**

> **Localização da imagem:** `02_refinamento/img/wireframe-exclusao-de-tarefa.png`

![Wireframe - Exclusão de Tarefa](./img/wireframe-exclusao-de-tarefa.png)

---

### FN-07: Conclusão de Tarefa

> **Valor de Negócio:** Marcar o que foi finalizado dá às personas a sensação de progresso e responde à falta de clareza sobre "o que já foi feito", relatada por Pedro. A conclusão altera a situação sem apagar a tarefa, preservando o histórico, e alimenta os filtros (FN-08) e os contadores (FN-10).

#### HU-020: Marcar tarefa como concluída

**Descrição (Padrão Connextra):**

```
Como uma estudante (Marina),
eu quero marcar uma tarefa como concluída,
para que eu acompanhe o que já finalizei.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: HU-005 (tarefa cadastrada) e HU-011 (lista)

**Estimativa (Planning Poker):** `2` pontos

**Prioridade:** 🟠 ALTA

**Wireframe:** [wireframe-conclusao-de-tarefa.png](./img/wireframe-conclusao-de-tarefa.png) — caixa de seleção à esquerda da tarefa

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Concluir tarefa

  Cenário 1: Marcar tarefa pendente como concluída
    Dado que existe a tarefa "Trabalho de Engenharia de Software" com a situação "Pendente"
    Quando a usuária marca a caixa de seleção da tarefa
    Então o sistema altera a situação para "Concluída"
    E registra a data de conclusão
    E a tarefa permanece na lista

  Cenário 2: Situação mantida após recarregar
    Dado que a usuária concluiu a tarefa "Trabalho de Engenharia de Software"
    Quando recarrega a página "Minhas tarefas"
    Então a tarefa continua com a situação "Concluída"

  Cenário 3: Concluir pela tela de detalhes
    Dado que a usuária está nos detalhes de uma tarefa pendente
    Quando clica no botão "Marcar como concluída"
    Então a situação da tarefa passa a ser "Concluída"
```

---

#### HU-021: Reabrir tarefa concluída

**Descrição (Padrão Connextra):**

```
Como uma estudante (Marina),
eu quero reabrir uma tarefa marcada como concluída por engano,
para que ela volte a aparecer como pendente.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: HU-020 (conclusão de tarefa)

**Estimativa (Planning Poker):** `1` ponto

**Prioridade:** 🟡 MÉDIA

**Wireframe:** [wireframe-conclusao-de-tarefa.png](./img/wireframe-conclusao-de-tarefa.png) — caixa de seleção marcada

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Reabrir tarefa

  Cenário 1: Desmarcar tarefa concluída
    Dado que a tarefa "Ler capítulo 3 de Física" está "Concluída"
    Quando a usuária desmarca a caixa de seleção da tarefa
    Então o sistema altera a situação para "Pendente"
    E remove a data de conclusão

  Cenário 2: Destaque de prazo volta a valer
    Dado que hoje é 10/03/2027
    E a tarefa concluída "Pagar taxa da biblioteca" venceu em "08/03/2027"
    Quando a usuária reabre a tarefa
    Então a tarefa volta a exibir o rótulo "Vencida"

  Cenário 3: Reabrir pela tela de detalhes
    Dado que a usuária está nos detalhes de uma tarefa concluída
    Quando clica no botão "Reabrir tarefa"
    Então a situação da tarefa passa a ser "Pendente"
```

---

#### HU-022: Distinguir visualmente tarefas concluídas

**Descrição (Padrão Connextra):**

```
Como um trabalhador (Pedro),
eu quero que tarefas concluídas tenham aparência diferente das pendentes,
para que eu distinga as duas situações de relance.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: HU-020 (conclusão de tarefa)

**Estimativa (Planning Poker):** `2` pontos

**Prioridade:** 🟠 ALTA

**Wireframe:** [wireframe-conclusao-de-tarefa.png](./img/wireframe-conclusao-de-tarefa.png) — título riscado e rótulo "Concluída"

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Aparência das tarefas concluídas

  Cenário 1: Tarefa concluída na lista
    Dado que a tarefa "Responder e-mails do setor" está "Concluída"
    Quando o usuário visualiza a lista
    Então o título da tarefa aparece riscado e em tom mais claro
    E a tarefa exibe o rótulo "Concluída"

  Cenário 2: Tarefa pendente na lista
    Dado que a tarefa "Enviar relatório mensal" está "Pendente"
    Quando o usuário visualiza a lista
    Então o título aparece sem formatação de riscado
    E a tarefa exibe o rótulo "Pendente"

  Cenário 3: Situação identificável sem depender de cor [Acessibilidade]
    Dado que o usuário não distingue cores
    Quando visualiza a lista
    Então a situação de cada tarefa é identificável pelo texto do rótulo e pela caixa de seleção
```

---

#### **Especificação de Interface para a Funcionalidade (Wireframe):**

> **Localização da imagem:** `02_refinamento/img/wireframe-conclusao-de-tarefa.png`

![Wireframe - Conclusão de Tarefa](./img/wireframe-conclusao-de-tarefa.png)

---

### FN-08: Filtro por Situação

> **Valor de Negócio:** À medida que a lista cresce, misturar pendentes e concluídas dificulta a consulta — dor relatada por Pedro. O filtro permite focar no que falta fazer (ou revisar o que já foi feito) com um clique, sem configurações.

#### HU-023: Filtrar tarefas por situação

**Descrição (Padrão Connextra):**

```
Como um trabalhador (Pedro),
eu quero filtrar a lista para exibir somente tarefas pendentes ou somente concluídas,
para que eu foque no que interessa no momento.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: HU-011 (lista) e HU-020 (situação "Concluída")

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** 🟡 MÉDIA

**Wireframe:** [wireframe-filtro-por-situacao.png](./img/wireframe-filtro-por-situacao.png) — abas "Todas | Pendentes | Concluídas"

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Filtrar por situação

  Cenário 1: Exibir somente pendentes
    Dado que o usuário possui 3 tarefas pendentes e 2 concluídas
    Quando seleciona o filtro "Pendentes"
    Então o sistema exibe somente as 3 tarefas pendentes
    E o filtro "Pendentes" aparece selecionado

  Cenário 2: Exibir somente concluídas
    Dado que o usuário possui 3 tarefas pendentes e 2 concluídas
    Quando seleciona o filtro "Concluídas"
    Então o sistema exibe somente as 2 tarefas concluídas

  Cenário 3: Tarefa concluída sai do filtro de pendentes
    Dado que o filtro "Pendentes" está selecionado
    Quando o usuário conclui a tarefa "Enviar relatório mensal"
    Então a tarefa deixa de ser exibida na lista filtrada

  Cenário 4: Filtro mantido durante a sessão
    Dado que o usuário selecionou o filtro "Pendentes"
    Quando abre os detalhes de uma tarefa e volta para a lista
    Então o filtro "Pendentes" continua selecionado
```

---

#### HU-024: Voltar a exibir todas as tarefas

**Descrição (Padrão Connextra):**

```
Como um trabalhador (Pedro),
eu quero voltar a exibir todas as tarefas após aplicar um filtro,
para que eu tenha novamente a visão completa da lista.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: HU-023 (filtros)

**Estimativa (Planning Poker):** `1` ponto

**Prioridade:** 🟡 MÉDIA

**Wireframe:** [wireframe-filtro-por-situacao.png](./img/wireframe-filtro-por-situacao.png) — aba "Todas"

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Exibir todas as tarefas

  Cenário 1: Remover o filtro
    Dado que o filtro "Concluídas" está selecionado
    Quando o usuário seleciona "Todas"
    Então o sistema exibe tarefas pendentes e concluídas

  Cenário 2: Filtro padrão ao entrar
    Dado que o usuário acabou de fazer login
    Quando a página "Minhas tarefas" é exibida
    Então o filtro "Todas" aparece selecionado

  Cenário 3: Novo cadastro com filtro aplicado
    Dado que o filtro "Concluídas" está selecionado
    Quando o usuário cadastra uma nova tarefa
    Então o sistema seleciona o filtro "Todas"
    E a nova tarefa aparece na lista
```

---

#### HU-025: Mensagem de filtro sem resultados

**Descrição (Padrão Connextra):**

```
Como um(a) usuário(a) do TaskEasy,
eu quero ver uma mensagem quando o filtro escolhido não tiver tarefas,
para que eu não pense que meus dados foram perdidos.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: HU-023 (filtros)

**Estimativa (Planning Poker):** `1` ponto

**Prioridade:** 🟡 MÉDIA

**Wireframe:** [wireframe-filtro-por-situacao.png](./img/wireframe-filtro-por-situacao.png) — estado "nenhuma tarefa neste filtro"

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Filtro sem resultados

  Cenário 1: Nenhuma tarefa concluída
    Dado que o usuário possui somente tarefas pendentes
    Quando seleciona o filtro "Concluídas"
    Então o sistema exibe a mensagem "Nenhuma tarefa concluída ainda"
    E exibe o link "Ver todas as tarefas"

  Cenário 2: Nenhuma tarefa pendente
    Dado que todas as tarefas do usuário estão concluídas
    Quando seleciona o filtro "Pendentes"
    Então o sistema exibe a mensagem "Tudo em dia! Nenhuma tarefa pendente"

  Cenário 3: Link para ver todas
    Dado que o sistema exibe a mensagem de filtro sem resultados
    Quando o usuário clica em "Ver todas as tarefas"
    Então o filtro "Todas" é selecionado
```

---

#### **Especificação de Interface para a Funcionalidade (Wireframe):**

> **Localização da imagem:** `02_refinamento/img/wireframe-filtro-por-situacao.png`

![Wireframe - Filtro por Situação](./img/wireframe-filtro-por-situacao.png)

---

### FN-09: Ordenação por Vencimento

> **Valor de Negócio:** Marina tem dificuldade para perceber quais entregas estão mais próximas. Ordenar pela data de vencimento coloca o urgente no topo e ajuda a priorizar sem esforço manual. Manter tarefas sem prazo ao final evita que elas escondam as entregas datadas.

#### HU-026: Ordenar tarefas por vencimento

**Descrição (Padrão Connextra):**

```
Como uma estudante (Marina),
eu quero ordenar as tarefas pela data de vencimento, da mais próxima para a mais distante,
para que eu priorize as entregas urgentes.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: HU-008 (datas de vencimento) e HU-011 (lista)

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** 🟡 MÉDIA

**Wireframe:** [wireframe-ordenacao-por-vencimento.png](./img/wireframe-ordenacao-por-vencimento.png) — seletor "Ordenar por"

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Ordenar por vencimento

  Cenário 1: Ordem crescente de vencimento
    Dado que a usuária possui as tarefas:
      | Título             | Vencimento |
      | Prova de Cálculo   | 20/03/2027 |
      | Resenha            | 12/03/2027 |
      | Seminário de Redes | 15/03/2027 |
    Quando seleciona "Ordenar por: Vencimento"
    Então a lista exibe, nesta ordem: "Resenha", "Seminário de Redes", "Prova de Cálculo"

  Cenário 2: Mesma data de vencimento
    Dado que duas tarefas vencem em "15/03/2027"
    Quando a usuária ordena por vencimento
    Então as duas tarefas aparecem na ordem em que foram cadastradas

  Cenário 3: Ordenação combinada com filtro
    Dado que o filtro "Pendentes" está selecionado
    Quando a usuária ordena por vencimento
    Então somente as tarefas pendentes são exibidas, ordenadas por vencimento

  Cenário 4: Nova tarefa respeita a ordenação
    Dado que a lista está ordenada por vencimento
    Quando a usuária cadastra uma tarefa com vencimento "13/03/2027"
    Então a nova tarefa aparece entre "Resenha" e "Seminário de Redes"
```

---

#### HU-027: Tarefas sem vencimento ao final

**Descrição (Padrão Connextra):**

```
Como uma estudante (Marina),
eu quero que tarefas sem data de vencimento apareçam ao final da ordenação,
para que elas não escondam as tarefas com prazo.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: HU-026 (ordenação por vencimento)

**Estimativa (Planning Poker):** `1` ponto

**Prioridade:** 🟡 MÉDIA

**Wireframe:** [wireframe-ordenacao-por-vencimento.png](./img/wireframe-ordenacao-por-vencimento.png) — tarefas "Sem prazo" no final

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Tarefas sem prazo ao final

  Cenário 1: Mistura de tarefas com e sem prazo
    Dado que a usuária possui as tarefas "Organizar anotações" (sem prazo) e "Resenha" (12/03/2027)
    Quando ordena por vencimento
    Então "Resenha" aparece antes de "Organizar anotações"

  Cenário 2: Várias tarefas sem prazo
    Dado que existem três tarefas sem vencimento
    Quando a usuária ordena por vencimento
    Então as três aparecem ao final da lista, na ordem de cadastro

  Cenário 3: Todas as tarefas sem prazo
    Dado que nenhuma tarefa possui vencimento
    Quando a usuária ordena por vencimento
    Então a lista é exibida na ordem de cadastro, sem erros
```

---

#### HU-028: Alternar o critério de ordenação

**Descrição (Padrão Connextra):**

```
Como uma estudante (Marina),
eu quero alternar entre a ordenação por vencimento e a ordem de cadastro,
para que eu escolha a visualização mais útil no momento.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: HU-026 (ordenação por vencimento)

**Estimativa (Planning Poker):** `2` pontos

**Prioridade:** 🟢 BAIXA

**Wireframe:** [wireframe-ordenacao-por-vencimento.png](./img/wireframe-ordenacao-por-vencimento.png) — opções do seletor "Ordenar por"

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Alternar ordenação

  Cenário 1: Voltar para a ordem de cadastro
    Dado que a lista está ordenada por vencimento
    Quando a usuária seleciona "Ordenar por: Mais recentes"
    Então as tarefas são exibidas da cadastrada mais recentemente para a mais antiga

  Cenário 2: Ordenação padrão
    Dado que a usuária acabou de fazer login
    Quando a página "Minhas tarefas" é exibida
    Então a ordenação "Vencimento" aparece selecionada

  Cenário 3: Preferência mantida durante a sessão
    Dado que a usuária selecionou "Mais recentes"
    Quando edita uma tarefa e volta para a lista
    Então a ordenação "Mais recentes" continua selecionada
```

---

#### **Especificação de Interface para a Funcionalidade (Wireframe):**

> **Localização da imagem:** `02_refinamento/img/wireframe-ordenacao-por-vencimento.png`

![Wireframe - Ordenação por Vencimento](./img/wireframe-ordenacao-por-vencimento.png)

---

### FN-10: Contadores de Tarefas

> **Valor de Negócio:** Os contadores dão uma visão instantânea do volume de trabalho — quantas tarefas faltam e quantas já foram feitas — sem precisar percorrer a lista. Reforçam a sensação de progresso e, como atalho para os filtros, reduzem cliques no uso diário.

#### HU-029: Exibir contadores de pendentes e concluídas

**Descrição (Padrão Connextra):**

```
Como um trabalhador (Pedro),
eu quero ver a quantidade de tarefas pendentes e concluídas,
para que eu tenha uma visão rápida do andamento das minhas atividades.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: HU-011 (lista) e HU-020 (situação "Concluída")

**Estimativa (Planning Poker):** `2` pontos

**Prioridade:** 🟡 MÉDIA

**Wireframe:** [wireframe-contadores.png](./img/wireframe-contadores.png) — cartões "Pendentes" e "Concluídas"

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Exibir contadores

  Cenário 1: Usuário com tarefas
    Dado que o usuário possui 4 tarefas pendentes e 6 concluídas
    Quando acessa a página "Minhas tarefas"
    Então o sistema exibe "Pendentes: 4"
    E exibe "Concluídas: 6"

  Cenário 2: Usuário sem tarefas
    Dado que o usuário não possui tarefas
    Quando acessa a página "Minhas tarefas"
    Então o sistema exibe "Pendentes: 0" e "Concluídas: 0"

  Cenário 3: Contadores ignoram o filtro aplicado
    Dado que o usuário possui 4 pendentes e 6 concluídas
    Quando seleciona o filtro "Pendentes"
    Então os contadores continuam exibindo "Pendentes: 4" e "Concluídas: 6"
```

---

#### HU-030: Atualizar contadores automaticamente

**Descrição (Padrão Connextra):**

```
Como um trabalhador (Pedro),
eu quero que os contadores sejam atualizados após cadastrar, concluir, reabrir ou excluir tarefas,
para que os números sempre reflitam a lista real.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: HU-029 (contadores), HU-005, HU-017, HU-020 e HU-021 (operações que alteram a contagem)

**Estimativa (Planning Poker):** `2` pontos

**Prioridade:** 🟡 MÉDIA

**Wireframe:** [wireframe-contadores.png](./img/wireframe-contadores.png) — contadores antes e depois de concluir uma tarefa

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Atualizar contadores

  Cenário 1: Após cadastrar
    Dado que os contadores exibem "Pendentes: 4" e "Concluídas: 6"
    Quando o usuário cadastra uma nova tarefa
    Então os contadores passam a exibir "Pendentes: 5" e "Concluídas: 6"

  Cenário 2: Após concluir
    Dado que os contadores exibem "Pendentes: 4" e "Concluídas: 6"
    Quando o usuário conclui uma tarefa pendente
    Então os contadores passam a exibir "Pendentes: 3" e "Concluídas: 7"

  Cenário 3: Após reabrir
    Dado que os contadores exibem "Pendentes: 3" e "Concluídas: 7"
    Quando o usuário reabre uma tarefa concluída
    Então os contadores passam a exibir "Pendentes: 4" e "Concluídas: 6"

  Cenário 4: Após excluir
    Dado que os contadores exibem "Pendentes: 4" e "Concluídas: 6"
    Quando o usuário exclui uma tarefa concluída
    Então os contadores passam a exibir "Pendentes: 4" e "Concluídas: 5"
    E a atualização ocorre sem recarregar a página
```

---

#### HU-031: Usar contador como atalho de filtro

**Descrição (Padrão Connextra):**

```
Como uma estudante (Marina),
eu quero clicar em um contador para ver as tarefas daquela situação,
para que eu chegue mais rápido ao que preciso.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: HU-029 (contadores) e HU-023 (filtros)

**Estimativa (Planning Poker):** `2` pontos

**Prioridade:** 🟢 BAIXA

**Wireframe:** [wireframe-contadores.png](./img/wireframe-contadores.png) — cartão de contador clicável

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Contador como atalho

  Cenário 1: Clicar no contador de pendentes
    Dado que o filtro "Todas" está selecionado
    Quando a usuária clica no contador "Pendentes"
    Então o filtro "Pendentes" é selecionado
    E somente tarefas pendentes são exibidas

  Cenário 2: Clicar no contador de concluídas
    Dado que o filtro "Todas" está selecionado
    Quando a usuária clica no contador "Concluídas"
    Então o filtro "Concluídas" é selecionado

  Cenário 3: Clicar novamente no contador ativo
    Dado que o filtro "Pendentes" foi aplicado pelo contador
    Quando a usuária clica de novo no contador "Pendentes"
    Então o filtro "Todas" é selecionado
```

---

#### **Especificação de Interface para a Funcionalidade (Wireframe):**

> **Localização da imagem:** `02_refinamento/img/wireframe-contadores.png`

![Wireframe - Contadores de Tarefas](./img/wireframe-contadores.png)

---

## 3. VALIDAÇÃO INVEST

> Legenda: ✅ atende | ⚠️ atende com ressalva (ver observações abaixo da tabela)

| ID | I | N | V | E | S | T | Observação |
| :-- | :--: | :--: | :--: | :--: | :--: | :--: | :-- |
| HU-001 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Ponto de partida do produto; 5 pontos, cabe no sprint. |
| HU-002 | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Depende de HU-001 (precisa de conta). |
| HU-003 | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Depende de sessão (HU-002). |
| HU-004 | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Depende de HU-002 e HU-005; testável com dois usuários. |
| HU-005 | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Depende de HU-002 para associar a tarefa ao usuário. |
| HU-006 | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Estende o formulário de HU-005. Limite de 100 caracteres é negociável. |
| HU-007 | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Precisa da página de lista (HU-011). |
| HU-008 | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Acrescenta campo ao formulário de HU-005. |
| HU-009 | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Regra "data anterior a hoje" negociável com o PO. |
| HU-010 | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Depende de HU-008 e HU-011. Rótulos e cores negociáveis. |
| HU-011 | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Pode ser desenvolvida com dados de teste em paralelo a HU-005. |
| HU-012 | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Pequena variação da página de HU-011. |
| HU-013 | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Depende de HU-011. |
| HU-014 | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Reaproveita o formulário de HU-005. |
| HU-015 | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Depende de HU-008 e HU-014. |
| HU-016 | ⚠️ | ✅ | ⚠️ | ✅ | ✅ | ✅ | Valor complementar (prevenção de erro); prioridade baixa. |
| HU-017 | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Depende de tarefas existentes (HU-005). |
| HU-018 | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Pode ser entregue junto com HU-017 no mesmo sprint. |
| HU-019 | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Testável com simulação de falha do servidor. |
| HU-020 | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Depende de HU-005 e HU-011. |
| HU-021 | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Depende de HU-020. |
| HU-022 | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Estilo visual (riscado, cores) negociável. |
| HU-023 | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Depende da situação "Concluída" (HU-020). |
| HU-024 | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Depende de HU-023. |
| HU-025 | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Textos das mensagens negociáveis. |
| HU-026 | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Depende de HU-008. |
| HU-027 | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Regra definida no backlog v1; pode ser entregue com HU-026. |
| HU-028 | ⚠️ | ✅ | ⚠️ | ✅ | ✅ | ✅ | Valor complementar; ordenação padrão negociável. |
| HU-029 | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Depende de HU-011 e HU-020. |
| HU-030 | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ | Depende das operações de cadastro, conclusão e exclusão. |
| HU-031 | ⚠️ | ✅ | ⚠️ | ✅ | ✅ | ✅ | Atalho de conveniência; depende de HU-023 e HU-029. |

### 3.1 Análise por critério

- **I — Independente:** apenas HU-001 é totalmente independente. As demais dependem de uma base comum (conta, sessão e cadastro de tarefas), o que é natural em um gerenciador de tarefas. Para reduzir o acoplamento: (a) as dependências apontam sempre para ondas anteriores, conforme a Regra 6 do sequenciador da Etapa 1; (b) histórias da mesma funcionalidade (por exemplo, HU-017/HU-018 e HU-026/HU-027) podem ser entregues no mesmo sprint; (c) histórias de interface, como HU-011, podem ser desenvolvidas com dados de teste, em paralelo à HU-005.
- **N — Negociável:** os critérios definem comportamento, não implementação. Limites (100/500 caracteres), textos de mensagens, rótulos, cores e a ordenação padrão podem ser ajustados com o Product Owner sem alterar o objetivo da história.
- **V — Valiosa:** todas as histórias estão ligadas a uma dor das personas Marina ou Pedro. HU-016, HU-028 e HU-031 entregam valor complementar (prevenção de erros e conveniência) e, por isso, receberam prioridade baixa.
- **E — Estimável:** todas foram estimadas em Planning Poker com valores de 1 a 5 pontos. As regras de negócio estão descritas nos critérios, o que reduz a incerteza. A stack ainda não definida (ver `docs/plan.md`) é o principal risco para as estimativas de HU-001 e HU-004.
- **S — Pequena:** nenhuma história passou de 5 pontos; todas cabem em 2–3 dias de desenvolvimento. Histórias que inicialmente seriam grandes (como "gerenciar conta" e "gerenciar prazos") foram decompostas em criar conta/entrar/sair/isolamento e definir/validar/destacar.
- **T — Testável:** cada história possui de 3 a 4 cenários Gherkin com dados concretos (e-mails, títulos, datas) e mensagens esperadas, que podem ser convertidos diretamente em testes de aceitação.

---

[⬅ Anterior](../01_descoberta/99_video_etapa_1.md) | [Voltar ao README](../../README.md)
