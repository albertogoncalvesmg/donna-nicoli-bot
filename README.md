# 🍝 Donna Nicoli Delivery Bot 🤖
<img width="740" height="1600" alt="image" src="https://github.com/user-attachments/assets/d6d682b1-7060-4b26-be30-4ca9fe1229c4" />
<img width="472" height="1024" alt="image" src="https://github.com/user-attachments/assets/6c1d8485-5b2d-4f36-8344-4c2cffab173d" />


![Status do Projeto](https://img.shields.io/badge/Status-Concluído-success)
![Plataforma](https://img.shields.io/badge/Plataforma-Telegram-blue)
![IA](https://img.shields.io/badge/IA-Dialogflow_ES-orange)

## 📖 Sobre o Projeto
O **Donna Nicoli Delivery Bot** é um assistente virtual inteligente desenvolvido para o Telegram. O objetivo do sistema é automatizar o processo de captação de pedidos de um restaurante focado em massas, proporcionando uma experiência fluida para o cliente e organização automatizada para a cozinha.

Este projeto vai além de um simples fluxo de botões, integrando **Processamento de Linguagem Natural (NLP)** para entender os desejos dos clientes e um banco de dados em tempo real para a gestão do restaurante.

---

## ✨ Funcionalidades Principais

*   **Cardápio Interativo:** Navegação intuitiva utilizando botões embutidos (Inline Keyboards) no Telegram.
*   **Inteligência Artificial (NLP):** Capacidade de ler, interpretar e extrair ingredientes adicionais a partir de textos livres digitados pelo cliente (ex: *"quero bacon, milho e bastante queijo"*).
*   **Carrinho de Compras em Memória:** Utilização de `Contexts` do Dialogflow para armazenar o pedido do cliente durante toda a jornada da conversa.
*   **Integração com Banco de Dados:** Registro automático de cada pedido finalizado em uma planilha do Google Sheets, separando prato principal, adicionais, bebida e endereço.
*   **Fluxo de Checkout:** Coleta de endereço e confirmação de pagamento para finalização da entrega.

---

## 🛠️ Tecnologias Utilizadas

*   **[Telegram API](https://core.telegram.org/bots):** Interface de comunicação e interação com os usuários finais.
*   **[Dialogflow ES (Google)](https://cloud.google.com/dialogflow):** Motor de Inteligência Artificial para gestão da árvore de conversas, controle de contextos (`lifespan`) e extração de entidades (Entities/Slot Filling).
*   **Google Sheets API:** Atuando como Banco de Dados e painel de controle (Dashboard) para a cozinha e administração do restaurante.
*   **JSON (Custom Payloads):** Estruturação do código visual dos botões e menus do Telegram dentro do Dialogflow.

---

## 🧠 Arquitetura e Lógica de Negócio

Um dos maiores desafios técnicos resolvidos neste projeto foi a transição fluida entre comandos de botões (rígidos) e entrada de texto livre (dinâmica). 

Para garantir que o bot não se perdesse ao capturar os ingredientes adicionais, implementamos uma arquitetura baseada em:
1.  **Controle Rigoroso de Contextos (State Management):** Uso de crachás virtuais (`Output/Input Contexts`) para garantir que o bot só ative a leitura de texto no momento certo do funil.
2.  **Dicionário de Entidades (Custom Entities):** Treinamento da IA para reconhecer sinônimos de ingredientes, transformando frases complexas em dados estruturados para a planilha.
3.  **Fallback Control:** Tratamento de erros para manter o cliente no fluxo caso digite algo fora do esperado.

---

## 👥 Equipe de Desenvolvimento

Projeto desenvolvido e arquitetado por:
*   Alberto

---

## 🚀 Como testar o Bot

1. Instale o aplicativo do **Telegram** em seu smartphone ou computador.
2. Busque pelo usuário: **`@DONNANICOLIBOT`**
3. Clique em **Iniciar** (ou digite `/start`) para começar o seu pedido!

---
*Projeto desenvolvido para fins acadêmicos e demonstração de competências em programação, integração de APIs e Inteligência Artificial.*
