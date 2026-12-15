# Blueprint OutSystems ODC (Mentor Web) — ManutLab

Cole ou adapte esta especificação ao gerar o aplicativo **ManutLab** no OutSystems ODC Mentor Web e ao revisar os módulos na **Arquitetura Canvas**.

## Visão Geral do App
- **Nome:** ManutLab
- **Objetivo:** Aplicação web para controle de manutenção de equipamentos (notebooks, projetores, impressoras, ar-condicionados, rede) em laboratórios e escritórios, substituindo planilhas e pedidos soltos por WhatsApp.
- **Perfis (Roles):**
  - `Solicitante`: abre ordens de serviço, consulta equipamentos e acompanha o andamento das solicitações.
  - `Tecnico`: tem acesso completo ao painel gerencial, triagem com IA, avanço de workflow, conclusão de OS e cadastro de equipamentos.

## Estrutura na Arquitetura Canvas (3 Camadas)
1. **Foundation (`ManutLab_IS` — Library / Integrações):**
   - Ação pública `AI_ClassifyMaintenance(Title, Description)` que consome uma API REST externa (Gemini/OpenAI) e possui fallback determinístico por palavras-chave para classificar `Category`, `Priority` e gerar `AIDiagnosisSuggestion`.
   - Componente do OutSystems Forge para geração de **QR Code** nas etiquetas de patrimônio.
   - Padrões visuais do **OutSystems UI** e **OutSystems Charts**.
2. **Core (`ManutLab_CS` — Dados e Regras de Negócio):**
   - **Static Entities:**
     - `EquipmentStatus`: `Ativo` (`IsOperational = True`), `Em Manutenção` (`IsOperational = False`), `Inativo` (`IsOperational = False`).
     - `OrderStatus`: `Aberta` (1), `Em Triagem` (2), `Em Atendimento` (3), `Aguardando Peça` (4), `Concluída` (5).
     - `Priority`: `Crítica` (4h), `Alta` (12h), `Média` (24h), `Baixa` (72h).
     - `Category`: `Elétrico`, `Hardware`, `Software`, `Rede`, `Preventiva`.
   - **Entities:**
     - `Equipment`: `Id`, `AssetTag` (Text 20, único), `Name` (Text 120), `Sector` (Text 80), `EquipmentStatusId` (FK), `CreatedOn` (DateTime).
     - `ServiceOrder`: `Id`, `EquipmentId` (FK), `RequesterName` (Text 100), `Title` (Text 120), `Description` (Text 1000), `CategoryId` (FK), `PriorityId` (FK), `OrderStatusId` (FK), `AIDiagnosisSuggestion` (Text 500), `IsAIClassified` (Boolean), `SLADeadline` (DateTime), `ResolutionNotes` (Text 1000), `CreatedOn` (DateTime), `ClosedOn` (DateTime).
     - `OrderHistory`: `Id`, `ServiceOrderId` (FK), `ActionDescription` (Text 300), `ChangedBy` (Text 100), `ChangedOn` (DateTime).
   - **Server Actions / Regras de Negócio:**
     - `CreateServiceOrder`: verifica se o equipamento já tem OS com status diferente de `Concluída`; se tiver, bloqueia e retorna mensagem amigável evitando duplicidade. Calcula `SLADeadline` somando as horas da prioridade escolhida. Se prioridade for `Alta` ou `Crítica`, atualiza o `EquipmentStatus` para `Em Manutenção`. Cria primeiro registro em `OrderHistory`.
     - `ChangeOrderStatus`: impede mudar para `Concluída` se `ResolutionNotes` estiver vazio. Ao concluir, grava `ClosedOn = CurrDateTime()` e retorna o equipamento para `Ativo` se não houver outra OS aberta. Sempre grava um registro em `OrderHistory`.
3. **Interface (`ManutLab_UI` — Telas):**
   - **`Dashboard`**:
     - 4 cards de KPI no topo: *OS Abertas*, *OS Críticas*, *Equipamentos em Manutenção*, *Taxa de Conclusão (%)*.
     - 2 gráficos (`OutSystems Charts`): *Ordens de Serviço por Categoria* (Colunas/Barras) e *Ordens de Serviço por Status* (Rosca/Donut).
     - Tabela resumida com as últimas OS urgentes e botão *"Abrir Nova OS"*.
   - **`OrdensDeServico`**:
     - Lista paginada usando Aggregate com joins em `Equipment`, `Category`, `Priority` e `OrderStatus`.
     - Barra de filtros por texto (título ou patrimônio), `OrderStatus` e `Priority`.
     - Badges visuais de prioridade (sempre com cor + texto legível para acessibilidade) e indicação de prazo SLA.
   - **`DetalheOS`**:
     - Modo criação e modo edição/acompanhamento.
     - Seleção de Equipamento, Solicitante, Título e Descrição do defeito.
     - Botão **"Classificar com IA"** que chama `AI_ClassifyMaintenance`, preenche `Category`, `Priority` e `AIDiagnosisSuggestion`, marca `IsAIClassified = True` e exibe a tag *"Sugerido automaticamente (revise antes de salvar)"*.
     - Seção de Workflow com botões de avanço de status, campo obrigatório `ResolutionNotes` para concluir e timeline com os registros de `OrderHistory`.
   - **`Equipamentos`**:
     - Lista de equipamentos cadastrados + modal/painel de criação e edição.
     - Ao selecionar um equipamento, exibe sua ficha técnica, histórico de OS do ativo e o **QR Code (componente do OutSystems Forge)** apontando para a URL daquele equipamento / abertura rápida de OS.

## Prompt Condensado para Colar no Mentor Web (ODC Portal)
> Create an application called "ManutLab" for IT and laboratory equipment maintenance management.
> Roles: Technician (full access to dashboard, triage, workflow updates, equipment CRUD) and Requester (can create service orders, view equipment, and track orders).
> Data model:
> - Equipment (Id, AssetTag, Name, Sector, EquipmentStatusId, CreatedOn)
> - ServiceOrder (Id, EquipmentId, RequesterName, Title, Description, CategoryId, PriorityId, OrderStatusId, AIDiagnosisSuggestion, IsAIClassified, SLADeadline, ResolutionNotes, CreatedOn, ClosedOn)
> - OrderHistory (Id, ServiceOrderId, ActionDescription, ChangedBy, ChangedOn)
> Static entities: EquipmentStatus (Ativo, Em Manutenção, Inativo), OrderStatus (Aberta, Em Triagem, Em Atendimento, Aguardando Peça, Concluída), Priority (Crítica, Alta, Média, Baixa), Category (Elétrico, Hardware, Software, Rede, Preventiva).
> Screens:
> 1. Dashboard: 4 KPI cards (Open Orders, Critical Orders, Equipment Under Maintenance, Completion Rate %), a bar chart of Orders by Category, a donut chart of Orders by Status, and a quick button to create a new Service Order.
> 2. OrdensDeServico: searchable and filterable list of service orders (filter by Status, Priority, and search text) with SLA deadline badge and AI badge.
> 3. DetalheOS: create/edit service order with an "Analyze with AI" action that classifies Category, Priority, and suggests an initial diagnostic checklist from Title and Description, plus status workflow controls and an OrderHistory audit list. Enforce validation: block creating a new order if the selected equipment already has an open order; set equipment status to "Em Manutenção" when a High or Critical order is opened; require ResolutionNotes before marking as "Concluída" and set equipment back to "Ativo"; log every status change in OrderHistory.
> 4. Equipamentos: equipment CRUD list and detail drawer/section showing equipment status, past orders, and a QR Code for the asset tag URL.
