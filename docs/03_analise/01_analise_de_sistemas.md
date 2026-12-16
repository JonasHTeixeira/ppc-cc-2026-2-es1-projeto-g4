# ETAPA 3 — ANÁLISE DE SISTEMAS

> Projeto: **TaskEasy**  
> Etapa: **03 — Análise**  
> Base: [Backlog Refinado da Etapa 2](../02_refinamento/01_product_backlog_refinado.md), [Product Backlog e RNFs da Etapa 1](../01_descoberta/03_product_backlog.md) e template disponibilizado pelo professor.

## Objetivo

Esta etapa traduz as 30 histórias de usuário do backlog refinado em uma modelagem orientada a objetos, seguindo três passos conectados:

1. **Cartões CRC:** identificação das classes do domínio a partir dos substantivos das histórias, com suas responsabilidades e colaboradores.
2. **Modelo de Domínio:** consolidação dos cartões em um Diagrama de Classes de Análise, com atributos, operações e associações com multiplicidade.
3. **Diagramas de Sequência:** validação das colaborações nos fluxos críticos do MVP (`HU-004` e `HU-002`), com caminho feliz e cenário de exceção (`alt`) retirado do Gherkin da Etapa 2.

**Convenções:** a modelagem é de **análise**: descreve o problema de negócio e não presume linguagem, framework ou banco de dados, que continuam pendentes de decisão da equipe (ver [`plan.md`](../plan.md)). Os tipos (`String`, `Data`, `DataHora`, `Boolean`, `Inteiro`) são conceituais.

---

## 1. CARTÕES CRC (ANÁLISE DE RESPONSABILIDADES)

> **Foco:** Descobrir e validar as classes do domínio de forma rápida antes de desenhar a UML. Evite criar classes "faz-tudo" (baixa coesão) ou classes sem função clara.

### Identificação das classes candidatas

Substantivos relevantes extraídos das histórias e o destino de cada um:

| Substantivo nas HUs | Exemplos de HUs | Decisão |
|---|---|---|
| conta, pessoa, nome, e-mail, senha | HU-001, HU-002 | Classe **`Usuario`** (nome, e-mail e senha viram atributos) |
| sessão, acesso, área protegida | HU-002, HU-003 | Classe **`Sessao`** |
| cadastro de conta, credenciais | HU-001, HU-002 | Classe de serviço **`ServicoAutenticacao`** (regras que envolvem várias contas, como e-mail único) |
| lista de tarefas, filtro, ordenação, contadores | HU-010, HU-022 a HU-030 | Classe **`ListaDeTarefas`** (operações sobre o conjunto de tarefas de um usuário) |
| tarefa, título, descrição, data de vencimento | HU-004 a HU-021 | Classe **`Tarefa`** (título, descrição e vencimento viram atributos) |
| situação, pendente, concluída | HU-012, HU-019, HU-021 | Enumeração **`SituacaoTarefa`** |
| tela, formulário, botão, mensagem, confirmação | HU-006, HU-017, HU-018, HU-020 | **Não** viram classes de domínio: pertencem à interface (wireframes da Etapa 2) e aparecem só como objetos de fronteira nos diagramas de sequência |
| notificação, calendário, compartilhamento | — | Fora do escopo do MVP (README e `constitution.md`) |

### Cartões CRC do Projeto

#### Cartão CRC: `Usuario`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :-- | :-- |
| **Sabe:** nome, e-mail, senha armazenada como hash (RNF.5) e data de cadastro | `ListaDeTarefas` |
| **Faz:** valida o formato do e-mail (HU-001) | `Sessao` |
| **Faz:** valida a senha contra a política mínima de segurança (HU-001, cenário 3) | |
| **Faz:** verifica se a senha informada confere com o hash armazenado (HU-002) | |

