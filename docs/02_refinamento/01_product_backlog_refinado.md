# ETAPA 2 — BACKLOG DO PRODUTO REFINADO

> Projeto: **TaskEasy**  
> Etapa: **02 — Refinamento**  
> Base: visão do produto, personas e Product Backlog da Etapa 1, além do template disponibilizado pelo professor.

## 1. Objetivo e referências da Etapa 1

Esta etapa detalha as dez funcionalidades identificadas na descoberta do TaskEasy em histórias pequenas e verificáveis. As personas mantidas são **Marina Costa (estudante)** e **Pedro Almeida (trabalhador)**. O produto continua sendo um gerenciador simples de tarefas pessoais, com cadastro, consulta, atualização, conclusão e acompanhamento de atividades.

Artefatos utilizados:

- [Visão do Produto](../01_descoberta/01_visao_do_produto.md)
- [Personas](../01_descoberta/02_personas.md)
- [Product Backlog da Etapa 1](../01_descoberta/03_product_backlog.md)

**Convenções:** as estimativas são propostas iniciais de Planning Poker; as prioridades e dependências devem ser confirmadas pela equipe. As histórias descrevem o comportamento esperado, não funcionalidades já implementadas.

## 2. Backlog consolidado

Prioridades: 🔴 **Crítica** — essencial ao MVP; 🟠 **Alta** — impacto significativo; 🟡 **Média** — valor complementar; 🟢 **Baixa** — pode ser postergada.

| ID | Funcionalidade | Persona principal | Prioridade | Pontos | Dependência principal | Status |
|---|---|---|---:|---:|---|---|
| **HU-001** | FN-01: Cadastro, autenticação e saída da conta | Marina | CRÍTICA | 5 | Nenhuma | ⬜ Não iniciado |
| **HU-002** | FN-01: Cadastro, autenticação e saída da conta | Pedro | CRÍTICA | 5 | HU-001 | ⬜ Não iniciado |
| **HU-003** | FN-01: Cadastro, autenticação e saída da conta | Marina | ALTA | 2 | HU-002 | ⬜ Não iniciado |
| **HU-004** | FN-02: Cadastro de tarefas | Marina | CRÍTICA | 5 | HU-002 | ⬜ Não iniciado |
| **HU-005** | FN-02: Cadastro de tarefas | Pedro | ALTA | 3 | HU-004 | ⬜ Não iniciado |
| **HU-006** | FN-02: Cadastro de tarefas | Marina | MÉDIA | 2 | HU-004 | ⬜ Não iniciado |
| **HU-007** | FN-03: Data de vencimento | Marina | ALTA | 3 | HU-004 | ⬜ Não iniciado |
| **HU-008** | FN-03: Data de vencimento | Pedro | ALTA | 2 | HU-007; HU-004 | ⬜ Não iniciado |
| **HU-009** | FN-03: Data de vencimento | Marina | MÉDIA | 3 | HU-005; HU-007 | ⬜ Não iniciado |
| **HU-010** | FN-04: Consulta e listagem de tarefas | Marina | CRÍTICA | 5 | HU-004 | ⬜ Não iniciado |
| **HU-011** | FN-04: Consulta e listagem de tarefas | Pedro | MÉDIA | 2 | HU-010 | ⬜ Não iniciado |
| **HU-012** | FN-04: Consulta e listagem de tarefas | Marina | ALTA | 2 | HU-010; HU-019 | ⬜ Não iniciado |
| **HU-013** | FN-05: Edição de tarefas | Marina | ALTA | 3 | HU-010 | ⬜ Não iniciado |
| **HU-014** | FN-05: Edição de tarefas | Pedro | MÉDIA | 2 | HU-013 | ⬜ Não iniciado |
| **HU-015** | FN-05: Edição de tarefas | Marina | ALTA | 3 | HU-007; HU-010 | ⬜ Não iniciado |
| **HU-016** | FN-06: Exclusão de tarefas | Pedro | MÉDIA | 2 | HU-010 | ⬜ Não iniciado |
| **HU-017** | FN-06: Exclusão de tarefas | Marina | ALTA | 2 | HU-016 | ⬜ Não iniciado |
| **HU-018** | FN-06: Exclusão de tarefas | Pedro | BAIXA | 1 | HU-016 | ⬜ Não iniciado |
| **HU-019** | FN-07: Conclusão de tarefas | Marina | ALTA | 3 | HU-010 | ⬜ Não iniciado |
| **HU-020** | FN-07: Conclusão de tarefas | Pedro | MÉDIA | 2 | HU-019 | ⬜ Não iniciado |
| **HU-021** | FN-07: Conclusão de tarefas | Marina | MÉDIA | 3 | HU-019 | ⬜ Não iniciado |
| **HU-022** | FN-08: Filtro por situação | Marina | ALTA | 2 | HU-010; HU-019 | ⬜ Não iniciado |
| **HU-023** | FN-08: Filtro por situação | Pedro | MÉDIA | 2 | HU-010; HU-019 | ⬜ Não iniciado |
| **HU-024** | FN-08: Filtro por situação | Marina | MÉDIA | 1 | HU-022; HU-023 | ⬜ Não iniciado |
| **HU-025** | FN-09: Ordenação por vencimento | Marina | MÉDIA | 3 | HU-007; HU-010 | ⬜ Não iniciado |
| **HU-026** | FN-09: Ordenação por vencimento | Pedro | MÉDIA | 2 | HU-025 | ⬜ Não iniciado |
| **HU-027** | FN-09: Ordenação por vencimento | Marina | BAIXA | 2 | HU-025; HU-022; HU-023 | ⬜ Não iniciado |
| **HU-028** | FN-10: Contadores de tarefas | Marina | MÉDIA | 2 | HU-010; HU-019 | ⬜ Não iniciado |
| **HU-029** | FN-10: Contadores de tarefas | Pedro | MÉDIA | 2 | HU-010; HU-019 | ⬜ Não iniciado |
| **HU-030** | FN-10: Contadores de tarefas | Marina | MÉDIA | 3 | HU-028; HU-029; HU-004; HU-016; HU-019 | ⬜ Não iniciado |

**Total preliminar:** 30 histórias de usuário. A soma das estimativas é uma referência inicial, não uma previsão fechada de duração.

## 3. Especificação detalhada das histórias de usuário

