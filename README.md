# ManutLab — Controle de Manutenção de Equipamentos (OutSystems ODC)

Projeto desenvolvido por **Felipe Augusto Camargo Laosa** (RA `214521`) para a disciplina **Desenvolvimento de Aplicações Web Low Code** (UniFECAF).

---

## Problema escolhido

Em laboratórios, escolas e pequenas empresas, problemas em equipamentos (notebooks, projetores, impressoras, switches, aparelhos de ar-condicionado) quase sempre são avisados por mensagens no WhatsApp ou anotados em planilhas soltas. Isso faz com que chamados se percam, não exista vínculo claro com o patrimônio físico e o técnico perca tempo tentando descobrir o que é mais urgente.

O **ManutLab** centraliza o cadastro de equipamentos, o ciclo completo das Ordens de Serviço (OS), o histórico de observações e um painel visual com indicadores para tomada de decisão — fugindo totalmente do modelo simples de formulário de contato do projeto de referência *"Fale Conosco"*.

---

## Funcionalidades principais

- **Dashboard gerencial:** 4 cards de indicadores (`OS Abertas`, `OS Críticas`, `Equipamentos em Manutenção` e acompanhamento de conclusão) e 2 gráficos interativos com **OutSystems Charts** (*Ordens de Serviço por Categoria* em colunas e *Ordens de Serviço por Status* em rosca).
- **Gestão de Ordens de Serviço (`Service Orders`):** listagem paginada com busca por texto e filtros combinados por Status, Prioridade e Categoria, exibindo badges visuais de prioridade, prazo de SLA e marcação de triagem por IA.
- **Detalhe da OS e Workflow (`Detalhe OS`):** stepper visual com transições controladas de status (`Aberta` -> `Em Triagem` -> `Em Atendimento` / `AguardandoPeca` -> `Concluida`), campo de diagnóstico sugerido (`AIDiagnosisSuggestion`) e aba de histórico (`OrderHistory`).
- **Cadastro de Equipamentos (`Equipments`):** tela em layout *master-detail* com código de patrimônio (`AssetTag`), setor, status operacional (`Ativo`, `EmManutencao`, `Inativo`) e abas de filtro rápido.
- **Perfis de acesso (`Roles`):** separação entre `Admin`, `Tecnico` e `Solicitante`, com botões de acesso rápido na tela de login para facilitar testes.

---

## Arquitetura (Arquitetura Canvas)

O projeto foi organizado logicamente seguindo os princípios da **Arquitetura Canvas** em 3 camadas:

![Arquitetura Canvas - ManutLab](docs/diagramas/arquitetura_canvas.png)

- **Interface:** telas reativas (`Dashboard`, `Service Orders`, `Detalhe OS`, `Detalhe OS Edit`, `Equipments` e cadastros auxiliares `Tecnicos` / `Solicitantes`), responsáveis apenas por exibição, filtros e navegação.
- **Core:** modelo de dados relacional (`Equipment`, `ServiceOrder`, `OrderHistory`, `Tecnico`, `Solicitante`), 4 *Static Entities* (`EquipmentStatus`, `OrderStatus`, `Priority`, `Category`), controle de papéis e máquina de estados da OS.
- **Foundation:** bibliotecas do **OutSystems Forge** consumidas pela aplicação (`OutSystems UI 3.1.0`, `OutSystems Charts 3.13.0`, `OutSystems Maps 2.5.0`, `BinaryData 1.3.0`), `QRForge 0.1.0` instalado no ambiente ODC, serviços de autenticação (`(System)`) e camada de modelos de IA (`AI models`).

### Modelagem de Dados

![Modelo de Dados DER - ManutLab](docs/diagramas/modelo_dados_der.png)

---

## Tecnologias e componentes utilizados

- **OutSystems Developer Cloud (ODC Personal Edition)** — ambiente cloud-native publicado no stage *Development*.
- **OutSystems Mentor** — geração assistida por IA da estrutura inicial de dados, telas e workflow.
- **OutSystems Forge:**
  - `OutSystems UI` (`3.1.0`) — tema responsivo, cards, badges, tabs e stepper de workflow.
  - `OutSystems Charts` (`3.13.0`) — gráficos de colunas e rosca do Dashboard.
  - `OutSystems Maps` (`2.5.0`) e `BinaryData` (`1.3.0`).
  - `QRForge` (`0.1.0`) — instalado no ambiente ODC para geração de etiquetas QR Code de patrimônio (próximo passo de acoplamento visual via ODC Studio desktop).