#### Cartão CRC: `ServicoAutenticacao`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :-- | :-- |
| **Sabe:** quais contas estão cadastradas, localizando-as pelo e-mail | `Usuario` |
| **Faz:** cadastra uma conta garantindo que o e-mail ainda não está em uso (HU-001, cenário 2) | `Sessao` |
| **Faz:** autentica e-mail e senha sem revelar qual dado falhou (HU-002, cenário 2) | `ListaDeTarefas` |
| **Faz:** abre a sessão do usuário autenticado e a encerra quando solicitado (HU-002, HU-003) | |

#### Cartão CRC: `Sessao`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :-- | :-- |
| **Sabe:** qual usuário está autenticado, quando a sessão começou e se ainda está ativa | `Usuario` |
| **Faz:** entrega somente a lista de tarefas do usuário autenticado (RNF.6, HU-010 cenário 1) | `ListaDeTarefas` |
| **Faz:** encerra-se sem apagar os dados da conta (HU-003, cenário 3) | |
| **Faz:** informa se está ativa, para que áreas protegidas exijam novo acesso após o encerramento (HU-003, cenário 2) | |

#### Cartão CRC: `ListaDeTarefas`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :-- | :-- |
| **Sabe:** as tarefas pertencentes a um único usuário | `Tarefa` |
| **Faz:** cadastra uma nova tarefa válida e a adiciona sem duplicá-la (HU-004, HU-006) | `Usuario` |
| **Faz:** lista as tarefas e indica quando não há nenhuma (HU-010) | `SituacaoTarefa` |
| **Faz:** exclui uma tarefa confirmada pela pessoa (HU-016) | |
| **Faz:** filtra por situação pendente ou concluída e volta a mostrar todas (HU-022 a HU-024) | |
| **Faz:** ordena pela data de vencimento, com tarefas sem data ao final e sem perder registros de mesma data (HU-025 a HU-027) | |
| **Faz:** conta as tarefas pendentes e concluídas a partir dos registros persistidos (HU-028 a HU-030) | |

> **Coesão:** todas as responsabilidades da `ListaDeTarefas` operam sobre o **conjunto** de tarefas de um usuário. O que diz respeito a **uma** tarefa (validar, editar, concluir) fica na própria `Tarefa`, o que evita uma classe "faz-tudo".

#### Cartão CRC: `Tarefa`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :-- | :-- |
| **Sabe:** título, descrição (opcional), data de vencimento (opcional), situação e data de criação | `SituacaoTarefa` |
| **Faz:** valida o título obrigatório, recusando vazio ou só espaços (HU-004, cenário 2) | `ListaDeTarefas` |
| **Faz:** valida a data de vencimento e aceita a tarefa sem prazo (HU-007) | |
| **Faz:** informa se possui prazo definido (HU-008, cenário 2) | |
| **Faz:** atualiza título, descrição e vencimento (HU-009, HU-013 a HU-015) | |
| **Faz:** passa para concluída e volta para pendente (HU-019, HU-021) | |

#### Cartão CRC: `SituacaoTarefa` (enumeração)

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :-- | :-- |
| **Sabe:** os valores possíveis da situação de uma tarefa: `PENDENTE` (padrão ao cadastrar, HU-004 cenário 3) e `CONCLUIDA` | — |

### Rastreabilidade Classe × Histórias

| Classe | Histórias atendidas |
|---|---|
| `Usuario` | HU-001, HU-002 |
| `ServicoAutenticacao` | HU-001, HU-002, HU-003 |
| `Sessao` | HU-002, HU-003 e, indiretamente, todas as HUs que exigem pessoa autenticada (RNF.6) |
| `ListaDeTarefas` | HU-004, HU-006, HU-010, HU-016, HU-022 a HU-030 |
| `Tarefa` | HU-004, HU-005, HU-007 a HU-009, HU-011, HU-013 a HU-015, HU-019 a HU-021 |
| `SituacaoTarefa` | HU-004, HU-012, HU-019, HU-021 a HU-024, HU-028, HU-029 |

> HU-006, HU-011, HU-012, HU-017, HU-018 e HU-020 têm sua parte visual (mensagens, confirmações e destaque da situação) tratada na interface; o domínio fornece os dados e o resultado das operações.