### FN-01 — Cadastro, autenticação e saída da conta

**Valor de negócio:** Permitir que cada pessoa acesse sua área individual, mantendo as tarefas associadas à própria conta.

**Wireframe da funcionalidade:** `./img/wireframe-fn-01-conta.png`

![Wireframe — Cadastro, autenticação e saída da conta](./img/wireframe-fn-01-conta.png)

#### HU-001 — Criar uma conta usando nome, e-mail e senha

**Descrição (padrão Connextra):**

> Como estudante (Marina),  
> eu quero criar uma conta usando nome, e-mail e senha,  
> para acessar o TaskEasy com seus próprios dados.

**Dependências:**

- Nenhuma — história inicial da funcionalidade.

**Estimativa (Planning Poker):** `5` pontos  
**Prioridade:** CRÍTICA  
**Status:** ⬜ Não iniciado

**Critérios de aceitação (BDD — Gherkin):**

```gherkin
Funcionalidade: Cadastro, autenticação e saída da conta
  História: HU-001

  Cenário 1: Fluxo principal
    Dado que os campos obrigatórios são apresentados
    Quando a pessoa informa nome, e-mail válido e senha que atende à regra definida
    Então a conta é criada e o sistema confirma o cadastro

  Cenário 2: Validação ou exceção
    Dado que o e-mail informado já está associado a uma conta
    Quando a pessoa tenta cadastrar esse mesmo e-mail
    Então o sistema informa que o e-mail já está em uso e não cria outra conta

  Cenário 3: Persistência ou comportamento alternativo
    Dado que a senha não atende à política mínima de segurança
    Quando a pessoa envia o formulário
    Então o sistema informa a validação necessária e não cria a conta

```

#### HU-002 — Entrar com e-mail e senha cadastrados

**Descrição (padrão Connextra):**

> Como trabalhador (Pedro),  
> eu quero entrar com e-mail e senha cadastrados,  
> para acessar suas tarefas com segurança.

**Dependências:**

- Depende de: HU-001.

**Estimativa (Planning Poker):** `5` pontos  
**Prioridade:** CRÍTICA  
**Status:** ⬜ Não iniciado

**Critérios de aceitação (BDD — Gherkin):**

```gherkin
Funcionalidade: Cadastro, autenticação e saída da conta
  História: HU-002

  Cenário 1: Fluxo principal
    Dado que a pessoa possui uma conta cadastrada
    Quando informa e-mail e senha corretos
    Então o sistema autentica a pessoa e abre sua área de tarefas

  Cenário 2: Validação ou exceção
    Dado que o e-mail ou a senha não correspondem a uma conta válida
    Quando a pessoa tenta entrar
    Então o sistema informa que as credenciais são inválidas sem revelar qual dado falhou

  Cenário 3: Persistência ou comportamento alternativo
    Dado que os campos de acesso estão vazios
    Quando a pessoa solicita entrar
    Então o sistema solicita o preenchimento dos campos obrigatórios

```

#### HU-003 — Encerrar minha sessão

**Descrição (padrão Connextra):**

> Como estudante (Marina),  
> eu quero encerrar minha sessão,  
> para impedir que outra pessoa use minha conta no mesmo dispositivo.

**Dependências:**

- Depende de: HU-002.

**Estimativa (Planning Poker):** `2` pontos  
**Prioridade:** ALTA  
**Status:** ⬜ Não iniciado

**Critérios de aceitação (BDD — Gherkin):**

```gherkin
Funcionalidade: Cadastro, autenticação e saída da conta
  História: HU-003

  Cenário 1: Fluxo principal
    Dado que a pessoa está autenticada
    Quando seleciona a opção Sair
    Então o sistema encerra a sessão e retorna à tela de acesso

  Cenário 2: Validação ou exceção
    Dado que a sessão foi encerrada
    Quando a pessoa tenta abrir uma área protegida
    Então o sistema solicita novo acesso

  Cenário 3: Persistência ou comportamento alternativo
    Dado que a pessoa seleciona Sair
    Quando a sessão é encerrada
    Então os dados da conta não são apagados

```

### FN-02 — Cadastro de tarefas

**Valor de negócio:** Registrar novas atividades com informações suficientes para identificá-las e acompanhá-las.

**Wireframe da funcionalidade:** `./img/wireframe-fn-02-cadastro.png`

![Wireframe — Cadastro de tarefas](./img/wireframe-fn-02-cadastro.png)

#### HU-004 — Cadastrar uma tarefa com título

**Descrição (padrão Connextra):**

> Como estudante (Marina),  
> eu quero cadastrar uma tarefa com título,  
> para registrar rapidamente uma atividade que preciso realizar.

**Dependências:**

- Depende de: HU-002.

**Estimativa (Planning Poker):** `5` pontos  
**Prioridade:** CRÍTICA  
**Status:** ⬜ Não iniciado

**Critérios de aceitação (BDD — Gherkin):**

```gherkin
Funcionalidade: Cadastro de tarefas
  História: HU-004

  Cenário 1: Fluxo principal
    Dado que a pessoa está autenticada e abriu o formulário de nova tarefa
    Quando informa um título válido e confirma o cadastro
    Então o sistema salva a tarefa associada à conta da pessoa

  Cenário 2: Validação ou exceção
    Dado que o título está vazio ou contém apenas espaços
    Quando a pessoa tenta salvar a tarefa
    Então o sistema informa que o título é obrigatório e não salva o registro

  Cenário 3: Persistência ou comportamento alternativo
    Dado que a tarefa foi salva com sucesso
    Quando a pessoa retorna à lista
    Então a nova tarefa aparece com situação pendente

```

#### HU-005 — Adicionar uma descrição à tarefa

**Descrição (padrão Connextra):**

> Como trabalhador (Pedro),  
> eu quero adicionar uma descrição à tarefa,  
> para registrar detalhes que me ajudem a lembrar o que precisa ser feito.

**Dependências:**

- Depende de: HU-004.

**Estimativa (Planning Poker):** `3` pontos  
**Prioridade:** ALTA  
**Status:** ⬜ Não iniciado

**Critérios de aceitação (BDD — Gherkin):**

