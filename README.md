# Angelo Entregas

Aplicativo de transporte e entregas com moto, em São José dos Campos, Brasil.

Versão 9.0 — mesmo código do site público https://angelo-entregas.netlify.app e do APK v9.

## O que faz

- Cliente cria conta, faz o pedido (um local de coleta e vários endereços de entrega, um por caixa/pacote) e acompanha pelo código do pedido.
- Entregador gerencia pedidos, registra coleta, saída, chegada e entrega, e finaliza a rota manualmente.
- Preço: R$ 45,00 por hora, com base nos horários registrados, ou valor fixo manual.
- Relatório PDF do pedido, com horários, valor e Pix, para compartilhar no WhatsApp.
- Login com Supabase, pedidos salvos online, com atualização em tempo real.

## Fluxo do pedido

Novo pedido → Coletado → Em rota → Chegada → Entregue → Finalizar rota

O valor é combinado com o cliente no WhatsApp, fora do aplicativo.

## Como usar

Abra o arquivo `index.html` em um navegador, ou publique-o em um host estático (por exemplo, Netlify). O aplicativo usa o projeto Supabase configurado no código.

## Contato

WhatsApp: (12) 98888-7741 — São José dos Campos, SP.
