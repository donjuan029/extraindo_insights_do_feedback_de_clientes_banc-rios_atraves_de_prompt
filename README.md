# 💬 Análise de Feedback de Clientes Bancários com IA

> Desafio Criativo DIO — Construção de prompt estruturado para extração de insights de feedbacks bancários com apoio de Inteligência Artificial.

---

## 📋 Sobre o Projeto

Este projeto faz parte de um **Desafio Criativo da DIO** com foco em **Prompt Engineering aplicado a dados bancários**. O objetivo é construir um prompt eficiente, passo a passo, capaz de orientar uma IA a analisar feedbacks de clientes e transformá-los em insights claros e acionáveis para equipes de Produto e CX.

---

## 🎯 Objetivo do Prompt

Orientar uma IA a:

- Classificar feedbacks de clientes por **tema, sentimento, urgência e produto**
- Identificar **padrões, reclamações recorrentes e oportunidades de melhoria**
- Entregar insights com **evidências reais** dos comentários
- Sugerir **ações práticas** para as equipes responsáveis
- Respeitar **cuidados com dados sensíveis** (LGPD)

---

## 🧩 Metodologia — Construção Passo a Passo

O prompt foi construído em **3 etapas progressivas**:

### Passo 1 — Definição da Intenção
Definição do que a IA deve produzir, para quem e com qual finalidade.
- Tipo de feedback a ser analisado
- Público que usará o resultado
- Formato de entrega esperado
- Critério de qualidade da resposta

### Passo 2 — Contexto e Restrições
Inclusão de informações de apoio, limites e cuidados.
- Descrição dos dados disponíveis (campos e colunas)
- Critérios de classificação dos feedbacks
- Restrições: sem invenção de dados, sem exposição de dados pessoais

### Passo 3 — Prompt Final Unificado
Reunião de todos os elementos em um único comando estruturado com:
- Papel da IA
- Objetivo e contexto
- Dados disponíveis
- Instruções de análise
- Formato de resposta
- Restrições

---

## 📄 Estrutura do Prompt Final

```
prompt-feedback-bancario.md
│
├── Papel da IA
│   └── Analista sênior de dados e experiência do cliente
│
├── Contexto
│   └── Equipe de Produto e CX — decisões de roadmap
│
├── Dados disponíveis
│   ├── data_feedback
│   ├── canal (app, chat, Pix, cartão)
│   ├── texto (comentário do cliente)
│   ├── produto
│   └── nota (1 a 5)
│
├── Instruções de análise
│   ├── Classificação: tema, sentimento, urgência, produto
│   ├── Identificação de padrões e evidências
│   └── Sugestão de ações práticas
│
├── Formato da resposta
│   ├── Resumo Executivo (máx. 5 linhas)
│   ├── Tabela de Insights
│   └── Top 3 Prioridades
│
└── Restrições
    ├── Usar apenas dados fornecidos
    ├── Não expor dados pessoais (LGPD)
    └── Indicar limitações quando necessário
```

---

## 📁 Arquivo do Projeto

| Arquivo | Descrição |
|---|---|
| `prompt-feedback-bancario.md` | Prompt final estruturado e pronto para uso |
| `README.md` | Documentação do projeto |

---

## 🚀 Como Usar o Prompt

1. Abra o arquivo `prompt-feedback-bancario.md`
2. Cole o conteúdo no início de uma conversa com uma IA (ChatGPT, Claude, Gemini etc.)
3. Em seguida, forneça os feedbacks dos clientes no formato descrito nos **Dados Disponíveis**
4. A IA retornará o resumo executivo, a tabela de insights e as top 3 prioridades

### Exemplo de entrada esperada após o prompt:

```
Data: 12/06/2025 | Canal: app | Produto: Pix | Nota: 2
Texto: "O Pix caiu duas vezes hoje e o dinheiro sumiu por 3 horas. Péssimo."

Data: 13/06/2025 | Canal: chat | Produto: cartão | Nota: 5
Texto: "Atendente resolveu meu problema em menos de 5 minutos. Excelente!"
```

---

## 🔐 Cuidados com Dados Sensíveis

O prompt foi construído com restrições explícitas para:

- **Não expor** nome, CPF, agência, conta ou qualquer dado pessoal
- **Não inventar** números, causas ou conclusões sem evidência nos dados
- **Indicar limitações** quando os dados forem insuficientes
- Seguir boas práticas alinhadas à **LGPD**

---

## 💡 Conceitos Aplicados

| Conceito | Aplicação |
|---|---|
| **Prompt Engineering** | Estruturação em papel, contexto, instrução e restrição |
| **Few-shot guidance** | Formato de resposta definido explicitamente |
| **Output formatting** | Resumo executivo + tabela + lista de prioridades |
| **Safety prompting** | Restrições de privacidade e de alucinação |
| **Análise de sentimento** | Classificação positivo / neutro / negativo |
| **Priorização de ações** | Top 3 por impacto na experiência do cliente |

---

## 👤 Autor

**Desenvolvido pela DIO (Digital Innovation One) e atualizado por Juan Carlo Andrade Cruz**

---

*Projeto desenvolvido para o Desafio Criativo DIO — Extração de Insights de Feedback de Clientes Bancários com IA*
