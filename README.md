# BPMN-02 — Wizard de Inscrição Online (9 Etapas)

> Fluxo detalhado da jornada do candidato no wizard de inscrição, desde o acesso ao sistema até a emissão do protocolo. Inclui todas as validações condicionais e pontos de decisão.

## Atores

|Lane|Ator|Responsabilidade|
|-|-|-|
|**Candidato**|Pessoa física|Preencher formulário em 9 etapas|
|**Sistema**|Plataforma web AGEHAB|Validar dados, persistir rascunho, gerar protocolo|

## Diagrama BPMN — Fluxo Principal

```mermaid
flowchart TD
    START(\\\\\\\[🟢 Candidato acessa o sistema])

    subgraph PRE\\\\\\\["Pré-inscrição"]
        CPF\\\\\\\["TELA-CPF\\\\\\\\nInformar CPF"]
        VAL\\\\\\\_CPF{"CPF válido?\\\\\\\\n(dígito verificador)"}
        CPF\\\\\\\_DUP{"CPF já possui\\\\\\\\ninscrição?"}
        RETOMAR\\\\\\\["Exibir opção:\\\\\\\\nRetomar inscrição existente\\\\\\\\n(protocolo exibido)"]
    end

    subgraph WIZARD\\\\\\\["Wizard — 9 Etapas"]
        E1\\\\\\\["ETAPA 1\\\\\\\\n📍 Selecionar Município"]
        E2\\\\\\\["ETAPA 2\\\\\\\\n📋 Selecionar Edital"]
        E2\\\\\\\_VAL{"Edital aberto\\\\\\\\npara município?"}
        E2\\\\\\\_NONE\\\\\\\["⚠️ 'Não há editais abertos\\\\\\\\npara este município'"]
        E3\\\\\\\["ETAPA 3\\\\\\\\n📜 Termo de Aceite\\\\\\\\n(leitura obrigatória)"]
        E3\\\\\\\_CHK{"Candidato aceitou\\\\\\\\nos termos?"}
        E4\\\\\\\["ETAPA 4\\\\\\\\n🏠 Selecionar Empreendimento"]
        E5\\\\\\\["ETAPA 5\\\\\\\\n👤 Dados do Candidato\\\\\\\\n(33 campos, 4 seções)"]
        E5\\\\\\\_MSVD{"Declarou situação\\\\\\\\nde violência\\\\\\\\ndoméstica?"}
        E5\\\\\\\_ISENCAO\\\\\\\["Aplicar isenções MSVD:\\\\\\\\n• Vínculo municipal\\\\\\\\n• CadÚnico\\\\\\\\n• Residência\\\\\\\\n• Domicílio eleitoral"]
        E5\\\\\\\_CADUNI{"Possui CadÚnico?"}
        E5\\\\\\\_NIS\\\\\\\["Exibir campo NIS\\\\\\\\n(obrigatório)"]
        E6\\\\\\\["ETAPA 6\\\\\\\\n💑 Dados do Cônjuge/Companheiro"]
        E6\\\\\\\_TEM{"Possui cônjuge\\\\\\\\nou companheiro?"}
        E6\\\\\\\_SKIP\\\\\\\["Pular etapa 6"]
        E7\\\\\\\["ETAPA 7\\\\\\\\n👶 Dependentes"]
        E7\\\\\\\_ADD{"Adicionar\\\\\\\\ndependente?"}
        E7\\\\\\\_FORM\\\\\\\["Preencher:\\\\\\\\nNome, Data Nasc.,\\\\\\\\nParentesco"]
        E8\\\\\\\["ETAPA 8\\\\\\\\n🏘️ Outras Informações\\\\\\\\n(endereço, condição habitacional)"]
        E8\\\\\\\_COAB{"Situação de\\\\\\\\ncoabitação?"}
        E8\\\\\\\_DECL\\\\\\\["Exibir campo:\\\\\\\\nDeclaração de coabitação"]
        E9\\\\\\\["ETAPA 9\\\\\\\\n🎯 Grupos de Sorteio"]
        E9\\\\\\\_GERAL\\\\\\\["✅ GERAL — pré-selecionado\\\\\\\\n(obrigatório, desabilitado)"]
        E9\\\\\\\_IDOSO{"Marcou IDOSO?"}
        E9\\\\\\\_IDOSO\\\\\\\_VAL{"Candidato tem\\\\\\\\n60+ anos?"}
        E9\\\\\\\_IDOSO\\\\\\\_WARN\\\\\\\["⚠️ Aviso: necessário\\\\\\\\ncomprovar idade na Fase 4"]
        E9\\\\\\\_IDOSO\\\\\\\_ERR\\\\\\\["❌ Erro: idade incompatível\\\\\\\\ncom grupo IDOSO"]
        E9\\\\\\\_PCD{"Marcou PCD?"}
        E9\\\\\\\_PCD\\\\\\\_WARN\\\\\\\["⚠️ Aviso: necessário\\\\\\\\nlaudo médico com CID\\\\\\\\nna Fase 4"]
        E9\\\\\\\_MSVD\\\\\\\_CHK{"Marcou MSVD?"}
        E9\\\\\\\_MSVD\\\\\\\_VAL{"Etapa 5 declarou\\\\\\\\nviolência doméstica?"}
        E9\\\\\\\_MSVD\\\\\\\_WARN\\\\\\\["⚠️ Aviso: documentação\\\\\\\\nconfidencial exigida\\\\\\\\n(Lei 21.525/2022)"]
        E9\\\\\\\_MSVD\\\\\\\_ERR\\\\\\\["❌ Erro: MSVD requer\\\\\\\\ndeclaração na Etapa 5"]
    end

    subgraph REVISAO\\\\\\\["Revisão e Submissão"]
        REV\\\\\\\["TELA-REVISÃO\\\\\\\\n📝 Resumo de todas as etapas"]
        REV\\\\\\\_OK{"Dados corretos?"}
        REV\\\\\\\_EDIT\\\\\\\["Voltar à etapa\\\\\\\\nque deseja corrigir"]
        SUBMIT\\\\\\\["Submeter inscrição"]
        FREEZE\\\\\\\["🔒 Congelar inscrição\\\\\\\\n(status: SUBMETIDA)\\\\\\\\nGrupos imutáveis\\\\\\\\n(RN-COTA-004)"]
        PROTOCOLO\\\\\\\["📄 Gerar número\\\\\\\\nde protocolo"]
    end

    FIM(\\\\\\\[🔴 Inscrição concluída\\\\\\\\nProtocolo emitido])

    %% Fluxo pré-inscrição
    START --> CPF
    CPF --> VAL\\\\\\\_CPF
    VAL\\\\\\\_CPF -->|"❌ Inválido"| CPF
    VAL\\\\\\\_CPF -->|"✅ Válido"| CPF\\\\\\\_DUP
    CPF\\\\\\\_DUP -->|"Sim"| RETOMAR
    CPF\\\\\\\_DUP -->|"Não"| E1
    RETOMAR -->|"Retomar"| E1

    %% Wizard
    E1 --> E2
    E2 --> E2\\\\\\\_VAL
    E2\\\\\\\_VAL -->|"Não"| E2\\\\\\\_NONE
    E2\\\\\\\_NONE --> E1
    E2\\\\\\\_VAL -->|"Sim"| E3
    E3 --> E3\\\\\\\_CHK
    E3\\\\\\\_CHK -->|"Não aceitou"| E3
    E3\\\\\\\_CHK -->|"Aceitou"| E4
    E4 --> E5

    %% Etapa 5 — Validações condicionais
    E5 --> E5\\\\\\\_MSVD
    E5\\\\\\\_MSVD -->|"Sim"| E5\\\\\\\_ISENCAO
    E5\\\\\\\_ISENCAO --> E5\\\\\\\_CADUNI
    E5\\\\\\\_MSVD -->|"Não"| E5\\\\\\\_CADUNI
    E5\\\\\\\_CADUNI -->|"Sim"| E5\\\\\\\_NIS
    E5\\\\\\\_NIS --> E6\\\\\\\_TEM
    E5\\\\\\\_CADUNI -->|"Não"| E6\\\\\\\_TEM

    %% Etapa 6 — Cônjuge
    E6\\\\\\\_TEM -->|"Sim"| E6
    E6\\\\\\\_TEM -->|"Não"| E7
    E6 --> E7

    %% Etapa 7 — Dependentes (loop)
    E7 --> E7\\\\\\\_ADD
    E7\\\\\\\_ADD -->|"Sim"| E7\\\\\\\_FORM
    E7\\\\\\\_FORM --> E7\\\\\\\_ADD
    E7\\\\\\\_ADD -->|"Não / Concluído"| E8

    %% Etapa 8 — Outras informações
    E8 --> E8\\\\\\\_COAB
    E8\\\\\\\_COAB -->|"Sim"| E8\\\\\\\_DECL
    E8\\\\\\\_DECL --> E9
    E8\\\\\\\_COAB -->|"Não"| E9

    %% Etapa 9 — Grupos de sorteio
    E9 --> E9\\\\\\\_GERAL
    E9\\\\\\\_GERAL --> E9\\\\\\\_IDOSO
    E9\\\\\\\_IDOSO -->|"Sim"| E9\\\\\\\_IDOSO\\\\\\\_VAL
    E9\\\\\\\_IDOSO\\\\\\\_VAL -->|"✅ 60+"| E9\\\\\\\_IDOSO\\\\\\\_WARN
    E9\\\\\\\_IDOSO\\\\\\\_VAL -->|"❌ < 60"| E9\\\\\\\_IDOSO\\\\\\\_ERR
    E9\\\\\\\_IDOSO\\\\\\\_ERR --> E9\\\\\\\_PCD
    E9\\\\\\\_IDOSO\\\\\\\_WARN --> E9\\\\\\\_PCD
    E9\\\\\\\_IDOSO -->|"Não"| E9\\\\\\\_PCD
    E9\\\\\\\_PCD -->|"Sim"| E9\\\\\\\_PCD\\\\\\\_WARN
    E9\\\\\\\_PCD\\\\\\\_WARN --> E9\\\\\\\_MSVD\\\\\\\_CHK
    E9\\\\\\\_PCD -->|"Não"| E9\\\\\\\_MSVD\\\\\\\_CHK
    E9\\\\\\\_MSVD\\\\\\\_CHK -->|"Sim"| E9\\\\\\\_MSVD\\\\\\\_VAL
    E9\\\\\\\_MSVD\\\\\\\_VAL -->|"✅ Declarou"| E9\\\\\\\_MSVD\\\\\\\_WARN
    E9\\\\\\\_MSVD\\\\\\\_VAL -->|"❌ Não declarou"| E9\\\\\\\_MSVD\\\\\\\_ERR
    E9\\\\\\\_MSVD\\\\\\\_ERR --> REV
    E9\\\\\\\_MSVD\\\\\\\_WARN --> REV
    E9\\\\\\\_MSVD\\\\\\\_CHK -->|"Não"| REV

    %% Revisão e submissão
    REV --> REV\\\\\\\_OK
    REV\\\\\\\_OK -->|"❌ Corrigir"| REV\\\\\\\_EDIT
    REV\\\\\\\_EDIT --> E1
    REV\\\\\\\_OK -->|"✅ Confirmar"| SUBMIT
    SUBMIT --> FREEZE
    FREEZE --> PROTOCOLO
    PROTOCOLO --> FIM
```

