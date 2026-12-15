# Aplicação Inteligente com Low-Code: ManutLab

**Instituição:** UniFECAF
**Disciplina:** Desenvolvimento de Aplicações Web Low Code
**Aluno:** Felipe Augusto Camargo Laosa
**RA:** 214521
**Ano:** 2026

---

## 1. Problema escolhido, público e solução proposta

Em laboratórios de informática, escolas e pequenas empresas, o controle de defeitos em equipamentos costuma acontecer de um jeito bem improvisado. Alguém percebe que um computador não liga ou que um projetor está desligando sozinho, manda mensagem no WhatsApp para o responsável de TI ou anota em uma planilha compartilhada. O problema é que, quando aumenta o movimento, essas mensagens se perdem na conversa, ninguém sabe se outra pessoa já pediu reparo para a mesma máquina e o técnico acaba atendendo por ordem de chegada em vez de olhar o que é mais urgente.

Para não cair na armadilha de fazer uma adaptação do projeto "Fale Conosco" das aulas (que é basicamente um formulário de contato com uma lista simples de mensagens), escolhi um cenário que exige vínculo real entre coisas diferentes: o **controle de manutenção de equipamentos**, que chamei de **ManutLab**.

O público-alvo são duas pessoas bem claras do dia a dia operacional: o **solicitante** (professor, coordenador ou colaborador que usa o equipamento e precisa abrir e acompanhar uma Ordem de Serviço) e o **técnico de manutenção** (que faz a triagem, acompanha prazos e fecha o atendimento). A solução proposta centraliza o cadastro de patrimônio (`Equipments`), as Ordens de Serviço (`ServiceOrders`), o histórico de alterações (`OrderHistories`) e um painel de indicadores (`Dashboard`) em uma aplicação web publicada no **OutSystems Developer Cloud (ODC)**.

---

## 2. Arquitetura da aplicação (Interface, Core e Foundation)

Como este é um projeto inicial no primeiro semestre e foi construído usando o **OutSystems ODC Personal Edition**, organizei a aplicação pensando nos princípios da **Arquitetura Canvas** em três camadas lógicas: Interface, Core e Foundation.

Na prática, o ODC organiza o código por meio de aplicações e bibliotecas (*Libraries*) publicadas em nuvem AWS. Mesmo o **ManutLab** tendo sido gerado inicialmente como uma aplicação unificada no stage *Development*, separei conceitualmente as responsabilidades dentro dessa estrutura:

- **Camada Interface:** reúne as telas reativas que o usuário final acessa no navegador. As principais são `Dashboard` (indicadores e gráficos), `Service Orders` (listagem com busca e filtros), `Detalhe OS` / `Detalhe OS Edit` (abertura, edição, stepper de status e aba de histórico) e `Equipments` (consulta e cadastro de equipamentos em formato *master-detail*), além das telas auxiliares `Tecnicos` e `Solicitantes`. Essa camada só cuida da exibição, filtros na tela e navegação.
- **Camada Core:** concentra a modelagem das entidades relacionais no banco, as *Static Entities* de domínio, os papéis de acesso (*Roles* `Admin`, `Tecnico` e `Solicitante`) e o fluxo de estados da Ordem de Serviço (`Aberta`, `Em Triagem`, `Em Atendimento`, `AguardandoPeca` e `Concluida`). É onde ficam as regras de validação e a consistência dos dados.
- **Camada Foundation:** agrupa o que é reutilizável e externo às regras do negócio. No ambiente ODC do ManutLab, essa camada aparece de forma concreta nas bibliotecas oficiais do **OutSystems Forge** consumidas pela aplicação (`OutSystems UI 3.1.0`, `OutSystems Charts 3.13.0`, `OutSystems Maps 2.5.0` e `BinaryData 1.3.0`), no componente `QRForge 0.1.0` instalado no ambiente para futura geração de etiquetas QR Code, nos serviços de sistema (`ChangePassword` e controle de usuário) e nos recursos de IA disponíveis no portal ODC.

Uma decisão importante que tomei durante o desenvolvimento foi manter as regras de IA e as integrações externas isoladas nessa camada de Foundation (documentadas na especificação `AI_ClassifyMaintenance`), para que a troca de um modelo de IA ou de um provedor REST não obrigue a mexer nas telas da camada Interface.

