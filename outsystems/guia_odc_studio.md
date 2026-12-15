# Guia Prático ODC Studio (macOS) — Finalização do ManutLab (~10–15 min)

O Mentor Web já gerou o banco de dados, as 13 máquinas, as 9 Ordens de Serviço válidas e o Dashboard com gráficos, e o componente **QRForge** já foi instalado no seu ambiente ODC.
Como o editor web do ODC não permite editar lógica de Server Actions, fórmulas de KPI nem arrastar blocos do Forge para a tela, siga estes 6 passos curtos no **ODC Studio** para deixar 100% dos requisitos da rubrica funcionando ao vivo.

---

## Passo 0 — Abrir o ManutLab no ODC Studio
1. No ODC Portal (`https://personal-x34vut0r.outsystems.dev/`), clique em **Download ODC Studio** no topo (caso ainda não tenha instalado no Mac) e faça login com sua conta OutSystems.
2. Abra o aplicativo **ManutLab** no ODC Studio (ou clique em **Edit in Studio** dentro do App Editor).
3. **Atualizar dependências (resolve o erro do Web App Editor):**
   - Clique no ícone de tomada (**Manage Dependencies** / `Cmd+Shift+M`).
   - Clique em **Refresh All** (para atualizar o `OutSystemsCharts`).
   - Aproveite e marque na lista o componente **`QRForge`** (selecione o Web Block do QR Code dele) e clique em **Apply**.

---

## Passo 1 — Ajustar Arquitetura Canvas (Camada Foundation reutilizável)
> *Por que fazer isso?* Na Parte Teórica e no Vídeo Pitch você vai mostrar que seguiu a **Arquitetura Canvas** na prática.

1. Na tela inicial do ODC Studio, você pode criar uma **Library** chamada **`ManutLab_IS`** (ou deixar `QRForge` + `ManutLab_AI` como bibliotecas da camada Foundation consumidas pelo app `ManutLab`).
2. Se criar a Library **`ManutLab_IS`**:
   - Crie uma **Server Action pública** chamada **`AI_ClassifyMaintenance`** com:
     - **Inputs:** `Title` (`Text`), `Description` (`Text`)
     - **Outputs:** `CategoryLabel` (`Text`), `PriorityLabel` (`Text`), `DiagnosisSuggestion` (`Text`), `UsedFallback` (`Boolean`)
   - *(Se preferir fazer direto dentro do módulo `ManutLab` para ser mais rápido, crie uma pasta `Foundation_AI` em **Logic -> Server Actions** com a mesma action `AI_ClassifyMaintenance`, e destaque na arquitetura que a camada Foundation também é composta pelas Libraries `QRForge`, `OutSystemsUI` e `OutSystemsCharts`.)*

---

## Passo 2 — Lógica de `"Classificar com IA"` (com Fallback Seguro)
Dentro da Server Action **`AI_ClassifyMaintenance`**:

1. **Opção rápida e à prova de falhas (sem depender de API key externa expirar na correção):**
   - Você pode integrar o modelo **`TrialClaudeHaiku4_5`** (já provisionado no seu ODC Portal em *Integrate -> AI models*) usando um bloco **Call AI Model / Agent**, **OU** implementar a análise automática em uma sequência de **Assign** usando a expressão abaixo — e se usar o modelo de IA do ODC, coloque um **Exception Handler** apontando para este mesmo bloco como fallback!
2. Crie uma variável local `Texto` (`Text`) = `ToLower(Title + " " + Description)`.
3. Use blocos **If** + **Assign** na ordem abaixo:
   - **Condição 1 (Elétrico / Crítica):**
     `Index(Texto, "queimad") <> -1 or Index(Texto, "fumaç") <> -1 or Index(Texto, "curto") <> -1 or Index(Texto, "não liga") <> -1 or Index(Texto, "nao liga") <> -1 or Index(Texto, "estalo") <> -1 or Index(Texto, "nobreak") <> -1`
     -> `CategoryLabel = "Eletrico"` | `PriorityLabel = "Critica"` | `DiagnosisSuggestion = "Desligar imediatamente da tomada, isolar risco elétrico e testar fonte de alimentação antes de religar."`
   - **Condição 2 (Rede / Alta):**
     `Index(Texto, "rede") <> -1 or Index(Texto, "switch") <> -1 or Index(Texto, "wi-fi") <> -1 or Index(Texto, "wifi") <> -1 or Index(Texto, "internet") <> -1 or Index(Texto, "porta") <> -1`
     -> `CategoryLabel = "Rede"` | `PriorityLabel = "Alta"` | `DiagnosisSuggestion = "Conferir LEDs das portas, testar cabo de rede e validar endereço IP/gateway."`
   - **Condição 3 (Hardware / Alta):**
     `Index(Texto, "projetor") <> -1 or Index(Texto, "impressora") <> -1 or Index(Texto, "tela") <> -1 or Index(Texto, "hdmi") <> -1 or Index(Texto, "desligando") <> -1 or Index(Texto, "folha") <> -1`
     -> `CategoryLabel = "Hardware"` | `PriorityLabel = "Alta"` | `DiagnosisSuggestion = "Inspecionar cabos externos, ventilação, roletes e realizar teste físico em bancada."`
   - **Condição 4 (Software / Média):**
     `Index(Texto, "sistema") <> -1 or Index(Texto, "driver") <> -1 or Index(Texto, "lento") <> -1 or Index(Texto, "travando") <> -1 or Index(Texto, "erro") <> -1 or Index(Texto, "login") <> -1`
     -> `CategoryLabel = "Software"` | `PriorityLabel = "Media"` | `DiagnosisSuggestion = "Verificar espaço em disco, processos em segundo plano, drivers e logs do sistema."`
   - **Senão (Preventiva / Baixa):**
     -> `CategoryLabel = "Preventiva"` | `PriorityLabel = "Baixa"` | `DiagnosisSuggestion = "Executar checklist de limpeza física, inspeção visual e registro preventivo."`

