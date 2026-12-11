# 😄 Câmara do Humor 😢

Site para telemóvel que usa a câmara frontal para reconhecer a expressão do rosto, muda a cor dos "sensores" e toca uma música de acordo com o humor.

## Funcionalidades

| Expressão | Sensores no rosto | Moldura do ecrã | Música |
|---|---|---|---|
| Feliz | Verdes | Verde | `feliz.mp3` |
| Triste | Vermelhos | Vermelha | `triste.mp3` |
| Neutra | Brancos | Sem cor | Nenhuma |

A expressão tem de se manter durante cerca de meio segundo para o humor mudar, o que evita que a música salte.

## Tecnologias

- HTML, CSS e JavaScript, tudo no ficheiro `index.html`
- [face-api](https://github.com/vladmandic/face-api) (`@vladmandic/face-api` 1.7.15) para detetar o rosto e as expressões

## Estrutura do projeto

```
camera-do-humor/
├── index.html    # o site
├── feliz.mp3     # a sua música feliz
├── triste.mp3    # a sua música triste
└── README.md
```

As músicas não vêm incluídas. Adicione os seus próprios ficheiros à pasta.

## Requisitos

- Telemóvel com câmara frontal e um navegador atual (Chrome ou Safari)
- Ligação à internet, para carregar a biblioteca e os modelos de deteção
- Site aberto com **HTTPS**, obrigatório para aceder à câmara
- [Node.js](https://nodejs.org), apenas para testar a partir do PC

## Testar no telemóvel a partir do PC

1. Ligue o PC e o telemóvel à mesma rede Wi-Fi.
2. Abra o terminal na pasta do projeto e execute:
   ```bash
   npx browser-sync start --server --https --files "*"
   ```
3. No telemóvel, abra `https://SEU_IP:3000`. No Windows, o comando `ipconfig` mostra o IP (Endereço IPv4).
4. Aceite o aviso de segurança. Ele aparece porque o certificado é local.

A página atualiza sozinha quando guardar alterações. Para parar o servidor, use `Ctrl + C`.

## Como usar

1. Toque em **Abrir câmara** e permita o acesso.
2. Aguarde o carregamento dos sensores.
3. Sorria ou faça uma cara triste.
