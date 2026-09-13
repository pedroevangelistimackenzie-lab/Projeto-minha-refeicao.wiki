Minha Refeição — Sequência de Navegação (Fluxo Principal)

Cenário de uso: Assinar Plano de Refeições Ator principal: Assinante Ator secundário: Operadora de Cartão de Crédito Pré-condição: planos de assinatura disponíveis e cardápio atualizado Pós-condição: assinatura Ativa, pedido Aprovado, protocolo gerado

Abaixo está a navegação do caminho feliz (fluxo principal, passos 1–32 do enunciado), tela a tela, com a ação do assinante que leva à tela seguinte.

1. Login — Número de celular


<img width="720" height="405" alt="Slide3" src="https://github.com/user-attachments/assets/7987f886-97dd-4d89-a066-17ac6a662cad" />


(Passo 1) O assinante informa o número de celular. ➜ Toca em "Enviar código" → vai para a Tela 2.

2. Verificação por SMS

(Passos 2–4) O sistema envia um código por SMS; o assinante o digita e o sistema valida. ➜ Código validado → vai para a Tela 3.
<img width="720" height="405" alt="Slide4" src="https://github.com/user-attachments/assets/eb875dbc-cbd8-4271-a9d5-c2bd3b20610f" />

3. Planos de assinatura

(Passos 5–6) O sistema mostra os planos (quantidade de refeições, periodicidade, valor); o assinante escolhe um e confirma. ➜ Toca em "Confirmar plano" → vai para a Tela 4.
<img width="720" height="405" alt="Slide5" src="https://github.com/user-attachments/assets/6736d4da-feb4-4ae1-9c57-1f274bf1fade" />



4. Preferências alimentares

(Passos 7–9) O assinante informa preferências (tradicional, vegetariana, sem lactose), armazenadas pelo sistema. ➜ Toca em "Salvar preferências" → vai para a Tela 5.
<img width="720" height="405" alt="Slide6" src="https://github.com/user-attachments/assets/8dec1f7b-fd22-432f-b885-8ffc5950160e" />


5. Cardápio — Pratos principais

(Passos 10–12) O sistema mostra os pratos principais compatíveis com o plano e as preferências; o assinante seleciona e o sistema adiciona ao pedido. ➜ Toca em "Adicionar ao pedido" → vai para a Tela 6.
<img width="720" height="405" alt="Slide7" src="https://github.com/user-attachments/assets/ea458654-2b05-4754-8977-7d1cf266a7ae" />

6. Cardápio — Acompanhamentos

(Passos 13–15) O assinante seleciona os acompanhamentos desejados. ➜ Toca em "Adicionar ao pedido" → vai para a Tela 7.
<img width="720" height="405" alt="Slide8" src="https://github.com/user-attachments/assets/61c652d7-f8a2-42fa-acea-d51b296ec94b" />

7. Cardápio — Sobremesas

(Passos 16–18) O assinante seleciona as sobremesas desejadas. ➜ Toca em "Adicionar ao pedido" → vai para a Tela 8.
<img width="720" height="405" alt="Slide9" src="https://github.com/user-attachments/assets/1e83de60-db82-4564-accb-fa68a8ecbdcf" />

8. Resumo do pedido

(Passo 19) O sistema exibe a composição completa do pedido (pratos, acompanhamentos, sobremesas, plano). ➜ Toca em "Continuar" → vai para a Tela 9.
<img width="720" height="405" alt="Slide10" src="https://github.com/user-attachments/assets/9ffdb1c2-3965-41b8-9639-a82d7df2e771" />

9. Endereço de entrega

(Passos 20–22) O assinante informa e confirma o endereço; o sistema armazena e muda o status da assinatura para "Aguardando Pagamento". ➜ Toca em "Confirmar endereço" → vai para a Tela 10.
<img width="720" height="405" alt="Slide11" src="https://github.com/user-attachments/assets/aea271df-d307-457a-8679-3740e0bb3fc9" />

10. Pagamento

(Passos 23–26) O sistema mostra o valor total e solicita os dados do cartão; solicita autorização à Operadora de Cartão de Crédito. ➜ Pagamento autorizado → vai para a Tela 11.
<img width="720" height="405" alt="Slide12" src="https://github.com/user-attachments/assets/5f8870e7-fd0b-48ef-b95c-55929ad7155d" />

11. Confirmação da assinatura

(Passos 27–32) O sistema registra o pagamento, muda o status da assinatura para "Ativa" e do pedido para "Aprovado", gera o protocolo e exibe a confirmação (plano, refeições, periodicidade, endereço, previsão de entrega, protocolo). ➜ Fim do fluxo principal.
<img width="720" height="405" alt="Slide13" src="https://github.com/user-attachments/assets/ce632db1-0b94-416a-99c2-fa7230e9b9dd" />

Fluxos alternativos do enunciado (não fazem parte do caminho feliz, mas podem ser citados como pontos de desvio):

FA1 — código de SMS inválido (relacionado às Telas 1–2)
FA2 — quantidade de refeições acima do limite do plano (relacionado às Telas 5–7)
FA3 — pagamento não autorizado (relacionado à Tela 10)


Vídeo do youtube: https://youtu.be/7KZBlNmrG6A