> **Validação rápida do CRC:**
>
> - [x] Cada classe possui um papel único e bem definido (não está sobrecarregada)? Sim: autenticação, sessão, conta, conjunto de tarefas e tarefa individual ficaram separados.
> - [x] Todo colaborador listado realmente existe como um Cartão CRC (ou é um sistema externo)? Sim: os colaboradores são as seis classes acima.
> - [x] Todas as entidades citadas nas `HU` do MVP foram contempladas? Sim: as quatro HUs críticas (HU-001, HU-002, HU-004, HU-010) e as demais estão na tabela de rastreabilidade.

---

## 2. MODELO DE DOMÍNIO (DIAGRAMA DE CLASSES DE ANÁLISE)

> **Foco:** Consolidar visualmente os Cartões CRC acima em um diagrama UML do problema de negócio, sem detalhes prematuros de framework ou banco de dados.  
> **Localização da imagem:** `./img/modelo-dominio.png`  
> **Fonte editável (Mermaid):** [`./img/fontes/modelo-dominio.mmd`](./img/fontes/modelo-dominio.mmd)

![Modelo de Domínio - MVP](./img/modelo-dominio.png)

**Leitura das associações:**

| Associação | Multiplicidade | Significado |
|---|---|---|
| `ServicoAutenticacao` — `Usuario` | 1 — 0..* | O serviço gerencia todas as contas; pode ainda não haver nenhuma. |
| `ServicoAutenticacao` → `Sessao` | 1 — 0..* | O serviço abre e encerra as sessões. |
| `Sessao` → `Usuario` | 0..* — 1 | Toda sessão pertence a exatamente um usuário; um usuário pode ter várias sessões ao longo do tempo (ou nenhuma). |
| `Usuario` → `ListaDeTarefas` | 1 — 1 | Cada usuário possui uma única lista, base da privacidade exigida pelo RNF.6. |
| `ListaDeTarefas` ◆— `Tarefa` | 1 — 0..* | Composição: a lista pode estar vazia (HU-010, cenário 2) e toda tarefa pertence a exatamente uma lista. |
| `Tarefa` → `SituacaoTarefa` | 0..* — 1 | Toda tarefa está em exatamente uma situação. |

**Mapeamento CRC → UML:** o que cada classe *sabe* virou atributo (descrição e vencimento com multiplicidade `[0..1]`, por serem opcionais em HU-005 e HU-007). O que ela *faz* virou operação. Os colaboradores viraram associações.

> **Validação rápida:**
>
> - [x] Todas as classes e colaborações dos Cartões CRC aparecem no diagrama com os mesmos nomes?
> - [x] Não há classes desconectadas (órfãs)?
> - [x] Todas as associações possuem multiplicidade definida nas duas pontas?

---

## 3. DIAGRAMA DE SEQUÊNCIA (FLUXO CRÍTICO DO MVP)

> **Foco:** Demonstrar a troca de mensagens entre o ator, a interface e as classes do domínio no fluxo principal do sistema, testando na prática as colaborações do CRC.  
> **História modelada:** `HU-004` — Cadastrar uma tarefa com título (🔴 CRÍTICA)  
> **Localização da imagem:** `./img/seq-hu004.png`  
> **Fonte editável (Mermaid):** [`./img/fontes/seq-hu004.mmd`](./img/fontes/seq-hu004.mmd)

![Diagrama de Sequência - HU-004](./img/seq-hu004.png)

**Cenários do Gherkin cobertos (Etapa 2, HU-004):**

- **Cenário 1 (fluxo principal):** mensagens 1 a 11. Com o título válido, a tarefa é adicionada à lista do usuário autenticado.
- **Cenário 2 (exceção), bloco `alt`:** mensagens 12 a 14. Com o título vazio ou só com espaços, a tarefa é descartada, nada é salvo e a pessoa vê que o título é obrigatório.
- **Cenário 3:** a nota `situacao = PENDENTE` garante que a nova tarefa aparece como pendente na lista.

