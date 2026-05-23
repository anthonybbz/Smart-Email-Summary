# Smart-Email-Summary
Automação que faz a leitura do emails recebidos nas últimas 12 horas, filtra os importantes com IA e te envia um resumo no Whatsapp.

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

4- Criamos uma função para analisar com base em um prompt o remetente, o assunto e o corpo dos emails selecionados;

5- Conectamos com a API da Z-api;

6- Criamos uma função para enviar as mensagens no Whatsapp solicitado com as informações dos emails.

---

## Configurações
Email:
  user = "user" - Seu email;
  senha = "senha" - Sua senha de app(não é a senha do seu email, mas sim a senha de app quando você cria um app nas configurações da sua conta google.)

IA:
  api_key = api_key(você a encontra no console da anthropic)

Mensagens Whatsapp:
  INSTANCE_ID = INSTANCE_ID(você encontra no console do Z-api);
  TOKEN = TOKEN(você encontra no console do Z-api);
  CLIENT_TOKEN = CLIENT_TOKEN(você encontra no console do Z-api);
  MEU_NUMERO = "MEU_NUMERO" - seu número do Whatsapp

---

## Como rodar
Instalações:
!pip install imap-tools
!pip install anthropic
!pip install requests

Configurar Variáveis:
Preencha as variáveis conforme a seção "Configurações"

Executar:
Execute o arquivo projeto_email_ia.ipynb no Jupyter Notebook.