```gherkin
Funcionalidade: Cadastro de tarefas
  História: HU-005

  Cenário 1: Fluxo principal
    Dado que a pessoa está cadastrando uma tarefa
    Quando preenche título e descrição
    Então o sistema salva os dois campos na tarefa

  Cenário 2: Validação ou exceção
    Dado que a pessoa informa título e deixa a descrição vazia
    Quando confirma o cadastro
    Então o sistema permite salvar a tarefa, pois a descrição é opcional

  Cenário 3: Persistência ou comportamento alternativo
    Dado que a tarefa possui descrição cadastrada
    Quando a pessoa consulta seus detalhes
    Então o sistema apresenta a descrição registrada

```

#### HU-006 — Receber confirmação após salvar uma tarefa

**Descrição (padrão Connextra):**

> Como estudante (Marina),  
> eu quero receber confirmação após salvar uma tarefa,  
> para saber que a atividade foi registrada corretamente.

**Dependências:**

- Depende de: HU-004.

**Estimativa (Planning Poker):** `2` pontos  
**Prioridade:** MÉDIA  
**Status:** ⬜ Não iniciado

**Critérios de aceitação (BDD — Gherkin):**

```gherkin
Funcionalidade: Cadastro de tarefas
  História: HU-006

  Cenário 1: Fluxo principal
    Dado que a pessoa preenche os dados válidos da tarefa
    Quando confirma o cadastro
    Então o sistema apresenta confirmação de sucesso

  Cenário 2: Validação ou exceção
    Dado que ocorre uma falha ao salvar a tarefa
    Quando a pessoa confirma o cadastro
    Então o sistema informa que não foi possível salvar e mantém os dados preenchidos quando possível

  Cenário 3: Persistência ou comportamento alternativo
    Dado que a tarefa é salva
    Quando a pessoa consulta a lista
    Então o sistema apresenta o registro sem duplicá-lo

```

### FN-03 — Data de vencimento

**Valor de negócio:** Associar uma data limite à tarefa para ajudar a pessoa a acompanhar prazos.

**Wireframe da funcionalidade:** `./img/wireframe-fn-03-vencimento.png`

![Wireframe — Data de vencimento](./img/wireframe-fn-03-vencimento.png)

#### HU-007 — Definir uma data de vencimento ao cadastrar uma tarefa

**Descrição (padrão Connextra):**

> Como estudante (Marina),  
> eu quero definir uma data de vencimento ao cadastrar uma tarefa,  
> para identificar até quando preciso concluir a atividade.

**Dependências:**

- Depende de: HU-004.

**Estimativa (Planning Poker):** `3` pontos  
**Prioridade:** ALTA  
**Status:** ⬜ Não iniciado

**Critérios de aceitação (BDD — Gherkin):**

```gherkin
Funcionalidade: Data de vencimento
  História: HU-007

  Cenário 1: Fluxo principal
    Dado que a pessoa está cadastrando uma tarefa
    Quando seleciona uma data válida de vencimento
    Então o sistema salva a data junto à tarefa

  Cenário 2: Validação ou exceção
    Dado que a pessoa não precisa definir prazo para uma atividade
    Quando salva a tarefa sem data
    Então o sistema permite o cadastro sem vencimento

  Cenário 3: Persistência ou comportamento alternativo
    Dado que a pessoa informa uma data em formato inválido
    Quando tenta salvar a tarefa
    Então o sistema solicita uma data válida e não grava o valor inválido

```

#### HU-008 — Visualizar a data de vencimento de uma tarefa

**Descrição (padrão Connextra):**

> Como trabalhador (Pedro),  
> eu quero visualizar a data de vencimento de uma tarefa,  
> para consultar o prazo sem abrir anotações externas.

**Dependências:**

- Depende de: HU-007; HU-004.

**Estimativa (Planning Poker):** `2` pontos  
**Prioridade:** ALTA  
**Status:** ⬜ Não iniciado

**Critérios de aceitação (BDD — Gherkin):**

```gherkin
Funcionalidade: Data de vencimento
  História: HU-008

  Cenário 1: Fluxo principal
    Dado que existe uma tarefa com data de vencimento
    Quando a pessoa visualiza a tarefa na lista ou nos detalhes
    Então o sistema apresenta a data registrada

  Cenário 2: Validação ou exceção
    Dado que a tarefa não possui data de vencimento
    Quando a pessoa visualiza a tarefa
    Então o sistema indica que não há prazo definido

  Cenário 3: Persistência ou comportamento alternativo
    Dado que a data foi registrada
    Quando a pessoa consulta a tarefa novamente
    Então o sistema apresenta a mesma data persistida

```

#### HU-009 — Alterar a data de vencimento de uma tarefa

**Descrição (padrão Connextra):**

> Como estudante (Marina),  
> eu quero alterar a data de vencimento de uma tarefa,  
> para manter o prazo atualizado quando a entrega mudar.

**Dependências:**

- Depende de: HU-005; HU-007.

**Estimativa (Planning Poker):** `3` pontos  
**Prioridade:** MÉDIA  
**Status:** ⬜ Não iniciado

**Critérios de aceitação (BDD — Gherkin):**

```gherkin
Funcionalidade: Data de vencimento
  História: HU-009

  Cenário 1: Fluxo principal
    Dado que a pessoa seleciona uma tarefa existente
    Quando informa uma nova data válida e salva
    Então o sistema atualiza o vencimento

  Cenário 2: Validação ou exceção
    Dado que a pessoa remove a data de vencimento
    Quando salva a alteração
    Então o sistema mantém a tarefa sem data

  Cenário 3: Persistência ou comportamento alternativo
    Dado que a nova data é inválida
    Quando a pessoa tenta salvar
    Então o sistema informa o erro e preserva a data anteriormente salva

```

### FN-04 — Consulta e listagem de tarefas

**Valor de negócio:** Exibir as tarefas cadastradas e suas situações em um único local.

**Wireframe da funcionalidade:** `./img/wireframe-fn-04-lista.png`

![Wireframe — Consulta e listagem de tarefas](./img/wireframe-fn-04-lista.png)

#### HU-010 — Visualizar todas as minhas tarefas

**Descrição (padrão Connextra):**

> Como estudante (Marina),  
> eu quero visualizar todas as minhas tarefas,  
> para saber quais atividades estão registradas.

**Dependências:**

- Depende de: HU-004.

**Estimativa (Planning Poker):** `5` pontos  
**Prioridade:** CRÍTICA  
**Status:** ⬜ Não iniciado

