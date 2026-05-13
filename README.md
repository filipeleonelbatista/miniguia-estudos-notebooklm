# Miniguia de Estudos: IA Local em PC Simples

## Contexto e Objetivos

**Tema escolhido:** Rodando Inteligência Artificial Localmente em Computadores Simples para Tarefas Simples

**Objetivos de estudo:**
1. Entender quais modelos de IA podem rodar em hardware modesto (sem GPU dedicada)
2. Aprender a configurar e utilizar ferramentas de IA local (Ollama, LM Studio, etc.)
3. Identificar casos de uso práticos para tarefas do dia a dia (resumo de textos, tradução, organização de notas)
4. Explorar alternativas de baixo custo para não depender de APIs de nuvem
5. Documentar o passo a passo para reproducibility

---

## Curadoria de Fontes

### Fontes Selecionadas (5 fontes)

| # | Fonte | Tipo | Link |
|---|-------|------|------|
| 1 | Ollama - Get Started | Documentação Oficial | https://github.com/ollama/ollama |
| 2 | LM Studio - Local AI Playground | Documentação | https://lmstudio.ai/ |
| 3 | GGUF Models - Hugging Face | Repositório de Modelos | https://huggingface.co/models?sort=trending&search=gguf |
| 4 | llama.cpp Documentation | Wiki/Docs | https://github.com/ggerganov/llama.cpp/wiki |
| 5 | LocalAI - Self-Hosted AI | Documentação | https://localai.io/ |

---

## Engenharia de Prompts e "Cicatrizes"

### Testes Realizados

#### Prompt 1: Definição de Escopo
**Prompt:**
```
Quais modelos de IA podem rodar em um computador com 8GB de RAM sem GPU dedicada?
```

**Resposta Obtida:**
- Llama 3.2 1B (quantizado 4-bit): ~2GB RAM
- Phi 3 Mini: ~2.5GB RAM
- Mistral 7B (Q4): ~4.5GB RAM
- Gemma 2B: ~1.5GB RAM

**Dificuldade:** Identificar exatamente quanta RAM cada modelo consome após quantização. A resposta varia conforme a implementação.

---

#### Prompt 2: Comparativo de Ferramentas
**Prompt:**
```
Compare Ollama, LM Studio e LocalAI em termos de facilidade de uso, recursos e consumo de memória.
```

**Resposta Obtida:**
- **Ollama**: Mais simples, CLI-only, boa integração com código
- **LM Studio**: Interface gráfica, ótima para experimentos sem código
- **LocalAI**: Mais flexível, API REST completa, ideal para integração em apps

**Cicatriz:** LM Studio é melhor para iniciantes; Ollama para desenvolvedores; LocalAI para quem quer API local.

---

#### Prompt 3: Caso de Uso Específico
**Prompt:**
```
Como usar um modelo local para resumir artigos longos de forma automática? Quais modelos indicam?
```

**Resposta Obtida:**
- Modelos recomendados: Mistral 7B Q4, Phi-3
- Ferramentas: LM Studio ou Ollama + script Python
- Processo: Input → chunking → inference → concatenação

**Dificuldade:** O resumo de textos longos requer estratégias de chunking para não perder contexto.

---

## Miniguia de Estudo

### Resumo Estruturado

#### 1. O que é IA Local?
IA Local significa executar modelos de linguagem diretamente no seu computador, sem depender de servidores externos (API cloud como OpenAI, Claude, etc).

**Vantagens:**
- Privacidade (dados não saem da sua máquina)
- Custo zero (após instalação)
- Sem dependência de internet
- Total controle sobre configurações

**Desvantagens:**
- Hardware limitado = modelos menores
- Velocidade dependente da CPU
- Modelos menos potente que LLMs comerciais

---

#### 2. Hardware Mínimo Recomendado

| Componente | Mínimo | Recomendado |
|------------|--------|-------------|
| RAM | 8GB | 16GB |
| Armazenamento | 10GB livre | 30GB livre (SSD) |
| CPU | Dual-core moderno | Quad-core+ |
| GPU | Opcional | NVIDIA com 6GB VRAM |

**Dica:** 8GB RAM permite rodar modelos de 1B-3B parâmetros quantizados. 16GB permite até 7B.

---

#### 3. Ferramentas Recomendadas

##### Ollama (Recomendado para iniciantes)
```bash
# Instalação (macOS/Linux/Windows)
curl -fsSL https://ollama.com/install.sh | sh

# Listar modelos disponíveis
ollama list

# Rodar um modelo
ollama run llama3.2

# Baixar modelo específico
ollama pull phi3
```

##### LM Studio (Interface Gráfica)
- Download: https://lmstudio.ai/
- Interface intuitiva
- Visualização de consumo de memória
- Download direto de modelos Hugging Face

---

#### 4. Modelos Recomendados por Uso

| Uso | Modelo | VRAM/RAM | Tamanho |
|-----|--------|----------|---------|
| Resumo/Tradução | Phi-3 Mini | 2GB | 4GB |
| Perguntas simples | Llama 3.2 1B | 1GB | 1.3GB |
| Tarefas avançadas | Mistral 7B Q4 | 4GB | 4GB |
| Código | CodeLlama 7B | 4GB | 4GB |

---

#### 5. Casos de Uso Práticos

1. **Resumir artigos**: Colar texto → pedir resumo em bullet points
2. **Traduzir textos**: Prompt específico para traduçãoidioma
3. **Revisar código**: Pedir análise de código com sugestões
4. **Escrever emails**: Gerar drafts com tom profissional
5. **Estudar**: Explicar conceitos complexos de forma simples

---

### Glossário

| Termo | Definição |
|-------|-----------|
| **Quantização** | Técnica para reduzir tamanho do modelo (ex: Q4 = 4-bit) |
| **GGUF** | Formato de arquivo otimizado para inference local |
| **Prompt** | Instrução em texto dada ao modelo de IA |
| **Inference** | Processo de geração de resposta pelo modelo |
| **Context Window** | Quantidade de texto que o modelo "lembra" numa conversa |
| **Tokens** | Unidades de texto que o modelo processa |
| **llama.cpp** | Biblioteca para rodar modelos LLaMA sem GPU |
| **Quantization** | Conversão de pesos de 16-bit para 4-bit/8-bit |

---

### Prompts Reutilizáveis

#### Prompts para Resumo
```
Resuma o texto abaixo em 5 bullet points principais:
[TEXTO]
```

#### Prompts para Estudo
```
Explique [CONCEITO] como se eu fosse iniciante. Dê exemplos práticos.
```

#### Prompts para Revisão de Código
```
Revise o código abaixo e sugira melhorias de performance e legibilidade:
[CÓDIGO]
```

#### Prompts para Tradução
```
Traduza o seguinte texto para [IDIOMA] mantendo o tom [formal/informal]:
[TEXTO]
```

#### Prompts para Escrita
```
Ajude a escrever um email [formal/informal] sobre [TÓPICO]. O email deve ter aproximadamente [NÚMERO] palavras.
```

---

## Próximos Passos

- [ ] Experimentar Ollama na prática
- [ ] Testar LM Studio com diferentes modelos
- [ ] Criar scripts de automação para tarefas repetitivas
- [ ] Documentar experiências com modelos específicos

---

**Feito com estudos via NotebookLM e GitHub Pages**