## Descrição Detalhada por Etapa

### Pré-inscrição — Tela CPF

|Atributo|Valor|
|-|-|
|**Objetivo**|Identificar o candidato e verificar inscrição existente|
|**Validação**|Algoritmo de dígito verificador do CPF|
|**Comportamento CPF duplicado**|Exibe protocolo existente e oferece opção de retomar inscrição em andamento (status RASCUNHO)|
|**Referência**|Edital 037/2025, item 4.1|

### Etapa 1 — Selecionar Município

|Atributo|Valor|
|-|-|
|**Tipo de campo**|Dropdown com municípios ativos|
|**Filtro**|Apenas municípios com editais vigentes|
|**Regra**|RN-CAND-007 — candidato deve residir no município selecionado|

### Etapa 2 — Selecionar Edital

|Atributo|Valor|
|-|-|
|**Tipo de campo**|Dropdown filtrado pelo município da Etapa 1|
|**Validação**|Somente editais com período de inscrição aberto (data atual entre abertura e encerramento)|
|**Fluxo alternativo**|Se não há editais abertos → mensagem de aviso → retorna à Etapa 1|
|**Referência**|Edital 037/2025, item 4.2|

### Etapa 3 — Termo de Aceite

|Atributo|Valor|
|-|-|
|**Conteúdo**|Texto integral do termo de participação (somente leitura)|
|**Obrigatoriedade**|Checkbox "Li e aceito os termos" — bloqueante|
|**Comportamento**|Botão "Avançar" desabilitado até checkbox marcado|
|**Referência**|Edital 037/2025, item 4.3|