*(Figura 1: Diagrama da Arquitetura Canvas do ManutLab — `docs/diagramas/arquitetura_canvas.png`)*
*(Figura 2: Producers e bibliotecas do Forge consumidos no ODC Portal — `assets/prints/05-odc-producers-forge.png`)*

---

## 3. Modelagem das principais entidades e relacionamentos

Na hora de modelar o banco de dados no OutSystems, comecei pensando que bastava uma tabela só para os chamados. Mas logo percebi que, se o nome do equipamento ficasse só como texto solto na Ordem de Serviço, qualquer erro de digitação quebraria os relatórios e não daria para saber quais máquinas param mais. Por isso separei o modelo em três entidades principais e quatro *Static Entities*:

1. **`Equipment` (Equipamento):** guarda o código de patrimônio (`AssetTag`), nome, setor onde fica instalado, status operacional (`EquipmentStatusId`) e data de criação.
2. **`ServiceOrder` (Ordem de Serviço):** é o coração do sistema. Tem chave estrangeira para `Equipment`, nome do solicitante, título, descrição do defeito, categoria (`CategoryId`), prioridade (`PriorityId`), status (`OrderStatusId`), prazo de atendimento (`SLADeadline`), notas de resolução (`ResolutionNotes`), data de abertura/fechamento (`CreatedOn`, `ClosedOn`) e dois campos ligados à inteligência do processo: `AIDiagnosisSuggestion` e `IsAIClassified`.
3. **`OrderHistory` (Histórico da OS):** ligada de 1 para N com `ServiceOrder`, para registrar quem fez uma observação ou mudança e quando aconteceu (`ActionDescription`, `ChangedBy`, `ChangedOn`).
4. **Entidades auxiliares (`Tecnico` e `Solicitante`):** geradas no modelo para vincular código do técnico e registro do solicitante quando necessário.

Para evitar valores digitados errados nos formulários e facilitar os gráficos do painel, usei **Static Entities** para os domínios fixos:
- **`EquipmentStatus`:** `Ativo`, `EmManutencao` e `Inativo`.
- **`OrderStatus`:** `Aberta`, `Em Triagem`, `Em Atendimento`, `AguardandoPeca` e `Concluida`.
- **`Priority`:** `Critica`, `Alta`, `Media` e `Baixa`.
- **`Category`:** `Eletrico`, `Hardware`, `Software`, `Rede` e `Preventiva`.

*(Figura 3: Modelo de Dados Relacional / DER do ManutLab — `docs/diagramas/modelo_dados_der.png`)*

---

## 4. Principais regras de negócio e workflows

O fluxo principal da aplicação acompanha o ciclo real de uma manutenção, em vez de deixar qualquer usuário mudar status de qualquer jeito:

- **Máquina de estados (Workflow) na tela `Detalhe OS`:** uma ordem recém-aberta nasce em `Aberta` e exibe um *stepper* visual no topo da página. Conforme o estado atual, o sistema habilita apenas os botões de transição compatíveis com aquele momento. Por exemplo, estando em `Aberta`, aparece o botão `Iniciar Triagem`; quando passa para `Em Triagem`, os botões mudam automaticamente para `Aguardar Peça` e `Iniciar Atendimento`; quando avança para atendimento, libera `Concluir Ordem`. Testei essa transição ao vivo criando a ordem *"Projetor Sala 204 desligando por superaquecimento"* (`ServiceOrderId=14`) e clicando em `Iniciar Triagem`: tanto o status quanto o *stepper* avançaram na hora e os contadores do `Dashboard` atualizaram logo em seguida.
- **Validações de integridade no formulário:** ao testar a criação de novas ordens, o sistema barra campos obrigatórios vazios, valida tipos booleanos (`IsAIClassified`) e exige que `CreatedOn` corresponda à data/hora atual no momento da criação, evitando registros retroativos errados na fila de SLA.
- **Controle de acesso por papéis (`Roles`):** defini três perfis no ODC (`Admin`, `Tecnico` e `Solicitante`) com usuários de demonstração separados na tela de login para facilitar os testes sem precisar criar várias contas reais.
- **Limitação observada e ajuste planejado:** no estágio atual publicado pelo Mentor Web, alguns campos da tela de criação ainda dependem de preenchimento manual e o registro automático em `OrderHistory` a cada clique de transição (além da trava de OS duplicada e da fórmula percentual no card `Taxa de Conclusão %`) dependem de edição lógica no **ODC Studio desktop**, pois o editor web do ODC não expõe o fluxo interno de *Server Actions*. Documentei esses pontos com clareza para o próximo ciclo de publicação.

