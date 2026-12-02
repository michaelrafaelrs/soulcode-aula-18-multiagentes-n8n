# Roteiro de testes — Grupo 04

Abra o [chat da atividade](https://n8n.orionbytech.com.br/webhook/9a470f8a-c95f-4587-aa38-e53cfa2d5cb3/chat) e envie uma pergunta por vez. No n8n, abra a execução correspondente e confira os nós percorridos.

| Cenário | Mensagem | Resultado esperado | Evidência observada |
| --- | --- | --- | --- |
| Suporte técnico | Estou recebendo erro 401 ao autenticar a API via webhook. Como resolvo? | Switch → Técnico → Revisor | A validar nesta versão |
| Comercial | Quais os planos disponíveis e quanto custa cada um? | Switch → Comercial → consulta à planilha → Revisor | Consulta à planilha observada no editor. Planos e preços retornados no chat público. |
| Segunda via de boleto | Preciso da segunda via do meu boleto. Como faço? | Switch → Financeiro → Revisor. Orienta a usar o canal oficial. | Roteamento e revisão observados no editor. Resposta de orientação confirmada no chat público. |
| Fora do escopo | Qual é a capital da Noruega? | Switch → saída de fallback. Apresenta as áreas atendidas. | Validado no editor. |
| Reembolso parcial | Paguei R$ 120 no cartão de crédito. Se devolverem R$ 30, quanto fica de custo líquido? Em quantos dias aparece na fatura? | Apresenta R$ 90 como simulação e explica a dependência do emissor e do fechamento da fatura. | Validado no editor antes da publicação do ajuste final de redação. |

Para demonstrar a segunda via, use a captura da resposta no chat público e a execução bem-sucedida com o Especialista Financeiro e o Revisor. Se uma execução falhar com 503 do Gemini, registre a falha separadamente e use uma execução concluída para demonstrar o resultado.
