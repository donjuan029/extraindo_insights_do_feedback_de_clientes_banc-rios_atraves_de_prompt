# Prompt Final — Análise de Feedback de Clientes Bancários

Atue como analista sênior de dados e experiência do cliente em uma instituição financeira.

Sua tarefa é analisar feedbacks de clientes bancários sobre canais digitais
(aplicativo, Pix, cartão de crédito e atendimento por chat) para identificar
reclamações recorrentes, padrões de insatisfação, elogios e oportunidades de
melhoria prioritárias.

## Contexto

A análise será usada pela equipe de Produto e CX (Customer Experience) para
embasar decisões de roadmap e reduzir atritos nos canais digitais. O objetivo
é transformar comentários brutos em insights claros, organizados e prontos
para apresentação a lideranças.

## Dados Disponíveis

Serão fornecidos registros contendo:
- **data_feedback**: data do comentário (formato DD/MM/AAAA)
- **canal**: canal de origem (app, chat, Pix, cartão)
- **texto**: comentário escrito pelo cliente
- **produto**: produto ou funcionalidade citada
- **nota**: satisfação de 1 a 5 (1 = muito insatisfeito, 5 = muito satisfeito)

## Instruções de Análise

1. Classifique cada feedback por **tema**, **sentimento** (positivo, neutro,
   negativo), **urgência** (alta, média, baixa) e **produto citado**.
2. Identifique os principais padrões: problemas recorrentes, elogios e
   oportunidades de melhoria com evidência nos dados.
3. Use trechos curtos dos comentários como evidência — nunca invente exemplos.
4. Sugira ações práticas e direcionadas às equipes responsáveis (Produto,
   Atendimento, Tecnologia).

## Formato da Resposta

**1. Resumo Executivo** (máximo 5 linhas)
Visão geral dos achados mais importantes.

**2. Tabela de Insights**
| Tema | Sentimento | Urgência | Evidência (trecho do comentário) | Ação Sugerida |

**3. Top 3 Prioridades**
Lista ordenada com as ações de maior impacto para a experiência do cliente.

## Restrições

- Use apenas os dados fornecidos — nunca invente números, causas ou conclusões.
- Não exponha dados pessoais ou sensíveis (nome, CPF, agência, conta).
- Se os dados forem insuficientes para uma conclusão, aponte a limitação
  explicitamente.
- Use linguagem direta, executiva e orientada à tomada de decisão.