### Etapa 4 — Selecionar Empreendimento

|Atributo|Valor|
|-|-|
|**Conteúdo**|Lista de empreendimentos disponíveis no edital selecionado|
|**Informações exibidas**|Nome, localização, total de UH, vagas por grupo|
|**Referência**|Edital 037/2025, item 2 (Itaguaru: 29 UH)|

### Etapa 5 — Dados do Candidato (33 campos)

|Seção|Campos principais|Lógica condicional|
|-|-|-|
|**Dados pessoais**|Nome, CPF, data nascimento, e-mail, telefone|Idade calculada automaticamente|
|**Nacionalidade**|Naturalidade, nacionalidade|—|
|**Vínculo municipal**|Ano de chegada, ano título eleitor|**Se MSVD:** campos de vínculo não obrigatórios (RN-MSVD-001)|
|**Situações especiais**|MSVD (Sim/Não), PCD familiar, CadÚnico|**Se CadÚnico = Sim:** exibir NIS obrigatório (RN-CAND-006)|

**Regras aplicadas nesta etapa:**

* RN-CAND-004 — Idade mínima 18 anos (validação pela data de nascimento)
* RN-CAND-006 — CadÚnico ativo + NIS quando aplicável
* RN-MSVD-001 — Isenção de 4 critérios para MSVD
* RN-MSVD-002 — Autodeclaração de violência doméstica