**Critérios de aceitação (BDD — Gherkin):**

```gherkin
Funcionalidade: Consulta e listagem de tarefas
  História: HU-010

  Cenário 1: Fluxo principal
    Dado que a pessoa está autenticada e possui tarefas cadastradas
    Quando abre a lista de tarefas
    Então o sistema apresenta somente as tarefas pertencentes à sua conta

  Cenário 2: Validação ou exceção
    Dado que a pessoa não possui tarefas cadastradas
    Quando abre a lista
    Então o sistema apresenta uma mensagem informando que ainda não há tarefas

  Cenário 3: Persistência ou comportamento alternativo
    Dado que existem tarefas pendentes e concluídas
    Quando a pessoa consulta a lista
    Então o sistema apresenta o título e a situação de cada tarefa

```

#### HU-011 — Consultar os detalhes de uma tarefa

**Descrição (padrão Connextra):**

> Como trabalhador (Pedro),  
> eu quero consultar os detalhes de uma tarefa,  
> para relembrar a descrição e o prazo de uma atividade.

**Dependências:**

- Depende de: HU-010.

**Estimativa (Planning Poker):** `2` pontos  
**Prioridade:** MÉDIA  
**Status:** ⬜ Não iniciado

**Critérios de aceitação (BDD — Gherkin):**

```gherkin
Funcionalidade: Consulta e listagem de tarefas
  História: HU-011

  Cenário 1: Fluxo principal
    Dado que a tarefa pertence à conta autenticada
    Quando a pessoa seleciona a tarefa
    Então o sistema apresenta os dados disponíveis da tarefa

  Cenário 2: Validação ou exceção
    Dado que a tarefa não pertence à conta autenticada
    Quando a pessoa tenta acessar seus detalhes
    Então o sistema impede o acesso ao registro

  Cenário 3: Persistência ou comportamento alternativo
    Dado que a tarefa possui descrição e vencimento
    Quando a pessoa abre os detalhes
    Então o sistema apresenta os valores cadastrados

```

#### HU-012 — Identificar visualmente se uma tarefa está pendente ou concluída

**Descrição (padrão Connextra):**

> Como estudante (Marina),  
> eu quero identificar visualmente se uma tarefa está pendente ou concluída,  
> para entender rapidamente o que ainda preciso fazer.

**Dependências:**

- Depende de: HU-010; HU-019.

**Estimativa (Planning Poker):** `2` pontos  
**Prioridade:** ALTA  
**Status:** ⬜ Não iniciado

**Critérios de aceitação (BDD — Gherkin):**

```gherkin
Funcionalidade: Consulta e listagem de tarefas
  História: HU-012

  Cenário 1: Fluxo principal
    Dado que a lista contém tarefas com situações diferentes
    Quando a pessoa visualiza a lista
    Então o sistema diferencia visualmente tarefas pendentes e concluídas

  Cenário 2: Validação ou exceção
    Dado que uma tarefa está pendente
    Quando a pessoa consulta sua situação
    Então o sistema indica o estado pendente

  Cenário 3: Persistência ou comportamento alternativo
    Dado que uma tarefa foi concluída
    Quando a pessoa consulta sua situação
    Então o sistema indica o estado concluído

```

### FN-05 — Edição de tarefas

**Valor de negócio:** Permitir corrigir ou atualizar os dados de uma atividade já cadastrada.

**Wireframe da funcionalidade:** `./img/wireframe-fn-05-edicao.png`

![Wireframe — Edição de tarefas](./img/wireframe-fn-05-edicao.png)

#### HU-013 — Editar o título de uma tarefa

**Descrição (padrão Connextra):**

> Como estudante (Marina),  
> eu quero editar o título de uma tarefa,  
> para corrigir ou atualizar o nome da atividade.

**Dependências:**

- Depende de: HU-010.

**Estimativa (Planning Poker):** `3` pontos  
**Prioridade:** ALTA  
**Status:** ⬜ Não iniciado

**Critérios de aceitação (BDD — Gherkin):**

```gherkin
Funcionalidade: Edição de tarefas
  História: HU-013

  Cenário 1: Fluxo principal
    Dado que a tarefa pertence à pessoa autenticada
    Quando ela altera o título para um valor válido e salva
    Então o sistema atualiza o título

  Cenário 2: Validação ou exceção
    Dado que a pessoa apaga o título e tenta salvar
    Quando o sistema valida o formulário
    Então o sistema informa que o título é obrigatório e mantém o título anterior

  Cenário 3: Persistência ou comportamento alternativo
    Dado que a alteração é salva
    Quando a pessoa consulta a lista
    Então o novo título é apresentado

```

#### HU-014 — Editar a descrição de uma tarefa

**Descrição (padrão Connextra):**

> Como trabalhador (Pedro),  
> eu quero editar a descrição de uma tarefa,  
> para atualizar instruções ou detalhes da atividade.

**Dependências:**

- Depende de: HU-013.

**Estimativa (Planning Poker):** `2` pontos  
**Prioridade:** MÉDIA  
**Status:** ⬜ Não iniciado

**Critérios de aceitação (BDD — Gherkin):**

```gherkin
Funcionalidade: Edição de tarefas
  História: HU-014

  Cenário 1: Fluxo principal
    Dado que a pessoa edita uma tarefa existente
    Quando altera a descrição e salva
    Então o sistema persiste a nova descrição

  Cenário 2: Validação ou exceção
    Dado que a pessoa apaga a descrição
    Quando salva a tarefa
    Então o sistema permite manter a descrição vazia

  Cenário 3: Persistência ou comportamento alternativo
    Dado que a atualização é concluída
    Quando a pessoa abre os detalhes
    Então o sistema apresenta a descrição atualizada

```

#### HU-015 — Editar a data de vencimento de uma tarefa

**Descrição (padrão Connextra):**

> Como estudante (Marina),  
> eu quero editar a data de vencimento de uma tarefa,  
> para corrigir um prazo que foi alterado.

**Dependências:**

- Depende de: HU-007; HU-010.

**Estimativa (Planning Poker):** `3` pontos  
**Prioridade:** ALTA  
**Status:** ⬜ Não iniciado

**Critérios de aceitação (BDD — Gherkin):**