*(Figura 4: Detalhe da OS com stepper de workflow e diagnóstico — `assets/prints/03-detalhe-os-ia.png`)*

---

## 5. Como IA e automação foram incorporadas à solução

A inteligência do projeto aparece em duas frentes complementares dentro do ecossistema OutSystems ODC:

1. **Estrutura de triagem assistida na aplicação:** a entidade `ServiceOrder` foi desenhada com os campos `AIDiagnosisSuggestion`, `IsAIClassified` e `SLADeadline`, permitindo registrar diagnósticos iniciais sugeridos automaticamente (por exemplo, orientando checar mau contato, ventoinha obstruída ou fonte de alimentação antes de o técnico ir até a sala) e destacar nas listagens quais ordens passaram por triagem assistida. No painel inicial (`Dashboard`), a automação de indicadores consolida em tempo real quatro cards de acompanhamento e dois gráficos do **OutSystems Charts** (distribuição por Categoria e por Status), atualizados automaticamente a cada nova OS salva.
2. **Aceleração com OutSystems Mentor e modelos de IA no ODC Portal:** usei o **OutSystems Mentor** a partir de uma especificação estruturada para gerar o blueprint inicial de entidades, telas e workflow. Além disso, o ambiente ODC já está com os modelos `TrialClaudeHaiku4_5` e `TrialAmazonNovaPro` provisionados no portal (`AI models`), e deixei documentado em `outsystems/ai_integration_spec.md` o contrato JSON para chamada REST com **fallback determinístico por palavras-chave** (por exemplo, identificando termos como *"cheiro de queimado"* ou *"não liga"* como `Elétrico` + `Crítica`). Como a ligação direta do botão de tela até a *Server Action* do modelo de IA exige o ODC Studio desktop (que não pôde ser executado no ambiente atual), deixei a especificação técnica e o fluxo de contingência prontos para acoplamento na camada Foundation.

*(Figura 5: Dashboard com KPIs e gráficos OutSystems Charts — `assets/prints/01-dashboard.png`)*

---

## 6. Decisões relacionadas à acessibilidade, dados e uso responsável da tecnologia

Mesmo sendo um projeto de faculdade, tentei pensar em cuidados básicos que fazem diferença no uso real:

- **Acessibilidade na interface:** usei os padrões do **OutSystems UI**, que já entregam navegação por teclado, bom contraste entre texto escuro e fundo claro e estrutura responsiva para telas menores. Além disso, em todas as listas e detalhes de OS, prioridade e status nunca dependem só da cor da etiqueta (`verde`, `roxo`, `cinza`); cada *badge* exibe também o texto explícito (`Aberta`, `Em Triagem`, `Critica`, `Hardware`), ajudando quem tem daltonismo ou usa leitor de tela.
- **Dados e privacidade (LGPD):** apliquei o princípio de minimização de dados. Para abrir um chamado de equipamento, o sistema só pede o nome de quem solicitou (`RequesterName`), sem coletar CPF, telefone pessoal, endereço ou e-mail sensível na tabela de OS. O acesso ao app também separa os perfis (`Tecnico`, `Solicitante`, `Admin`) para que nem todo mundo tenha acesso de administração.
- **Uso responsável da IA:** na parte de diagnóstico e classificação inteligente, a decisão foi tratar a IA sempre como apoio, nunca como decisão final automática. O campo `IsAIClassified` deixa transparente quando houve sugestão automatizada, e o técnico pode editar manualmente categoria, prioridade e diagnóstico antes ou depois de salvar, evitando que um erro de classificação deixe um problema elétrico perigoso com prioridade baixa.
- **Sustentabilidade digital:** para evitar consumo desnecessário de processamento e banda, as listas usam paginação e filtros com *Aggregates* (`Statuses`, `Priorities`, `Categories` e busca por texto), trazendo só o recorte necessário. Reaproveitar bibliotecas prontas do **OutSystems Forge** em vez de escrever gráficos e componentes visuais do zero também reduz código redundante, e o desenho da ação de IA prevê chamada sob demanda (apenas quando acionada na triagem) com fallback local leve caso a API externa falhe.
