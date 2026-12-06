# Registro de Testes do Prompt

Este arquivo registra os testes feitos com o prompt para verificar se a IA seguiu todas as regras.

---

## Rodada 1 — Envio do prompt inicial

- **IA utilizada:** [Ex.: Gemini / ChatGPT / Claude]
- **Objetivo do teste:** Ver se a IA responde na ordem pedida, sem inventar dados e perguntando o que falta antes de concluir.

### Checklist de validação
- [ ] Seguiu a ordem dos 5 tópicos?
- [ ] Não inventou IP, ID da instância, conta ou data?
- [ ] Separou claramente fato, hipótese e lacuna?
- [ ] Explicou o impacto em uma linha antes de sugerir bloqueios?
- [ ] Diferenciou tentativa de login de invasão confirmada?

### O que a IA respondeu (resumo)
> [Cole aqui um resumo curto ou os principais pontos da resposta que você recebeu]

### O que funcionou bem / o que ajustei
- **Funcionou bem:** [Ex.: A linguagem ficou clara para quem sabe Linux e começou agora na AWS.]
- **Ajuste feito:** [Ex.: Na primeira versão a IA não citou os arquivos de log do Linux; reforcei para dizer exatamente onde achar cada prova.]

---

## Rodada 2 — Adicionando novas evidências

- **Nova informação enviada para a IA:**
  > [Ex.: "Olhei o `/var/log/auth.log` e só encontrei falhas de login (`Failed publickey` e `Invalid user`), nenhum login aceito. Nos VPC Flow Logs houve registros `ACCEPT` na porta 22 no horário do alerta."]

### O que mudou na resposta da IA
- **Interpretação:** [Ex.: Confirmou que o `ACCEPT` nos Flow Logs não contraria os logs do Linux — apenas mostra que a conexão chegou até a máquina.]
- **Decisão atualizada:** [Ex.: Manteve a recomendação de não desligar a EC2 e focar em restringir a porta 22 no Security Group.]