```gherkin
Funcionalidade: Edição de tarefas
  História: HU-015

  Cenário 1: Fluxo principal
    Dado que a pessoa edita uma tarefa existente
    Quando informa uma nova data válida e salva
    Então o sistema atualiza o vencimento

  Cenário 2: Validação ou exceção
    Dado que a pessoa remove o vencimento
    Quando salva a alteração
    Então o sistema registra a tarefa sem data

  Cenário 3: Persistência ou comportamento alternativo
    Dado que a pessoa informa uma data inválida
    Quando tenta salvar
    Então o sistema apresenta uma mensagem de validação e não substitui a data válida anterior

```

### FN-06 — Exclusão de tarefas

**Valor de negócio:** Remover tarefas que não precisam mais ser acompanhadas, evitando exclusões acidentais.

**Wireframe da funcionalidade:** `./img/wireframe-fn-06-exclusao.png`

![Wireframe — Exclusão de tarefas](./img/wireframe-fn-06-exclusao.png)

#### HU-016 — Excluir uma tarefa que não é mais necessária

**Descrição (padrão Connextra):**

> Como trabalhador (Pedro),  
> eu quero excluir uma tarefa que não é mais necessária,  
> para manter minha lista organizada.

**Dependências:**

- Depende de: HU-010.

**Estimativa (Planning Poker):** `2` pontos  
**Prioridade:** MÉDIA  
**Status:** ⬜ Não iniciado

**Critérios de aceitação (BDD — Gherkin):**

```gherkin
Funcionalidade: Exclusão de tarefas
  História: HU-016

  Cenário 1: Fluxo principal
    Dado que a pessoa seleciona uma tarefa pertencente à sua conta
    Quando solicita a exclusão e confirma
    Então o sistema remove a tarefa da lista

  Cenário 2: Validação ou exceção
    Dado que a pessoa solicita excluir uma tarefa
    Quando cancela a confirmação
    Então o sistema mantém a tarefa

  Cenário 3: Persistência ou comportamento alternativo
    Dado que a exclusão é concluída
    Quando a pessoa consulta a lista
    Então a tarefa removida não é mais apresentada

```

#### HU-017 — Ver uma confirmação antes de excluir uma tarefa

**Descrição (padrão Connextra):**

> Como estudante (Marina),  
> eu quero ver uma confirmação antes de excluir uma tarefa,  
> para evitar apagar uma atividade por engano.

**Dependências:**

- Depende de: HU-016.

**Estimativa (Planning Poker):** `2` pontos  
**Prioridade:** ALTA  
**Status:** ⬜ Não iniciado

**Critérios de aceitação (BDD — Gherkin):**

```gherkin
Funcionalidade: Exclusão de tarefas
  História: HU-017

  Cenário 1: Fluxo principal
    Dado que a pessoa solicita excluir uma tarefa
    Quando o sistema prepara a operação
    Então é apresentada uma confirmação identificando a ação

  Cenário 2: Validação ou exceção
    Dado que a confirmação de exclusão está aberta
    Quando a pessoa escolhe cancelar
    Então o sistema fecha a confirmação sem remover a tarefa

  Cenário 3: Persistência ou comportamento alternativo
    Dado que a confirmação de exclusão está aberta
    Quando a pessoa confirma
    Então o sistema prossegue com a exclusão

```

#### HU-018 — Receber retorno após excluir uma tarefa

**Descrição (padrão Connextra):**

> Como trabalhador (Pedro),  
> eu quero receber retorno após excluir uma tarefa,  
> para saber se a remoção foi realizada.

**Dependências:**

- Depende de: HU-016.

**Estimativa (Planning Poker):** `1` pontos  
**Prioridade:** BAIXA  
**Status:** ⬜ Não iniciado

**Critérios de aceitação (BDD — Gherkin):**

```gherkin
Funcionalidade: Exclusão de tarefas
  História: HU-018

  Cenário 1: Fluxo principal
    Dado que a pessoa confirma a exclusão
    Quando a operação é concluída
    Então o sistema informa que a tarefa foi excluída

  Cenário 2: Validação ou exceção
    Dado que ocorre uma falha na exclusão
    Quando a pessoa confirma a operação
    Então o sistema informa que não foi possível excluir

  Cenário 3: Persistência ou comportamento alternativo
    Dado que a exclusão falha
    Quando a pessoa retorna à lista
    Então a tarefa continua disponível

```

### FN-07 — Conclusão de tarefas

**Valor de negócio:** Registrar a conclusão de uma atividade sem removê-la do histórico da lista.

**Wireframe da funcionalidade:** `./img/wireframe-fn-07-conclusao.png`

![Wireframe — Conclusão de tarefas](./img/wireframe-fn-07-conclusao.png)

#### HU-019 — Marcar uma tarefa pendente como concluída

**Descrição (padrão Connextra):**

> Como estudante (Marina),  
> eu quero marcar uma tarefa pendente como concluída,  
> para registrar que finalizei a atividade.

**Dependências:**

- Depende de: HU-010.

**Estimativa (Planning Poker):** `3` pontos  
**Prioridade:** ALTA  
**Status:** ⬜ Não iniciado

**Critérios de aceitação (BDD — Gherkin):**

```gherkin
Funcionalidade: Conclusão de tarefas
  História: HU-019

  Cenário 1: Fluxo principal
    Dado que a tarefa está pendente e pertence à pessoa autenticada
    Quando a pessoa aciona Concluir
    Então o sistema altera a situação para concluída

  Cenário 2: Validação ou exceção
    Dado que a tarefa é marcada como concluída
    Quando a pessoa consulta a lista
    Então a tarefa continua visível com situação concluída

  Cenário 3: Persistência ou comportamento alternativo
    Dado que a pessoa tenta concluir uma tarefa de outra conta
    Quando solicita a alteração
    Então o sistema impede a operação

```

#### HU-020 — Identificar a confirmação de que uma tarefa foi concluída

**Descrição (padrão Connextra):**

> Como trabalhador (Pedro),  
> eu quero identificar a confirmação de que uma tarefa foi concluída,  
> para ter certeza de que o andamento foi atualizado.

**Dependências:**

- Depende de: HU-019.

**Estimativa (Planning Poker):** `2` pontos  
**Prioridade:** MÉDIA  
**Status:** ⬜ Não iniciado

**Critérios de aceitação (BDD — Gherkin):**

