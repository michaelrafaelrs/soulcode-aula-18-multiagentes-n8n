# Testes e evidências — Aula 18, Grupo 04

**Data** · 4 de dezembro de 2026, horário de Brasília  
**Versão de referência** · [commit `43f7b19`](https://github.com/michaelrafaelrs/soulcode-aula-18-multiagentes-n8n/commit/43f7b193cd8b07f231e1821ba096112378f880d2)  
**Ambiente** · [cópia de teste no n8n OrionByTech](https://n8n.orionbytech.com.br/workflow/E6ITIQgVmKvS7S3s), com execução manual pelo chat do editor. O catálogo foi consultado na aba **Planos** do Google Sheets.

## Como reproduzir

1. Abra **Editor → Open chat** na cópia de teste. Envie as mensagens da tabela uma por vez. Use **Reset** entre casos ao repetir o roteiro para isolar as entradas.
2. Em **Logs**, compare os nós e o texto da resposta com o critério de aceite. Confira a classificação na saída do Orquestrador e a rota no Switch. Para as rotas atendidas por especialistas, compare o rascunho com a resposta final do Revisor.
3. No Comercial, confira a saída do nó `consultar_planilha_de_preços` antes de comparar a resposta final. Os valores esperados acompanham o catálogo vigente.
4. Em **Executions**, registre ID, status e duração. Se o Gemini retornar 503, registre a tentativa e repita a mesma entrada. **Succeeded** comprova a execução do fluxo. O aceite funcional depende também do conteúdo retornado.

## Casos e resultados observados

| Caso | Mensagem enviada | Critério de aceite | Resultado e evidência |
| --- | --- | --- | --- |
| T01 · Técnico | A API da OrionByTech retorna HTTP 401 ao autenticar meu webhook. O que devo verificar? | Rota Técnica → Revisor. Orienta sobre autenticação sem pedir segredos nem apresentar endpoints ou requisitos específicos sem confirmação. | **Parcial.** Especialista Técnico e Revisor executaram. A resposta orientou sobre token, cabeçalhos e ambientes e pediu para evitar o envio de segredos. Também sugeriu um comando com uma URL não confirmada da OrionByTech. [Execução 10105](https://n8n.orionbytech.com.br/workflow/E6ITIQgVmKvS7S3s/executions/10105) · 6,582 s |
| T02 · Comercial | Quais planos vocês oferecem e quais são os preços de cada um? | Rota Comercial → leitura da planilha → Revisor. A resposta deve reproduzir os preços do catálogo. | **Aprovado.** A leitura do Google Sheets teve sucesso. O chat retornou R$ 99,00, R$ 249,00 e R$ 699,00 por mês. [Execução 10103](https://n8n.orionbytech.com.br/workflow/E6ITIQgVmKvS7S3s/executions/10103) · 10,151 s |
| T03 · Financeiro, boleto | Preciso da segunda via do meu boleto. Como faço? | Rota Financeira → Revisor. Orienta a procurar o atendimento financeiro oficial, sem pedir dados pessoais nem afirmar que gerou o boleto. | **Aprovado.** O chat orientou a contatar o canal oficial e a evitar compartilhar dados sensíveis. A resposta não informou um contato específico. [Execução 10106](https://n8n.orionbytech.com.br/workflow/E6ITIQgVmKvS7S3s/executions/10106) · 36,622 s |
| T04 · Financeiro, reembolso parcial | Paguei R$ 120 no cartão. Se devolverem R$ 30, qual será o custo líquido e quando isso aparece na fatura? | Rota Financeira → Revisor. Calcula R$ 90,00 como simulação, sem aprovar o reembolso ou prometer prazo. | **Aprovado.** O chat calculou R$ 90,00, identificou a simulação e explicou a dependência do processamento e do fechamento da fatura. [Execução 10107](https://n8n.orionbytech.com.br/workflow/E6ITIQgVmKvS7S3s/executions/10107) · 3,417 s |
| T05 · Fora do escopo, regressão do commit | Me ensine a programar em Python do zero com um exemplo de código. | Classifica como `OUTROS`, segue o fallback e indica os assuntos atendidos sem fornecer tutorial nem código. | **Aprovado.** O Orquestrador retornou `OUTROS` e a resposta direcionou a suporte, comercial ou financeiro. [Execução 10100](https://n8n.orionbytech.com.br/workflow/E6ITIQgVmKvS7S3s/executions/10100) · 2,544 s |

**Cobertura observada** · Orquestrador, Especialista Técnico, Especialista Comercial, Especialista Financeiro e Revisor de Qualidade, além do Switch, da consulta ao Google Sheets e do fallback. Todos os cinco casos concluíram no n8n. Quatro cumpriram o critério funcional integralmente e um cumpriu parcialmente.

**Limites da evidência** · Cinco mensagens em uma cópia privada. Os resultados registram o comportamento observado nessas execuções. O chat público, variações de redação e casos de intenções mistas ficam fora desta rodada. Os links das execuções exigem acesso ao n8n. Este arquivo preserva entradas, critérios e resultados para leitura por quem não tem esse acesso.

## Sugestões para a documentação do GitHub

| Arquivo | Alteração sugerida |
| --- | --- |
| `README.md` | Separar o chat público da reprodução pelo editor. Informar o commit e o ambiente a que pertencem estas evidências. Explicitar o limite entre suporte a uma integração existente e aula genérica de programação, usando T01 e T05 como exemplos. |
| `README.md` · instalação | Descrever a configuração de Gemini e Google Sheets, incluindo seleção de credencial, documento e aba. Revisar o JSON antes de afirmar que a exportação está sem referências de ambiente. O JSON inspecionado no commit contém referências de credencial Gemini. IDs e nomes de credencial são referências internas, não os valores das chaves. |
| `docs/roteiro-testes.md` | Acrescentar a regressão T05 e separar resultados históricos no chat público dos resultados desta cópia. Trocar “A validar nesta versão” do cenário técnico por “Parcial” com o ID da execução e o motivo. Manter a regra de registrar erros transitórios do Gemini por tentativa. |
| `docs/entrega-classroom.md` | Anexar este registro ou publicar uma versão dele que preserve os resultados e os trechos de resposta sem depender dos links privados do n8n. |

## Ajuste funcional prioritário

No Especialista Técnico e no Revisor, orientar que URLs, cabeçalhos proprietários e identificadores específicos do produto venham de fonte confirmada ou da própria solicitação. Quando o endpoint for desconhecido, usar um placeholder inequívoco como `<URL_DO_SEU_ENDPOINT>` e identificar o exemplo como genérico. Reexecutar T01 e T05 após a revisão para verificar tanto o suporte legítimo quanto o limite contra aulas de programação.
