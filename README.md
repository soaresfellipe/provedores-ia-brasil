# Provedores de IA do Brasil 🇧🇷

Lista curada de provedores de **modelos próprios** e **APIs de inferência de Inteligência Artificial** no Brasil, com foco em português brasileiro, conformidade com a LGPD, faturamento local e soberania de dados.

> **Escopo:** apenas provedores de modelos (proprietários ou open-weights brasileiros) e APIs de inferência gerenciada no país. Ferramentas de aplicação final, consultorias e plataformas sem oferta de modelo/API ficam fora desta lista.

## Navegação

- [Tabela Comparativa](#tabela-comparativa)
- [Preços de Referência das APIs](#preços-de-referência-das-apis-por-1m-de-tokens)
- [APIs Gerenciadas de Modelos](#apis-gerenciadas-de-modelos-llms-e-inferência)
- [Modelos Brasileiros Open-Weights](#modelos-brasileiros-open-weights-self-hosted)
- [Modelos de Decisão](#modelos-de-decisão-decision-models)
- [Agregadores e Gateways de API no Brasil](#agregadores-e-gateways-de-api-no-brasil)
- [Como Contribuir](#como-contribuir)

## Tabela Comparativa

| Provedor | Categoria | Modelos / APIs | Compatível OpenAI | Inferência no Brasil |
| --- | --- | --- | :---: | :---: |
| [Maritaca AI](https://www.maritaca.ai/) | LLM (API gerenciada) | S5, S5-nano, Sabiá-4, Sabiazinho-4 | ✓ | ✓ (`-br-sp`) |
| [Magalu Cloud (MGC AI Hub)](https://magalu.cloud/) | Inferência / MaaS | Qwen, DeepSeek, GLM, Gemma, Sabiazinho | ✓ | ✓ |
| [WideLabs](https://widelabs.com.br/) | LLM, Voz e Visão | Amazônia IA (Golia), Guara (STT), Harpia (Visão/Docs) | — | ✓ |
| [SoberanIA](https://soberania.ai/) | LLM (Setor Público) | Ecossistema SoberanIA (texto e áudio) | — | ✓ |
| [Semantix](https://semantix.ai/) | LLM especializado | Lloro (SQL e dados em português) | — | ✓ |
| [Callisto (Fobos)](https://callistolabs.com.br/fobos) | LLM (em desenvolvimento / acesso antecipado) | Fobos / Fobos Air (MoE 15,6B, 8,6B ativos) | — | — |
| [Tucano (`TucanoBR`)](https://huggingface.co/TucanoBR) | LLM Open-Weights | Tucano / Tucano 2 (0.5B a ~4B) | Via vLLM/SGLang | Self-hosted |
| [Bode (`recogna-nlp`)](https://huggingface.co/recogna-nlp) | LLM Open-Weights | Família Bode (Llama ajustado para PT-BR) | Via vLLM/SGLang | Self-hosted |
| [TeenyTinyLlama](https://huggingface.co/nicholasKluge) | LLM Open-Weights | Modelos compactos (~460M) pré-treinados em PT-BR | Via vLLM/SGLang | Self-hosted |
| [Cabrita](https://arxiv.org/abs/2308.11878) | LLM Open-Weights | OpenLLaMA adaptado com tokenizer PT-BR | Via vLLM/SGLang | Self-hosted |
| [BRaia (`BRaia-Startup`)](https://huggingface.co/BRaia-Startup) | LLM Open-Weights | BRaia 4B v9 e 12B v9 (atendimento em PT-BR, ferramentas/MCP) | Via Ollama/llama.cpp/MLX | Self-hosted |
| [Supersonic Labs](https://supersoniclabs.ai/) | Modelo de Decisão | Família Julia (Julia 1, Julia 1.5, Julia 2) | — (Decision API / local) | Local / Open-weights |
| [Martelo-1](https://huggingface.co/fabriciocarraro/Martelo-1) | Modelo de Decisão | Martelo-1 (~4,2B, base `maritaca-ai/S5-nano`) | — (Decisions API / local) | Self-hosted |

---

## Preços de Referência das APIs (por 1M de tokens)

Valores em **Reais (R$)** verificados em **dezembro/2026**. Consulte sempre a documentação oficial do provedor antes de estimar produção.

### Maritaca AI

| Modelo | Entrada (1M) | Saída (1M) | Entrada em Cache (1M) | Observações |
| --- | ---: | ---: | ---: | --- |
| **S5** | R$ 0,50 | R$ 2,50 | R$ 0,05 | Modelo principal (contexto de 1M tokens, raciocínio ajustável) |
| **S5-br-sp** | R$ 0,65 | R$ 3,25 | — | Inferência 100% em São Paulo (+30% sobre o S5 padrão) |
| **S5-nano** | R$ 0,10 | R$ 0,60 | R$ 0,01 | Versão compacta (open-weights) para alto volume |
| **Sabiá-4** | R$ 5,00 | R$ 20,00 | R$ 1,25 | Geração anterior, uso geral |
| **Sabiá-4 Thinking** | R$ 5,00 | R$ 40,00 | R$ 1,25 | Geração anterior, raciocínio avançado |
| **Sabiazinho-4** | R$ 1,00 | R$ 4,00 | R$ 0,25 | Geração anterior, compacto |

- **Descontos adicionais:** *Prompt caching* automático (90% na família S5, 75% na família Sabiá-4), 30% fora de pico (22h–6h BRT) e 50% em *Batch API* / *Flex Tier*.

### Magalu Cloud (MGC AI Hub)

| Modelo (exemplos do catálogo) | Entrada (1M) | Saída (1M) | Observações |
| --- | ---: | ---: | --- |
| **Qwen 3 Embedding 8B** | R$ 0,05 | — | Embeddings / RAG |
| **Qwen 3.5 9B** | R$ 0,41 | R$ 0,67 | Modelo compacto |
| **Qwen 3.6 35B-A3B (MoE)** | a partir de R$ 0,46 | — | Mixture of Experts |
| **Qwen 3 8B** | R$ 0,51 | R$ 0,62 | Uso geral |
| **DeepSeek-V4.1-Flash** | a partir de R$ 1,19 | — | Fora de pico (cache de entrada ~R$ 0,12) |

- **Observação:** o catálogo completo e atualizado (incluindo *Sabiazinho*, *GLM*, *Gemma* e modelos de áudio como *Whisper Large V3* cobrado por segundo) fica disponível no console da Magalu Cloud. Alguns modelos possuem tarifas diferentes em horário de pico e fora de pico.

### Demais provedores comerciais
- **WideLabs (Amazônia IA, Guara, Harpia):** sob consulta (contratos corporativos e setor público).
- **SoberanIA:** sob consulta (órgãos públicos).
- **Semantix (Lloro):** sob consulta (corporativo).

---

## APIs Gerenciadas de Modelos (LLMs e Inferência)

### [Maritaca AI](https://www.maritaca.ai/)
Empresa brasileira sediada em Campinas (SP), referência em LLMs treinados e alinhados para o português brasileiro e o contexto cultural e jurídico do país.
- **Modelos:** Família **S5** (*S5*, *S5-br-sp*, *S5-nano*) e geração anterior **Sabiá-4** (*Sabiá-4*, *Sabiá-4 Thinking*, *Sabiazinho-4*).
- **Integração:** API compatível com o SDK da OpenAI (basta apontar `base_url` e chave).
- **Diferenciais:** Opções com inferência 100% em São Paulo (`-br-sp`), janelas de contexto de até 1M tokens, busca na web acoplada e alto desempenho em benchmarks locais (OAB, ENEM).

### [Magalu Cloud — MGC AI Hub](https://magalu.cloud/)
Plataforma *Model as a Service* (MaaS) da nuvem brasileira do Magazine Luiza, focada em inferência gerenciada com faturamento em reais (BRL) e soberania de dados.
- **Modelos:** Catálogo multi-modelo incluindo **Qwen**, **DeepSeek**, **GLM**, **Gemma** e **Sabiazinho** (Maritaca AI).
- **Integração:** API compatível com o padrão OpenAI (`https://api.inferencia.llm.mglu.io/v1`).
- **Diferenciais:** Cobrança em BRL, política de retenção zero de dados de requisições e menor latência local.

### [WideLabs (Amazônia IA)](https://widelabs.com.br/)
Startup brasileira sediada em Porto Alegre com foco em IA generativa corporativa e governamental treinada para a língua, cultura e legislação brasileira.
- **Modelos / APIs:**
  - **Amazônia IA / Golia:** modelo de linguagem corporativo.
  - **Guara:** API de transcrição de áudio (*Speech-to-Text*) calibrada para sotaques e regionalismos brasileiros.
  - **Harpia:** API de visão computacional voltada a gráficos, raciocínio visual e documentos estruturados.
- **Diferenciais:** Infraestrutura em data centers no Brasil com foco em segurança corporativa e setor público.

### [SoberanIA](https://soberania.ai/)
Ecossistema de modelos de linguagem voltado à gestão pública e órgãos governamentais brasileiros.
- **Modelos / APIs:** LLM nacional com raciocínio em português e transcrição de áudio, calibrado com datasets licenciados da administração pública (incluindo documentos do SEI).
- **Diferenciais:** Foco em processos administrativos, conformidade legal e soberania digital no setor público.

### [Semantix — Lloro](https://semantix.ai/)
Modelo de linguagem desenvolvido pela brasileira Semantix para tarefas analíticas e de dados em português.
- **Foco:** Geração de consultas SQL e análise integrada a bancos de dados corporativos.

### [Callisto — Fobos](https://callistolabs.com.br/fobos)
Laboratório brasileiro de inteligência artificial que desenvolve o Fobos, modelo de linguagem próprio focado em português do Brasil.
- **Modelos:** **Fobos**, em pós-treinamento (apresentado em novembro de 2026); a geração **Fobos Air** é um MoE de 15,6B parâmetros (8,6B ativos por token), com cinco especialistas (geral, código frontend, código backend, código em geral e português e cultura) e tokenizer próprio focado em PT-BR.
- **Acesso:** ainda não disponível publicamente; chega primeiro em acesso antecipado no chat do Callisto e via API, sem data pública nem preços divulgados.
- **Diferenciais:** treinado no Brasil com dados e avaliações focados em português do Brasil; o laboratório publica artigos com etapas de treino e benchmarks (ex.: 74% no MMLU sem raciocínio no Modelo Inicial 1, denso de 3,6B).

---

## Modelos Brasileiros Open-Weights (Self-Hosted)

Modelos treinados ou ajustados por pesquisadores e grupos brasileiros, disponíveis para hospedagem própria via servidores compatíveis com OpenAI (como **vLLM**, **SGLang** ou **Ollama**).

- **[Tucano (`TucanoBR`)](https://huggingface.co/TucanoBR)** — Família de modelos nativamente pré-treinados em português (*GigaVerbo*), de 0.5B a ~4B parâmetros, sob licença **Apache 2.0**.
- **[Bode (`recogna-nlp`)](https://huggingface.co/recogna-nlp)** — Família de LLMs ajustados para seguir instruções em português pelo grupo Recogna (Unesp).
- **[TeenyTinyLlama (`nicholasKluge`)](https://huggingface.co/nicholasKluge)** — Modelos compactos (~460M parâmetros) pré-treinados em português para pesquisa e ambientes de baixo recurso.
- **[Cabrita](https://arxiv.org/abs/2308.11878)** — Pioneiro no ajuste de modelos abertos para português com adaptação de *tokenizer*.
- **[BRaia (`BRaia-Startup`)](https://huggingface.co/BRaia-Startup)** — Modelos abertos (4B e 12B, Apache 2.0) de atendimento ao cliente em português brasileiro, com chamada de ferramentas/MCP; treinados para não inventar preço, prazo ou estoque. Rodam localmente via Ollama, llama.cpp (GGUF) e MLX.

---

## Modelos de Decisão (Decision Models)

Modelos especializados em **tomada de decisão estruturada** (classificação, roteamento, guardrails, múltipla escolha, sim/não e pontuação), retornando probabilidades calibradas em vez de gerar texto livre.

### [Supersonic Labs](https://supersoniclabs.ai/)
Laboratório brasileiro focado em modelos compactos de decisão.
- **Modelos:**
  - **Julia 1:** 144,3M parâmetros (~550 MB), baseado em `mmBERT-small`, sob licença **Apache 2.0** (roda em CPU comum ou navegador via WebGPU).
  - **Julia 1.5:** decisões textuais compactas.
  - **Julia 2 (e versões Flash/Nano):** suporte multimodal (texto, imagem e áudio).
- **Uso típico:** roteamento de fluxos, classificação, pontuação ordenada e decisões booleanas com baixa latência.

### [Martelo-1 (`fabriciocarraro/Martelo-1`)](https://huggingface.co/fabriciocarraro/Martelo-1)
Modelo brasileiro de código aberto para decisões em português do Brasil, desenvolvido por Fabrício Carraro a partir do `maritaca-ai/S5-nano`.
- **Especificações:** ~4,2B parâmetros, compatível com o padrão *Decisions API* (perguntas tipadas de múltipla escolha, predicado sim/não e escala de score, com probabilidade calibrada e flag `decided`).
- **Uso típico:** triagem, filtragem em RAG, roteamento e guardrails de agentes em PT-BR.

---

## Agregadores e Gateways de API no Brasil

Plataformas brasileiras que não treinam modelos nem hospedam inferência própria no país, mas oferecem **API unificada**, **recarga/faturamento em reais (R$)** e roteamento para provedores globais.

| Plataforma | Provedores Roteados | Compatível OpenAI / Anthropic | Inferência no Brasil | Faturamento |
| --- | --- | :---: | :---: | --- |
| [quebragalho.dev](https://www.quebragalho.dev/) | OpenAI, Anthropic, DeepSeek, Qwen, Kimi, Zhipu (GLM), Grok (~30 modelos) | ✓ | — | Créditos em R$ (a partir de R$ 25) |
| [NotHoly](https://notholy.com/) | Kimi, GLM, DeepSeek e Qwen (versões abliterated) | ✓ | — | Créditos em USD; pagamento no Brasil em R$ via Pix, cartão ou cripto |

### [quebragalho.dev](https://www.quebragalho.dev/)
Agregador brasileiro de APIs de IA voltado para desenvolvedores, com compra em volume e repasse de desconto sobre os preços oficiais (sem assinatura fixa).
- **Modelos:** catálogo com cerca de 30 modelos de terceiros (OpenAI, Anthropic, DeepSeek, Qwen, Kimi, GLM, Grok), com preços em dólar convertidos no saldo pré-pago.
- **Integração:** chave única compatível com os padrões OpenAI e Anthropic.
- **Observação:** não possui modelos próprios nem inferência em solo brasileiro; atua como gateway/revendedor com pagamento local.

### [NotHoly](https://notholy.com/)
Gateway brasileiro operado pela Mcad Digital Soluções Ltda (CNPJ 59.611.478/0001-09, Palhoça, SC), focado em versões *abliterated* de modelos abertos de terceiros.
- **Modelos:** versões abliterated de Kimi K3.1 Pro, GLM 5.3 e 5.3 Flash, DeepSeek V4.1 Flash 1214 e Qwen4 35B, comercializadas com nomes próprios (Wraith, Specter, Pulse Flash, Vector Flash 1214 e Shade).
- **Integração:** API compatível com os padrões OpenAI e Anthropic, além de chat, CLI, extensão de VS Code e servidores MCP.
- **Pagamento e infraestrutura:** créditos pré-pagos em USD, com pagamento no Brasil em reais (Pix, cartão ou cripto, recarga mínima de US$ 5); não treina modelos próprios nem hospeda inferência no país, encaminhando as requisições a parceiros de data center no exterior com retenção zero declarada.

---

## Como Contribuir

Encontrou um provedor brasileiro de modelos ou API de inferência que não está na lista, ou algum dado/preço mudou? Abra uma issue ou envie um Pull Request seguindo o [guia de contribuição](CONTRIBUTING.md).
