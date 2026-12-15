# Especificação da Integração de IA e Fallback — ManutLab

A ação `AI_ClassifyMaintenance` fica isolada na camada **Foundation (`ManutLab_IS`)**, recebendo `Title` e `Description` e devolvendo:
- `CategoryLabel` (`Elétrico` | `Hardware` | `Software` | `Rede` | `Preventiva`)
- `PriorityLabel` (`Crítica` | `Alta` | `Média` | `Baixa`)
- `DiagnosisSuggestion` (texto curto de até 280 caracteres com os primeiros passos de verificação)
- `UsedFallback` (Boolean indicando se usou a regra local de contingência)

---

## 1. Contrato REST Principal (Gemini API — Free Tier ou OpenAI)

### Opção A: Google Gemini (`generativelanguage.googleapis.com`)
- **Método:** `POST`
- **Endpoint:** `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key={APIKey}`
- **Headers:** `Content-Type: application/json`
- **Request Body:**
```json
{
  "contents": [
    {
      "parts": [
        {
          "text": "Classifique este chamado de manutenção de equipamento. Responda APENAS em JSON válido com os campos category (Elétrico, Hardware, Software, Rede ou Preventiva), priority (Crítica, Alta, Média ou Baixa) e diagnosis (checklist curto de até 220 caracteres em português). Título: {Title}. Descrição: {Description}."
        }
      ]
    }
  ],
  "generationConfig": {
    "responseMimeType": "application/json",
    "temperature": 0.2
  }
}
```

### Opção B: OpenAI (`api.openai.com/v1/chat/completions`)
- **Método:** `POST`
- **Headers:** `Authorization: Bearer {APIKey}`, `Content-Type: application/json`
- **Request Body:**
```json
{
  "model": "gpt-4o-mini",
  "response_format": { "type": "json_object" },
  "temperature": 0.2,
  "messages": [
    {
      "role": "system",
      "content": "Classifique chamados de manutenção. Retorne JSON com category (Elétrico|Hardware|Software|Rede|Preventiva), priority (Crítica|Alta|Média|Baixa) e diagnosis (texto curto em pt-BR)."
    },
    {
      "role": "user",
      "content": "Título: {Title}\nDescrição: {Description}"
    }
  ]
}
```

---

## 2. Regra de Contingência (Fallback Determinístico no OutSystems)

Para evitar que o app falhe durante a correção caso a chave de API expire, falte internet no ambiente ou atinja limite de cota, um bloco `Exception Handler` na Server Action `AI_ClassifyMaintenance` aciona a classificação automática local por palavras-chave (`Index(ToLower(Title + " " + Description), ...)`):

1. **Risco Elétrico / Crítico:**
   - Palavras-chave: `queimado`, `fumaça`, `cheiro`, `curto`, `faísca`, `estalo`, `choque`, `não liga`, `nobreak apitando`
   - Resultado: `Category = "Elétrico"`, `Priority = "Crítica"`, `DiagnosisSuggestion = "Desligar imediatamente da tomada, isolar risco elétrico e medir fonte de alimentação antes de religar."`
2. **Rede / Conectividade:**
   - Palavras-chave: `rede`, `internet`, `wi-fi`, `wifi`, `switch`, `cabo`, `ip`, `sem sinal`, `porta`
   - Resultado: `Category = "Rede"`, `Priority = "Alta"` (se mencionar `switch` ou `todos` -> `Crítica`), `DiagnosisSuggestion = "Conferir LEDs das portas, testar patch cord e validar endereço IP/gateway no equipamento."`
3. **Hardware / Superaquecimento:**
   - Palavras-chave: `tela`, `projetor`, `desligando`, `impressora`, `atola`, `folha`, `barulho`, `hdmi`, `teclado`, `bateria`
   - Resultado: `Category = "Hardware"`, `Priority = "Alta"` (ou `Média` para periféricos), `DiagnosisSuggestion = "Inspecionar cabos externos, limpar ventilação/roletes e testar componente em bancada."`
4. **Software / Sistema:**
   - Palavras-chave: `sistema`, `driver`, `lento`, `travando`, `erro`, `windows`, `login`, `atualização`, `planilha`
   - Resultado: `Category = "Software"`, `Priority = "Média"`, `DiagnosisSuggestion = "Verificar espaço em disco, processos em segundo plano, drivers instalados e logs de erro do sistema."`
5. **Preventiva / Padrão:**
   - Palavras-chave: `limpeza`, `preventiva`, `revisão`, `filtro`, `inspeção`
   - Resultado: `Category = "Preventiva"`, `Priority = "Baixa"`, `DiagnosisSuggestion = "Executar checklist de limpeza física, verificação térmica e registro de estado geral."`

## 3. Supervisão Humana (Uso Responsável)
- A IA **nunca** salva ou fecha uma Ordem de Serviço sozinha.
- Os campos preenchidos exibem a etiqueta **"Sugerido automaticamente — revise antes de salvar"** e ficam 100% editáveis pelo técnico ou solicitante.
