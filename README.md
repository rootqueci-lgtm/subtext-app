# Subtext — Copiloto Silencioso de Conversas `BETA`

> **Status do Projeto:** Em fase **Beta**. Esta é uma versão inicial funcional para testes de interface, fluxo de alertas e simulação de escuta ativa. Algumas regras de detecção ainda estão em evolução.

O **Subtext** é um assistente de escuta ativa em tempo real projetado para acompanhar conversas, chamadas e reuniões sem interromper o fluxo natural do diálogo. Ele identifica contradições, perguntas esquecidas, riscos de mal-entendido e organiza automaticamente o que ficou combinado.

---

## Principais Funcionalidades (Beta)

- **Detector de Pontos Cegos e Contradições:** Alerta discretamente quando alguém assume um horário, data ou fato que entra em conflito com o que foi dito anteriormente na conversa.
- **Radar de Ruído e Perguntas em Aberto:** Aponta mensagens secas/ambíguas com risco de gerar desentendimentos e destaca dúvidas importantes que ficaram sem resposta.
- **Painel Vivo de Decisões:** Atualiza em tempo real três blocos essenciais:
  - **Decidido:** Combinados já fechados pelo grupo.
  - **Em Aberto:** Pontos que ainda precisam de definição.
  - **Tarefas:** Responsável e ação assumida por cada participante.
- **Pré-aviso Antes de Enviar:** Analisa o texto enquanto você digita e sinaliza possíveis conflitos antes mesmo da mensagem ir para o chat.
- **Entrada por Voz (Web Speech API):** Permite transcrever falas ao vivo direto pelo microfone do navegador *(suporte varia conforme o navegador)*.
- **Modo Silêncio (5 min):** Retém os alertas temporariamente quando o grupo só quer conversar sem notificações, exibindo tudo ao reativar.
- **Exportação Rápida:** Gera um resumo limpo pronto para colar no WhatsApp ou enviar após a chamada.

---

## Como Testar

1. Acesse a página publicada via **GitHub Pages** (ou abra o arquivo `index.html` diretamente em qualquer navegador moderno).
2. Clique em **Simular Conversa de Teste** para acompanhar uma demonstração automática com detecção de conflitos ao vivo.
3. Ou selecione um participante, digite mensagens manualmente / use o microfone e observe o painel do **Subtext** reagindo em tempo real.

---

## Próximos Passos (Roadmap pós-Beta)

- [ ] Integração com a API do Claude (Anthropic) para análise semântica profunda de qualquer assunto livre.
- [ ] Suporte a captura de áudio de abas e chamadas externas.
- [ ] Histórico local de sessões e exportação em Markdown/PDF.
- [ ] 