- **IA no ODC Portal:** modelos `TrialClaudeHaiku4_5` e `TrialAmazonNovaPro` provisionados no ambiente + especificação de integração REST com fallback determinístico por palavras-chave em [`outsystems/ai_integration_spec.md`](outsystems/ai_integration_spec.md).

---

## Recurso de IA e automação

- **Geração e estruturação:** a base da aplicação foi gerada via **OutSystems Mentor** e refinada no Web App Editor.
- **Triagem assistida na modelagem:** a entidade `ServiceOrder` possui os atributos `AIDiagnosisSuggestion`, `IsAIClassified` e `SLADeadline`, exibindo na tela de detalhes a sugestão técnica inicial e a indicação transparente de classificação assistida para revisão humana do técnico.
- **Automação de fluxo e indicadores:** cada nova OS salva atualiza automaticamente os contadores e gráficos do Dashboard, e os botões de ação no cabeçalho de `Detalhe OS` avançam o *stepper* conforme o estado atual (`Iniciar Triagem`, `Aguardar Peça`, `Iniciar Atendimento`, `Concluir Ordem`).
- **Especificação pronta para extensão REST:** o contrato completo para chamada ao Gemini/OpenAI/Claude com contingência por palavras-chave está documentado em [`outsystems/ai_integration_spec.md`](outsystems/ai_integration_spec.md) e [`outsystems/guia_odc_studio.md`](outsystems/guia_odc_studio.md) para conexão direta no ODC Studio desktop.

---

## Prints da aplicação funcionando

### 1. Dashboard (4 KPIs + 2 gráficos OutSystems Charts)
![Dashboard ManutLab](assets/prints/01-dashboard.png)

### 2. Listagem e filtros de Ordens de Serviço
![Ordens de Serviço ManutLab](assets/prints/02-ordens-servico.png)

### 3. Detalhe da OS, Workflow Stepper e Sugestão de Diagnóstico IA
![Detalhe OS e Workflow](assets/prints/03-detalhe-os-ia.png)

### 4. Gestão de Equipamentos (Master-Detail)
![Equipamentos ManutLab](assets/prints/04-equipamentos.png)

### 5. OutSystems ODC Portal — Producers e Bibliotecas do Forge
![Producers Forge no ODC Portal](assets/prints/05-odc-producers-forge.png)

### 6. Modelos de IA provisionados no ODC Portal
![Modelos de IA no ODC Portal](assets/prints/06-odc-ai-models.png)

---

## Como acessar e testar a solução

- **Link da aplicação publicada (OutSystems ODC):** https://personal-x34vut0r-dev.outsystems.app/ManutLab/
- **Documentação Teórica completa:** [`docs/parte-teorica.pdf`](docs/parte-teorica.pdf) (e fonte em [`docs/parte-teorica.md`](docs/parte-teorica.md))
- **Vídeo Pitch (3m06s, acesso público por link no Google Drive):** https://drive.google.com/file/d/19VcsN3ucDFFVjFHwQoiHJxJPjYpZ9QXA/view?usp=drivesdk

### Passo a passo para testar no navegador
1. Acesse https://personal-x34vut0r-dev.outsystems.app/ManutLab/.
2. Na tela de login, clique em um dos perfis de demonstração disponíveis com 1 clique (recomendado: **Jerry Harris — Tecnico**, ou **Matthew Shelton — Admin**).
3. No **Dashboard**, confira os 4 indicadores e os dois gráficos de Categoria e Status.
4. Vá em **Service Orders** e teste os filtros de **Priorities** (ex.: `Critica`) ou **Statuses** e a busca por texto.
5. Clique em **Add Service Order** para abrir uma nova OS:
   - Preencha *Title*, *Requester Name*, selecione o *Equipment*, *Category*, *Priority* e *Order Status* (`Aberta`);
   - Marque a caixa **Is AI Classified** e informe a data/hora atual em **Created On** (o app valida que a data de criação seja atual);
   - Clique em **Save** e confira o incremento no Dashboard.
6. Abra a OS recém-criada na lista, clique em **Iniciar Triagem** no topo da tela e veja o *stepper* avançar para `Em Triagem` liberando os botões **Aguardar Peça** e **Iniciar Atendimento**.
7. Visite **Equipments** para navegar entre os equipamentos cadastrados por status (`Ativo`, `EmManutencao`, `Inativo`).
