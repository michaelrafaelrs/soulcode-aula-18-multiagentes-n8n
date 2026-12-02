# Aula 18 — Atendimento com múltiplos agentes no n8n

Atividade da SoulCode que demonstra a triagem de perguntas no chat e o encaminhamento para especialistas técnicos ou comerciais usando Google Gemini e Google Sheets.

## Como o fluxo funciona

1. O Chat Trigger recebe a mensagem.
2. O agente orquestrador classifica a intenção e o Switch seleciona o ramo técnico ou comercial.
3. O especialista técnico atende dúvidas de suporte e integração. O especialista comercial dispõe da ferramenta `consultar_planilha_de_preços` para verificar planos, valores e benefícios no Google Sheets.
4. O revisor de qualidade ajusta a resposta antes de devolvê-la ao chat.

## Como executar

1. Importe o JSON do workflow no n8n.
2. Associe suas credenciais aos modelos Gemini e à ferramenta do Google Sheets. Selecione uma planilha e uma aba que a credencial possa ler.
3. Abra o chat de teste no editor e envie as perguntas abaixo.

| Pergunta | O que observar |
| --- | --- |
| Estou recebendo erro 401 ao autenticar a API via webhook. | O Switch encaminha para o especialista técnico. |
| Quais os planos disponíveis? | O fluxo segue pelo ramo comercial. Confira nos logs se o agente consultou a planilha e se a resposta corresponde aos dados retornados. |
| Minha integração com o WhatsApp parou. Isso é algo que o suporte resolve ou preciso contratar outro plano? | Pergunta com intenção ambígua. Observe a classificação escolhida e se a resposta evita afirmar condições comerciais sem evidência. |

## Correção aplicada no ramo comercial

Ao receber o item do Switch, o especialista comercial recupera a mensagem original diretamente do primeiro item do Chat Trigger. Isso evita o erro `No prompt specified` observado com a referência anterior por `.item`.

```text
{{ $('When chat message received').first().json.chatInput }}
```
