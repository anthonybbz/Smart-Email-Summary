# Smart-Email-Summary
Automação que faz a leitura do emails recebidos nas últimas 12 horas, filtra os importantes com ia e te envia um resumo no Whatsapp.

---
## Bibliotecas utilizadas - Python
Email:
  - imap-tools(MailBox,AND)

Data:
  - datetime
  - timedelta
  - timezone
  - date
  - time

IA:
  - anthropic

Nativas do Python:
  - json

Mensagens Whatsapp:
  - requests

---

## Como Funciona
1- Realiza a conexão com o email indicado;

2- Busca os emails das datas especificadas e depois filtramos para às últimas 12 horas;

3- Conectamos com a API da anthropic;

4- Criamos um função para analisar com base em um prompt o remetente, o assunto e o corpo dos emails selecionados;

5- Conectamos com a API da Z-api;

6- Criamos uma função para enviar as mensagens no Whatsapp solicitado com as informações dos emails.

---

