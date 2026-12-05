# SoulCode · Aula 18 — Multiagentes no n8n

**Professor** Yuri Komuta

## Testar o chat público

**[Abrir o chat de atendimento da OrionByTech](https://n8n.orionbytech.com.br/webhook/9a470f8a-c95f-4587-aa38-e53cfa2d5cb3/chat)**

Para testar o novo ramo, envie **“Preciso da segunda via do meu boleto. Como faço?”**. Use perguntas fictícias e evite dados pessoais.

## Objetivo e solução

Expandimos a triagem do atendimento da OrionByTech para incluir o **Financeiro**. O orquestrador classifica a mensagem, o Switch aciona a rota correspondente e o Revisor de Qualidade prepara a resposta do especialista para o chat.

| Rota | Atendimento |
| --- | --- |
| Técnico | Suporte, erros de API e integrações |
| Comercial | Planos, preços e contratação, com consulta ao Google Sheets |
| Financeiro | Segunda via de boleto, nota fiscal, cobranças, estornos e reembolsos |
| Fora do escopo | Apresenta os assuntos atendidos e pede que o usuário esclareça a solicitação |

### Agentes e componentes do fluxo

- **Agente Orquestrador (Triagem):** identifica a intenção principal da mensagem e classifica em TÉCNICO, COMERCIAL, FINANCEIRO ou OUTROS.
- **Roteador (Switch):** direciona as solicitações para o caminho correspondente à classificação.
- **Agente 2A – Especialista Técnico:** atende dúvidas sobre suporte, erros, configurações, APIs e integrações.
- **Agente 2B – Especialista Comercial:** responde sobre planos, preços, propostas, demonstrações e mudanças de plano, consultando informações no Google Sheets.
- **Agente 2C – Especialista Financeiro:** atende solicitações sobre segunda via de boletos, notas fiscais, pagamentos, cobranças, estornos e reembolsos.
- **Orientação fora do escopo:** apresenta os assuntos atendidos e solicita que o usuário esclareça sua necessidade quando a mensagem for ambígua, uma saudação ou estiver fora das categorias disponíveis.
- **Agente 3 – Revisor de Qualidade:** recebe as respostas dos agentes especialistas, verifica a clareza e preserva as informações confirmadas antes de entregar a resposta final ao usuário.
O Financeiro usa Google Gemini e envia seu rascunho ao Revisor. Ele diferencia análise, processamento e crédito de reembolso. Usa valores e prazos de uma política confirmada ou dados do usuário devidamente identificados, e apresenta cálculos hipotéticos como simulações.

## Entregáveis

- [Workflow importável](workflow/soulcode-aula18-multiagentes.json)
- [Roteiro de testes e resultados observados](docs/roteiro-testes.md)
- [Texto para a entrega no Classroom](docs/entrega-classroom.md)

## Executar em outra instância

1. Importe o JSON pelo editor do n8n.
2. Configure as credenciais Gemini em cada nó de modelo e selecione um modelo disponível na sua conta.
3. Configure a credencial Google Sheets no nó `consultar_planilha_de_preços` e selecione a planilha e a aba do catálogo.
4. Execute o roteiro no chat do editor. Se publicar a cópia, use a URL gerada pelo Chat Trigger da sua instância.

A cópia do repositório é desativada e remove as referências a credenciais e à planilha original. Ela foi preparada a partir da exportação anterior com as alterações documentadas no fluxo publicado. Os testes abaixo se referem à instância da atividade.

## Autores
- [Ludmila Carvalho](https://github.com/Ludmilaalc)
- [Michael Rafael](https://github.com/michaelrafaelrs)
- [Rhayssa Andretto](https://github.com/rhayssaandretto)