```gherkin
Funcionalidade: Conclusão de tarefas
  História: HU-020

  Cenário 1: Fluxo principal
    Dado que a tarefa está pendente
    Quando a pessoa conclui a tarefa
    Então o sistema apresenta a situação concluída

  Cenário 2: Validação ou exceção
    Dado que a atualização da situação falha
    Quando a pessoa tenta concluir
    Então o sistema informa que não foi possível atualizar

  Cenário 3: Persistência ou comportamento alternativo
    Dado que a conclusão foi salva
    Quando a pessoa atualiza ou reabre a lista
    Então a situação continua concluída

```

#### HU-021 — Voltar uma tarefa concluída para pendente

**Descrição (padrão Connextra):**

> Como estudante (Marina),  
> eu quero voltar uma tarefa concluída para pendente,  
> para corrigir uma conclusão marcada por engano ou reabrir uma atividade.

**Dependências:**

- Depende de: HU-019.

**Estimativa (Planning Poker):** `3` pontos  
**Prioridade:** MÉDIA  
**Status:** ⬜ Não iniciado

**Critérios de aceitação (BDD — Gherkin):**

```gherkin
Funcionalidade: Conclusão de tarefas
  História: HU-021

  Cenário 1: Fluxo principal
    Dado que a tarefa está concluída
    Quando a pessoa seleciona Reabrir ou Marcar como pendente
    Então o sistema altera a situação para pendente

  Cenário 2: Validação ou exceção
    Dado que a tarefa é reaberta
    Quando a pessoa consulta a lista
    Então o sistema apresenta a situação pendente

  Cenário 3: Persistência ou comportamento alternativo
    Dado que a atualização falha
    Quando a pessoa tenta reabrir
    Então o sistema informa a falha e mantém a situação anterior

```

### FN-08 — Filtro por situação

**Valor de negócio:** Reduzir a lista exibida conforme a situação das tarefas.

**Wireframe da funcionalidade:** `./img/wireframe-fn-08-filtros.png`

![Wireframe — Filtro por situação](./img/wireframe-fn-08-filtros.png)

#### HU-022 — Visualizar somente tarefas pendentes

**Descrição (padrão Connextra):**

> Como estudante (Marina),  
> eu quero visualizar somente tarefas pendentes,  
> para concentrar-me nas atividades que ainda preciso realizar.

**Dependências:**

- Depende de: HU-010; HU-019.

**Estimativa (Planning Poker):** `2` pontos  
**Prioridade:** ALTA  
**Status:** ⬜ Não iniciado

**Critérios de aceitação (BDD — Gherkin):**

```gherkin
Funcionalidade: Filtro por situação
  História: HU-022

  Cenário 1: Fluxo principal
    Dado que existem tarefas pendentes e concluídas
    Quando a pessoa seleciona o filtro Pendentes
    Então o sistema exibe somente tarefas pendentes

  Cenário 2: Validação ou exceção
    Dado que não existem tarefas pendentes
    Quando a pessoa seleciona o filtro Pendentes
    Então o sistema informa que não há resultados para o filtro

  Cenário 3: Persistência ou comportamento alternativo
    Dado que o filtro Pendentes está ativo
    Quando a pessoa consulta a lista
    Então nenhuma tarefa concluída é apresentada

```

#### HU-023 — Visualizar somente tarefas concluídas

**Descrição (padrão Connextra):**

> Como trabalhador (Pedro),  
> eu quero visualizar somente tarefas concluídas,  
> para consultar o que já finalizei.

**Dependências:**

- Depende de: HU-010; HU-019.

**Estimativa (Planning Poker):** `2` pontos  
**Prioridade:** MÉDIA  
**Status:** ⬜ Não iniciado

**Critérios de aceitação (BDD — Gherkin):**

```gherkin
Funcionalidade: Filtro por situação
  História: HU-023

  Cenário 1: Fluxo principal
    Dado que existem tarefas pendentes e concluídas
    Quando a pessoa seleciona o filtro Concluídas
    Então o sistema exibe somente tarefas concluídas

  Cenário 2: Validação ou exceção
    Dado que não existem tarefas concluídas
    Quando a pessoa seleciona o filtro Concluídas
    Então o sistema informa que não há resultados para o filtro

  Cenário 3: Persistência ou comportamento alternativo
    Dado que o filtro Concluídas está ativo
    Quando a pessoa consulta a lista
    Então nenhuma tarefa pendente é apresentada

```

#### HU-024 — Voltar a visualizar todas as tarefas após aplicar um filtro

**Descrição (padrão Connextra):**

> Como estudante (Marina),  
> eu quero voltar a visualizar todas as tarefas após aplicar um filtro,  
> para retomar a visão completa da minha lista.

**Dependências:**

- Depende de: HU-022; HU-023.

**Estimativa (Planning Poker):** `1` pontos  
**Prioridade:** MÉDIA  
**Status:** ⬜ Não iniciado

**Critérios de aceitação (BDD — Gherkin):**

```gherkin
Funcionalidade: Filtro por situação
  História: HU-024

  Cenário 1: Fluxo principal
    Dado que um filtro de situação está ativo
    Quando a pessoa seleciona Todas
    Então o sistema apresenta tarefas pendentes e concluídas

  Cenário 2: Validação ou exceção
    Dado que a pessoa seleciona Todas
    Quando não há tarefas cadastradas
    Então o sistema apresenta a mensagem de lista vazia

  Cenário 3: Persistência ou comportamento alternativo
    Dado que a pessoa muda o filtro
    Quando a lista é atualizada
    Então o sistema mantém os registros e altera apenas a visualização

```

### FN-09 — Ordenação por vencimento

**Valor de negócio:** Organizar as tarefas com prazo mais próximo em posição de destaque e manter tarefas sem data ao final.

**Wireframe da funcionalidade:** `./img/wireframe-fn-09-ordenacao.png`

![Wireframe — Ordenação por vencimento](./img/wireframe-fn-09-ordenacao.png)

#### HU-025 — Ordenar tarefas pela data de vencimento mais próxima

**Descrição (padrão Connextra):**

> Como estudante (Marina),  
> eu quero ordenar tarefas pela data de vencimento mais próxima,  
> para identificar primeiro as atividades com prazo urgente.

**Dependências:**

- Depende de: HU-007; HU-010.

**Estimativa (Planning Poker):** `3` pontos  
**Prioridade:** MÉDIA  
**Status:** ⬜ Não iniciado

