# Roteiro do Vídeo Pitch — ManutLab (Meta: 3m15s / Limite do trabalho: 4m00s)

> **Voz no AI33 Pro:** `Felipe (eu)`
> **Ritmo:** Fala calma e natural de estudante apresentando projeto na faculdade (~135–145 palavras/min).
> **Total:** ~435 palavras (~3m10s a 3m25s), garantindo margem segura abaixo do limite de 4 minutos.

---

### Bloco 1 — Abertura, Problema e Proposta (~0:00 a 0:35 | ~85 palavras)
**Visual na tela:** Capa simples do projeto (*ManutLab — Controle de Manutenção de Equipamentos*) entrando direto no Dashboard do app ao vivo.

**Texto exato para gerar no AI33 Pro (`seg01.mp3`):**
> Oi pessoal, tudo bem? Eu sou o Felipe, e hoje vou apresentar o ManutLab, uma aplicação web que desenvolvi em OutSystems ODC pro trabalho da disciplina. A ideia surgiu de um problema bem comum em laboratórios e pequenas empresas: quando um computador, projetor ou impressora dá defeito, o pessoal manda mensagem no WhatsApp ou anota numa planilha solta. Aí o pedido se perde, ninguém sabe o que já foi aberto e o técnico não consegue priorizar direito. O ManutLab resolve isso centralizando equipamentos, ordens de serviço e indicadores num lugar só.

---

### Bloco 2 — Aplicação Funcionando: Dashboard, Filtros e Equipamentos (~0:35 a 1:25 | ~110 palavras)
**Visual na tela:** `01-dashboard.png` (KPIs + 2 gráficos `OutSystems Charts`) → `02-ordens-servico.png` → filtro aplicado em `Critica` (`service_orders_critica.png`) → `04-equipamentos.png`.

**Texto exato para gerar no AI33 Pro (`seg02.mp3`):**
> Aqui na tela inicial temos o Dashboard. Em cima ficam quatro indicadores rápidos: ordens abertas, ordens críticas, equipamentos em manutenção e o acompanhamento de conclusão. Logo abaixo, usei o OutSystems Charts pra mostrar os gráficos de ordens por categoria e por status. Na aba Service Orders, o usuário pode pesquisar pelo nome e filtrar por status, prioridade ou categoria — aqui, por exemplo, filtrei só pelas ordens críticas. E na tela de Equipments, cada máquina fica cadastrada com código de patrimônio, setor e status operacional, evitando digitar nome de equipamento solto e sem padrão na hora de abrir chamado.

---

### Bloco 3 — Fluxo ao Vivo, Workflow e Apoio de IA (~1:25 a 2:20 | ~120 palavras)
**Visual na tela:** `new_os_filled.png` (nova OS preenchida) → `detalhe_os_new_before.png` (`Aberta` com botão `Iniciar Triagem`) → `detalhe_os_new_after.png` (`Em Triagem` no stepper) → `03-detalhe-os-ia.png` (`AI Diagnosis Suggestion` + `Is AI Classified` + `SLA Deadline`) → `detalhe_os_4_hist.png` (aba `Histórico`).

**Texto exato para gerar no AI33 Pro (`seg03.mp3`):**
> Testando o fluxo na prática, quando eu preencho uma nova ordem de serviço — como esse caso de um projetor superaquecendo na Sala 204 — e salvo, o sistema já grava no banco e atualiza os gráficos do Dashboard na hora. Entrando nos detalhes da ordem, o workflow guia o técnico passo a passo num stepper visual: estando aberta, ele libera o botão Iniciar Triagem; clicando nele, o status muda para Em Triagem e já habilita Aguardar Peça ou Iniciar Atendimento. Além disso, a tabela traz campos prontos para diagnóstico sugerido por IA, flag de transparência indicando classificação automática e histórico de observações técnicas.

---

### Bloco 4 — Arquitetura Canvas, Forge e Recursos de IA no ODC (~2:20 a 2:55 | ~75 palavras)
**Visual na tela:** `arquitetura_canvas.png` → `modelo_dados_der.png` → `05-odc-producers-forge.png` → `06-odc-ai-models.png`.

**Texto exato para gerar no AI33 Pro (`seg04.mp3`):**
> Na parte de arquitetura, estruturei tudo pensando na Arquitetura Canvas em três camadas. Na Interface ficam as telas reativas que acabei de mostrar. No Core ficam as entidades principais Equipment, ServiceOrder e OrderHistory, as static entities e os perfis de acesso. E na Foundation ficam as bibliotecas do OutSystems Forge — como OutSystems UI, Charts, Maps e o QRForge instalado no ambiente — junto dos modelos de IA já provisionados no portal ODC e da especificação com fallback seguro.

---

### Bloco 5 — Diferencial e Encerramento (~2:55 a 3:20 | ~50 palavras)
**Visual na tela:** Retorno rápido ao `01-dashboard.png` atualizado → slide final limpo com link do app publicado e repositório no GitHub.

**Texto exato para gerar no AI33 Pro (`seg05.mp3`):**
> O maior valor do ManutLab é tirar a manutenção do improviso das mensagens soltas e dar visibilidade clara de prazos, prioridades e histórico dos equipamentos, com base pronta pra evoluir ainda mais dentro do OutSystems. O link do app e o README completo com instruções estão no GitHub. Muito obrigado!
