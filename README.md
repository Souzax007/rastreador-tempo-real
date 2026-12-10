# Rastreador em tempo real

Servidor em Node.js que recebe a localização de dispositivos conectados e repassa tudo em tempo real usando Socket.IO. Cada dispositivo faz login ao conectar, aparece na lista de usuários online e as posições vão sendo guardadas num histórico (até 5.000 registros, em memória).

Comecei esse projeto para entender na prática como funciona comunicação em tempo real entre navegador e servidor.

## Tecnologias

- Node.js + Express
- Socket.IO
- HTTPS com certificado próprio
- HTML e JavaScript no front-end

## Como rodar

```bash
git clone https://github.com/Souzax007/rastreador-tempo-real.git
cd rastreador-tempo-real
npm install
```

O servidor sobe em HTTPS (a API de geolocalização do navegador exige conexão segura). Crie a pasta `ssl/` com os arquivos `key.pem` e `cert.pem`. Para testar localmente dá para gerar um certificado autoassinado:

```bash
mkdir ssl
openssl req -x509 -newkey rsa:2048 -nodes -keyout ssl/key.pem -out ssl/cert.pem -days 365
```

Depois é só iniciar:

```bash
node server.js
```

## Estrutura

| Arquivo | O que faz |
|---|---|
| `server.js` | Servidor Express + Socket.IO, controle de usuários online e histórico |
| `index.html` | Página que envia e exibe as localizações |

---

Feito por [Marcos Souza](https://github.com/Souzax007) · [souzax.site.je](https://souzax.site.je/)