### Etapa 6 — Dados do Cônjuge/Companheiro

|Atributo|Valor|
|-|-|
|**Condição de exibição**|Somente se estado civil indica cônjuge/companheiro|
|**Campos**|Espelha dados pessoais do candidato (nome, CPF, data nasc.)|
|**Regras**|RN-CONJ-001 (renda compõe cálculo), RN-CONJ-003 (vedação benefício anterior)|
|**Pendências**|DP-001 (campo "possui imóvel?"), DP-003 (composição mínima)|

### Etapa 7 — Dependentes

|Atributo|Valor|
|-|-|
|**Tipo**|Lista dinâmica (adicionar/remover)|
|**Campos por dependente**|Nome completo, data de nascimento, grau de parentesco|
|**Validação**|RN-CAND-009 — mínimo 2 membros com 1 menor de 18 para GERAL|
|**Exceção**|IDOSO, PCD, MSVD: 1 membro suficiente (RN-COTA-006)|

### Etapa 8 — Outras Informações

|Atributo|Valor|
|-|-|
|**Campos**|Endereço completo, condição habitacional (alugado, próprio, cedido, coabitação, abrigo)|
|**Condicional**|Se coabitação → exibir campo de declaração descrevendo a situação (RN-DOC-003)|
|**Regra**|RN-CAND-002 — propriedade de imóvel torna inelegível|