`:TelaNovaTarefa` é um objeto de fronteira (interface) que corresponde ao wireframe [FN-02](../02_refinamento/img/wireframe-fn-02-cadastro.png). Por isso não aparece no modelo de domínio.

> **Validação rápida:**
>
> - [x] Os nomes das classes e mensagens batem com os Cartões CRC e o Modelo de Domínio? `obterListaDoUsuario()`, `cadastrarTarefa()`, `validar()` e `adicionar()` são operações do diagrama de classes.
> - [x] O bloco `alt` (alternativo) reflete um cenário de exceção documentado no Gherkin da Etapa 2? Sim: HU-004, cenário 2.
> - [x] As interações respeitam os RNFs definidos na Etapa 1? **RNF.6:** a lista é obtida pela sessão, então só as tarefas da própria conta são alteradas. **RNF.4:** campo obrigatório validado com mensagem compreensível. **RNF.7:** a tarefa só é adicionada depois de validada, sem registros inconsistentes.

### 3.2 Segundo fluxo crítico

> **História modelada:** `HU-002` — Entrar com e-mail e senha cadastrados (🔴 CRÍTICA)  
> **Justificativa:** a HU-004 depende da HU-002 (backlog refinado). Sem autenticação não existe a `Sessao` que dá acesso à lista do usuário (RNF.6). Este fluxo valida as colaborações entre `ServicoAutenticacao`, `Usuario` e `Sessao`.  
> **Localização da imagem:** `./img/seq-hu002.png`  
> **Fonte editável (Mermaid):** [`./img/fontes/seq-hu002.mmd`](./img/fontes/seq-hu002.mmd)

![Diagrama de Sequência - HU-002](./img/seq-hu002.png)

**Cenários do Gherkin cobertos (Etapa 2, HU-002):**

- **Cenário 1 (fluxo principal):** mensagens 1 a 10. A conta é encontrada, a senha confere com o hash, a sessão é criada e a área de tarefas é aberta.
- **Cenário 2 (exceção), bloco `alt`:** mensagens 11 e 12. Se a conta não existe ou a senha está incorreta, o sistema responde com uma única mensagem genérica, sem revelar qual dado falhou.
- **Cenário 3 (campos vazios):** é tratado na própria `:TelaAcesso` (validação de campo obrigatório) antes de chamar o domínio, por isso não aparece no diagrama.

> **Validação rápida:**
>
> - [x] Os nomes das classes e mensagens batem com os Cartões CRC e o Modelo de Domínio? `autenticar()`, `buscarPorEmail()`, `verificarSenha()` e `obterListaDoUsuario()` estão no diagrama de classes.
> - [x] O bloco `alt` (alternativo) reflete um cenário de exceção documentado no Gherkin da Etapa 2? Sim: HU-002, cenário 2.
> - [x] As interações respeitam os RNFs definidos na Etapa 1? **RNF.5:** a senha é comparada com o hash, nunca com texto puro. **RNF.6:** a área aberta usa a lista da sessão criada. **Privacidade (`constitution.md`):** a mensagem de erro não expõe dados da conta.

---

## 4. Observações e decisões pendentes

- As classes de interface (`TelaNovaTarefa`, `TelaAcesso`) e a forma de persistência serão definidas no projeto (design), junto com a stack ainda pendente em [`plan.md`](../plan.md).
- A política exata de senha, os limites de tamanho dos campos e o formato das datas continuam pendentes, conforme registrado na Etapa 2. Eles afetam as operações `validarSenha()` e `validar()`.
- Os diagramas foram gerados a partir das fontes Mermaid em `./img/fontes/`. Para alterar um diagrama, edite o `.mmd` e gere a imagem novamente (por exemplo, com o Mermaid CLI: `mmdc -i arquivo.mmd -o arquivo.png`).

---

[⬅ Etapa 2 — Backlog Refinado](../02_refinamento/01_product_backlog_refinado.md) | [README do projeto](../../README.md)