**Critérios de aceitação (BDD — Gherkin):**

```gherkin
Funcionalidade: Ordenação por vencimento
  História: HU-025

  Cenário 1: Fluxo principal
    Dado que existem tarefas com datas de vencimento diferentes
    Quando a pessoa seleciona ordenar por vencimento
    Então o sistema apresenta primeiro a tarefa com data mais próxima

  Cenário 2: Validação ou exceção
    Dado que existem tarefas com e sem vencimento
    Quando a pessoa ordena por vencimento
    Então o sistema posiciona tarefas sem data depois das tarefas com data

  Cenário 3: Persistência ou comportamento alternativo
    Dado que duas tarefas possuem a mesma data
    Quando a pessoa ordena por vencimento
    Então o sistema mantém ambas na lista sem perder registros

```

#### HU-026 — Visualizar a ordem de vencimento de forma consistente

**Descrição (padrão Connextra):**

> Como trabalhador (Pedro),  
> eu quero visualizar a ordem de vencimento de forma consistente,  
> para confiar que a lista respeita os prazos registrados.

**Dependências:**

- Depende de: HU-025.

**Estimativa (Planning Poker):** `2` pontos  
**Prioridade:** MÉDIA  
**Status:** ⬜ Não iniciado

**Critérios de aceitação (BDD — Gherkin):**

```gherkin
Funcionalidade: Ordenação por vencimento
  História: HU-026

  Cenário 1: Fluxo principal
    Dado que a ordenação por vencimento está selecionada
    Quando a pessoa consulta a lista novamente
    Então o sistema mantém a ordem conforme as datas

  Cenário 2: Validação ou exceção
    Dado que uma tarefa tem sua data alterada
    Quando a pessoa retorna à lista ordenada
    Então o sistema reflete a nova posição correspondente ao prazo

  Cenário 3: Persistência ou comportamento alternativo
    Dado que não há datas cadastradas nas tarefas
    Quando a pessoa seleciona ordenação por vencimento
    Então o sistema mantém todas as tarefas visíveis

```

#### HU-027 — Combinar a ordenação por vencimento com a consulta das tarefas

**Descrição (padrão Connextra):**

> Como estudante (Marina),  
> eu quero combinar a ordenação por vencimento com a consulta das tarefas,  
> para encontrar prazos sem perder a visão das situações.

**Dependências:**

- Depende de: HU-025; HU-022; HU-023.

**Estimativa (Planning Poker):** `2` pontos  
**Prioridade:** BAIXA  
**Status:** ⬜ Não iniciado

**Critérios de aceitação (BDD — Gherkin):**

```gherkin
Funcionalidade: Ordenação por vencimento
  História: HU-027

  Cenário 1: Fluxo principal
    Dado que a pessoa seleciona um filtro de situação e a ordenação por vencimento
    Quando a lista é atualizada
    Então o sistema exibe apenas a situação escolhida em ordem de vencimento

  Cenário 2: Validação ou exceção
    Dado que o filtro selecionado não possui resultados
    Quando a pessoa aplica a ordenação
    Então o sistema mantém a mensagem de ausência de resultados

  Cenário 3: Persistência ou comportamento alternativo
    Dado que a pessoa remove o filtro
    Quando mantém a ordenação por vencimento
    Então o sistema apresenta todas as tarefas ordenadas

```

### FN-10 — Contadores de tarefas

**Valor de negócio:** Apresentar quantidades de tarefas pendentes e concluídas para oferecer uma visão rápida do andamento.

**Wireframe da funcionalidade:** `./img/wireframe-fn-10-contadores.png`

![Wireframe — Contadores de tarefas](./img/wireframe-fn-10-contadores.png)

#### HU-028 — Visualizar a quantidade de tarefas pendentes

**Descrição (padrão Connextra):**

> Como estudante (Marina),  
> eu quero visualizar a quantidade de tarefas pendentes,  
> para saber rapidamente quantas atividades ainda preciso concluir.

**Dependências:**

- Depende de: HU-010; HU-019.

**Estimativa (Planning Poker):** `2` pontos  
**Prioridade:** MÉDIA  
**Status:** ⬜ Não iniciado

**Critérios de aceitação (BDD — Gherkin):**

```gherkin
Funcionalidade: Contadores de tarefas
  História: HU-028

  Cenário 1: Fluxo principal
    Dado que a pessoa possui tarefas cadastradas
    Quando acessa o resumo da lista
    Então o sistema apresenta a quantidade de tarefas pendentes

  Cenário 2: Validação ou exceção
    Dado que não existem tarefas pendentes
    Quando a pessoa consulta o resumo
    Então o contador de pendentes apresenta zero

  Cenário 3: Persistência ou comportamento alternativo
    Dado que uma tarefa pendente é concluída
    Quando o resumo é atualizado
    Então o contador de pendentes diminui em uma unidade

```

#### HU-029 — Visualizar a quantidade de tarefas concluídas

**Descrição (padrão Connextra):**

> Como trabalhador (Pedro),  
> eu quero visualizar a quantidade de tarefas concluídas,  
> para acompanhar o volume de atividades finalizadas.

**Dependências:**

- Depende de: HU-010; HU-019.

**Estimativa (Planning Poker):** `2` pontos  
**Prioridade:** MÉDIA  
**Status:** ⬜ Não iniciado

**Critérios de aceitação (BDD — Gherkin):**

```gherkin
Funcionalidade: Contadores de tarefas
  História: HU-029

  Cenário 1: Fluxo principal
    Dado que a pessoa possui tarefas concluídas
    Quando acessa o resumo da lista
    Então o sistema apresenta a quantidade de tarefas concluídas

  Cenário 2: Validação ou exceção
    Dado que não existem tarefas concluídas
    Quando a pessoa consulta o resumo
    Então o contador de concluídas apresenta zero

  Cenário 3: Persistência ou comportamento alternativo
    Dado que uma tarefa pendente é concluída
    Quando o resumo é atualizado
    Então o contador de concluídas aumenta em uma unidade

```

#### HU-030 — Consultar contadores atualizados após mudanças nas tarefas

**Descrição (padrão Connextra):**

> Como estudante (Marina),  
> eu quero consultar contadores atualizados após mudanças nas tarefas,  
> para ter uma visão confiável do andamento atual.

**Dependências:**