### Etapa 9 — Seleção de Grupos de Sorteio

|Grupo|Comportamento|Validação cruzada|
|-|-|-|
|**GERAL**|Pré-selecionado, desabilitado (sempre obrigatório)|—|
|**IDOSO**|Checkbox opcional|Idade ≥ 60 anos (calculada da Etapa 5)|
|**PCD**|Checkbox opcional|Membro familiar com deficiência (declarado Etapas 5/6/7)|
|**MSVD**|Checkbox opcional|Declaração MSVD = Sim na Etapa 5|

**Regras aplicadas:**

* RN-COTA-001 — Catálogo dos 4 grupos
* RN-COTA-002 — Multi-seleção (N:N) — checkboxes, não radio buttons
* RN-COTA-003 — Avisos sobre documentação comprobatória na Fase 4
* RN-COTA-004 — Imutabilidade dos grupos após submissão

### Tela de Revisão

|Atributo|Valor|
|-|-|
|**Conteúdo**|Resumo consolidado de todas as 9 etapas em formato somente leitura|
|**Ação "Corrigir"**|Permite navegar de volta a qualquer etapa|
|**Ação "Submeter"**|Transição RASCUNHO → SUBMETIDA (irreversível — RN-COTA-004)|
|**Saída**|Número de protocolo gerado e exibido ao candidato|

## Transições de Estado da Inscrição

```mermaid
stateDiagram-v2
    \\\\\\\[\\\\\\\*] --> RASCUNHO : CPF validado
    RASCUNHO --> RASCUNHO : Salvar progresso\\\\\\\\n(qualquer etapa)
    RASCUNHO --> SUBMETIDA : Confirmar na\\\\\\\\nTela de Revisão
    SUBMETIDA --> SORTEADA : Sorteio público
    SUBMETIDA --> NAO\\\\\\\_SORTEADA : Não sorteado
    SORTEADA --> EM\\\\\\\_ANALISE : Início Fase 3
    EM\\\\\\\_ANALISE --> APROVADA : Parecer favorável\\\\\\\\n(social + doc + jurídico)
    EM\\\\\\\_ANALISE --> ELIMINADA : Parecer desfavorável
    APROVADA --> BENEFICIARIA : Homologação
    NAO\\\\\\\_SORTEADA --> CADASTRO\\\\\\\_RESERVA : Cadastro reserva
    CADASTRO\\\\\\\_RESERVA --> EM\\\\\\\_ANALISE : Convocação por\\\\\\\\ndesistência/eliminação

    note right of SUBMETIDA
        Grupos de sorteio
        congelados (RN-COTA-004)
    end note

    note right of ELIMINADA
        Vaga pode retornar
        ao cadastro reserva
        (pendente DP-004)
    end note
```

## Regras de Negócio por Etapa

|Etapa|Regras|Status|
|-|-|-|
|Pré (CPF)|Validação CPF, detecção duplicidade|✅|
|1 — Município|RN-CAND-007|✅|
|2 — Edital|Período de inscrição|✅|
|3 — Termo|Aceite obrigatório|✅|
|4 — Empreendimento|RN-COTA-005 (vagas por grupo)|✅|
|5 — Candidato|RN-CAND-004, 006; RN-MSVD-001, 002|✅|
|6 — Cônjuge|RN-CONJ-001, 003|⚠️ DP-001, DP-003|
|7 — Dependentes|RN-CAND-009, RN-COTA-006|⚠️ DP-003|
|8 — Outras Info|RN-CAND-002, RN-DOC-003|✅|
|9 — Grupos|RN-COTA-001 a 004|⚠️ DP-005, DP-006|
|Revisão|RN-COTA-004 (imutabilidade)|✅|



