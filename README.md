[README.md](https://github.com/user-attachments/files/36015640/README.md)
# 🎄 Sorteio de Natal · Barbearia & Salão Noel

Página de sorteio de Natal para uma barbearia e salão: o cliente se inscreve em menos de 30 segundos, recebe o número da sorte e confirma a participação pelo WhatsApp. Pensada para ser aberta direto pelo celular, via QR Code.

🔗 **Site:** https://sousaonix.github.io/sorteio-de-natal/

## ✨ Funcionalidades

- Contagem regressiva até o sorteio (22/12/2026 às 19:00)
- Formulário de inscrição com validação (nome completo, WhatsApp com DDD, Instagram opcional, serviço preferido e aceite das regras)
- Máscara automática no campo de telefone
- Geração do número da sorte e envio da confirmação para o WhatsApp da barbearia, com a mensagem já pronta
- Seção de regras do sorteio
- Área da barbearia para sortear o ganhador ao vivo, com animação
- Layout responsivo (mobile first), com efeito de neve que respeita a opção "reduzir movimento" do sistema

## 🛠️ Tecnologias

- HTML5
- CSS3 (variáveis, grid, flexbox, animações)
- JavaScript puro (sem bibliotecas)
- Fontes Playfair Display e Inter (Google Fonts)

## 🚀 Como usar

1. Baixe ou clone o repositório.
2. Abra o `index.html` no navegador ou no VS Code (com a extensão Live Server).
3. Para trocar os dados do sorteio, edite as variáveis no começo do `<script>`:

```js
var WHATSAPP = '5511900000000';                 // 55 + DDD + número, sem espaços
var SORTEIO = new Date(2026, 11, 22, 19, 0, 0); // ano, mês (0 a 11), dia, hora, minuto, segundo
```

> Atenção: nos meses do JavaScript, janeiro é `0` e dezembro é `11`.

## 🎲 Como fazer o sorteio

1. Cada participante envia a confirmação pelo WhatsApp da barbearia, com o número da sorte.
2. No dia do sorteio, abra a página e toque em **Área da barbearia (sorteio)**, no fim da página.
3. Cole a lista de participantes, um por linha (exemplo: `0482 - Maria Souza`).
4. Clique em **Sortear**.

## 🌐 Publicação (GitHub Pages)

1. Envie o `index.html` para este repositório.
2. Vá em **Settings → Pages**.
3. Em **Branch**, escolha `main` e a pasta `/ (root)`, e clique em **Save**.
4. Aguarde 1 a 2 minutos. O link do site aparece no topo da página.

## 📁 Estrutura

```
sorteio-de-natal/
├── index.html   # página completa (HTML, CSS e JavaScript)
└── README.md
```

## 📌 Observações

- Projeto de demonstração, feito para fins de estudo e portfólio.
- As inscrições não ficam salvas em banco de dados: chegam como mensagem no WhatsApp da barbearia.
- O número da sorte é gerado no navegador e não é verificado; a validação é feita pela mensagem recebida.

## 👩‍💻 Autora

**Nayra Costa Sousa**, estudante de Análise e Desenvolvimento de Sistemas.

GitHub: [@Sousaonix](https://github.com/Sousaonix)