- Depende de: HU-028; HU-029; HU-004; HU-016; HU-019.

**Estimativa (Planning Poker):** `3` pontos  
**Prioridade:** MÉDIA  
**Status:** ⬜ Não iniciado

**Critérios de aceitação (BDD — Gherkin):**

```gherkin
Funcionalidade: Contadores de tarefas
  História: HU-030

  Cenário 1: Fluxo principal
    Dado que a pessoa cadastra, conclui ou exclui uma tarefa
    Quando a operação é concluída
    Então os contadores refletem a nova quantidade de tarefas

  Cenário 2: Validação ou exceção
    Dado que uma operação não é concluída por falha
    Quando a pessoa consulta o resumo
    Então os contadores não são alterados indevidamente

  Cenário 3: Persistência ou comportamento alternativo
    Dado que a pessoa atualiza a página
    Quando o sistema carrega as tarefas salvas
    Então os contadores correspondem aos registros persistidos

```

## 4. Validação INVEST

Legenda: **S** = atende inicialmente; **A** = atenção/ajuste necessário. A validação é documental e preliminar; deve ser revista pela equipe com o Product Owner.

| História | Independente | Negociável | Valiosa | Estimável | Pequena | Testável | Observação |
|---|:---:|:---:|:---:|:---:|:---:|:---:|---|
| HU-001 | S | S | S | S | S | S | História inicial, sem dependência funcional. |
| HU-002 | A | S | S | S | S | S | Há dependência explícita; planejar após a história indicada. |
| HU-003 | A | S | S | S | S | S | Há dependência explícita; planejar após a história indicada. |
| HU-004 | A | S | S | S | S | S | Há dependência explícita; planejar após a história indicada. |
| HU-005 | A | S | S | S | S | S | Há dependência explícita; planejar após a história indicada. |
| HU-006 | A | S | S | S | S | S | Há dependência explícita; planejar após a história indicada. |
| HU-007 | A | S | S | S | S | S | Há dependência explícita; planejar após a história indicada. |
| HU-008 | A | S | S | S | S | S | Há dependência explícita; planejar após a história indicada. |
| HU-009 | A | S | S | S | S | S | Há dependência explícita; planejar após a história indicada. |
| HU-010 | A | S | S | S | S | S | Há dependência explícita; planejar após a história indicada. |
| HU-011 | A | S | S | S | S | S | Há dependência explícita; planejar após a história indicada. |
| HU-012 | A | S | S | S | S | S | Há dependência explícita; planejar após a história indicada. |
| HU-013 | A | S | S | S | S | S | Há dependência explícita; planejar após a história indicada. |
| HU-014 | A | S | S | S | S | S | Há dependência explícita; planejar após a história indicada. |
| HU-015 | A | S | S | S | S | S | Há dependência explícita; planejar após a história indicada. |
| HU-016 | A | S | S | S | S | S | Há dependência explícita; planejar após a história indicada. |
| HU-017 | A | S | S | S | S | S | Há dependência explícita; planejar após a história indicada. |
| HU-018 | A | S | S | S | S | S | Há dependência explícita; planejar após a história indicada. |
| HU-019 | A | S | S | S | S | S | Há dependência explícita; planejar após a história indicada. |
| HU-020 | A | S | S | S | S | S | Há dependência explícita; planejar após a história indicada. |
| HU-021 | A | S | S | S | S | S | Há dependência explícita; planejar após a história indicada. |
| HU-022 | A | S | S | S | S | S | Há dependência explícita; planejar após a história indicada. |
| HU-023 | A | S | S | S | S | S | Há dependência explícita; planejar após a história indicada. |
| HU-024 | A | S | S | S | S | S | Há dependência explícita; planejar após a história indicada. |
| HU-025 | A | S | S | S | S | S | Há dependência explícita; planejar após a história indicada. |
| HU-026 | A | S | S | S | S | S | Há dependência explícita; planejar após a história indicada. |
| HU-027 | A | S | S | S | S | S | Há dependência explícita; planejar após a história indicada. |
| HU-028 | A | S | S | S | S | S | Há dependência explícita; planejar após a história indicada. |
| HU-029 | A | S | S | S | S | S | Há dependência explícita; planejar após a história indicada. |
| HU-030 | A | S | S | S | S | S | Há dependência explícita; planejar após a história indicada. |

**Resultado da revisão:** as histórias possuem valor identificável, estimativa inicial e critérios observáveis. As histórias marcadas com atenção em independência dependem de capacidades anteriores; isso não impede o refinamento, mas deve ser considerado no planejamento. Nenhuma história recebeu 8 ou 13 pontos nesta primeira decomposição.

## 5. Dependências e sequência sugerida

A sequência abaixo respeita as dependências funcionais identificadas. Ela é uma sugestão de planejamento, não uma ordem obrigatória de implementação de todas as histórias.

| Sequência | Histórias | Justificativa |
|---|---|---|
| 1. Acesso e registro | HU-001 a HU-009 | Criar conta, autenticar e permitir registrar tarefa e prazo. HU-003 depende de sessão autenticada. |
| 2. Consulta e manutenção | HU-010 a HU-018 | A lista e os detalhes permitem localizar, editar e excluir tarefas. |
| 3. Situação e filtros | HU-019 a HU-024 | A conclusão fornece os estados usados pelos filtros. |
| 4. Organização e resumo | HU-025 a HU-030 | Ordenação e contadores dependem de tarefas, datas e situações persistidas. |

## 6. Observações e decisões pendentes

- As duas personas e as dez funcionalidades foram mantidas conforme a Etapa 1.
- A descrição não presume stack, banco de dados, framework ou arquitetura, pois esses itens não estão definidos nos artefatos fornecidos.
- A política exata de senha, os limites de tamanho dos campos e o formato de apresentação das datas precisam ser definidos pela equipe antes da implementação.
- Os wireframes são protótipos de baixa fidelidade para comunicar estrutura e fluxo. Não representam identidade visual final nem telas implementadas.
- A equipe deve revisar estimativas, prioridades, dependências e critérios com o professor/Product Owner.
- O escopo continua sem compartilhamento de tarefas, notificações ou calendário integrado, conforme a descoberta inicial.

---

[⬅ Etapa 1 — Product Backlog](../01_descoberta/03_product_backlog.md) | [README do projeto](../../README.md)