4. Na tela **`DetalheOSEdit`**:
   - Coloque um botão **"Classificar com IA"** ao lado do campo `Description`.
   - Na Client Action dele (`OnClickClassificarIA`): chame `AI_ClassifyMaintenance`, associe os IDs correspondentes em `CategoryId` e `PriorityId` (consultando as Static Entities ou Aggregate), preencha `AIDiagnosisSuggestion` e marque `IsAIClassified = True`.
   - Mostre um alerta/tag discreta embaixo: `"Sugestão automática da IA — revise antes de salvar."`

---

## Passo 3 — Concluir as 5 Regras de Negócio em `DetalheOSEdit` e `DetalheOS`
1. **Bloqueio de OS duplicada (ao criar nova OS):**
   - Na ação **Save** (quando `ServiceOrderId = NullIdentifier()`): rode um Aggregate em `ServiceOrder` filtrando `ServiceOrder.EquipmentId = FormRecord.EquipmentId` e `ServiceOrder.OrderStatusId <> Entities.OrderStatus.Concluida`.
   - Se `Not GetOpenOrdersByEquipment.List.Empty`: exiba mensagem de erro `"Este equipamento já possui uma Ordem de Serviço em aberto."` e dê `End` sem salvar.
2. **Cálculo automático de SLA:**
   - Antes de gravar a nova OS, use um `Switch` na `PriorityId`:
     - `Critica` -> `AddHours(CurrDateTime(), 4)`
     - `Alta` -> `AddHours(CurrDateTime(), 12)`
     - `Media` -> `AddHours(CurrDateTime(), 24)`
     - `Baixa` -> `AddHours(CurrDateTime(), 72)`
3. **Atualização automática do status do Equipamento:**
   - Se a OS aberta for `Critica` ou `Alta`, busque o `Equipment` pelo `EquipmentId`, defina `EquipmentStatusId = Entities.EquipmentStatus.EmManutencao` e chame `UpdateEquipment`.
4. **Trava de conclusão sem laudo (`ResolutionNotes`):**
   - No botão/fluxo de concluir a OS (`OrderStatus = Concluida`), adicione um `If`: `Trim(ResolutionNotes) = ""`.
   - Se estiver vazio, mostre feedback de erro `"Informe as notas de resolução antes de concluir a OS."` e interrompa.
   - Se preenchido, salve `ClosedOn = CurrDateTime()`, mude o `EquipmentStatusId` de volta para `Entities.EquipmentStatus.Ativo` e salve.
5. **Histórico automático (`OrderHistory`):**
   - Ao criar a OS e sempre que o status mudar, crie um registro em `OrderHistory` (`ServiceOrderId`, `ActionDescription`, `ChangedBy = GetUserName()`, `ChangedOn = CurrDateTime()`).

---

## Passo 4 — Colocar o QR Code (Forge) e Histórico na Tela `Equipments`
1. Abra a tela **`Equipments`**.
2. Na área de detalhes do equipamento selecionado (lado direito do `MasterDetails`):
   - Arraste o bloco do **`QRForge`** para dentro de um container *"Etiqueta de Patrimônio (QR Code)"*.
   - Passe o valor do QR Code como:
     `"https://personal-x34vut0r-dev.outsystems.app/ManutLab/Equipments?AssetTag=" + SelectedEquipment.AssetTag`
   - Logo abaixo do QR Code, coloque uma **Table** ou **List** vinculada a um Aggregate `GetServiceOrdersByEquipment` filtrado por `ServiceOrder.EquipmentId = SelectedEquipmentId` para exibir o histórico de ordens do aparelho.

---

## Passo 5 — Limpeza Final da Interface (`Dashboard`, Menu e PT-BR)
1. **Menu (`Common -> Menu`):**
   - Remova os links `Tecnicos` e `Solicitantes` para deixar o menu limpo com 3 itens: **`Dashboard`**, **`Ordens de Serviço`**, **`Equipamentos`**.
2. **Tela `Dashboard`:**
   - Ajuste a expressão do 4º card (**Taxa de Conclusão %**) para:
     `If(TotalOrdersCount = 0, "0%", Round((ConcludedOrdersCount / TotalOrdersCount) * 100, 0) + "%")`
   - Adicione um botão primário **"Nova OS"** no cabeçalho do Dashboard apontando para `DetalheOSEdit` (`ServiceOrderId = NullIdentifier()`).
3. **Tradução rápida dos títulos visíveis:**
   - Renomeie títulos de tela e cabeçalhos principais que ainda estiverem em inglês (`Service Orders` -> `Ordens de Serviço`, `Service Order detail` -> `Detalhes da OS`, `Equipments` -> `Equipamentos`, `Add Service Order` -> `Nova OS`).
4. Clique em **1-Click Publish** (botão verde no topo do ODC Studio) e aguarde publicar!

---

Assim que publicar no ODC Studio, me avise aqui no chat que eu já testo a URL ao vivo, tiro os 5 prints reais em 1080p, gero a Parte Teórica + README no GitHub e sigo para o Vídeo Pitch com sua voz no AI33 Pro.
