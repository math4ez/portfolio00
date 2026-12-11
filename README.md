# portfolio00 — Primeiro Portfólio

Primeiro site de portfólio do Matheus Brasil, criado em **2023** e com última atualização em **março de 2025**. É um projeto de início de carreira: página única em HTML, CSS e JavaScript, com efeito de texto digitado, seção "Sobre mim" e cartões dos primeiros projetos.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

> Hoje o portfólio principal é o [Portfolio-PRINCIPAL](https://github.com/math4ez/Portfolio-PRINCIPAL). Este repositório fica como registro do primeiro portfólio.

## Demo

- **Ver online:** <https://math4ez.github.io/portfolio00/>

## Prints

![Página inicial](docs/screenshots/inicio.png)

![Seção de projetos](docs/screenshots/projetos.png)

## O que tem na página

- **Efeito de máquina de escrever** no título: digita "Matheus Brasil" e depois "Aspiring Developer & Content Creator".
- **Sobre mim:** apresentação pessoal, com destaque para comunicação, música e trabalho em equipe.
- **Projetos (4 cartões):** Jogo da Memória, 1° Portfólio, SoundPad e Tela de Login — cada um com as linguagens usadas, uma imagem e um link para a demo.
- **Redes sociais** no topo (GitHub, LinkedIn, Facebook e Instagram) e botão de **Contato** por e-mail.
- **Animação de revelação** das seções ao rolar a página.

## Tecnologias

- **HTML, CSS e JavaScript puros** — sem frameworks e sem build.
- Fonte **Roboto Mono** (Google Fonts).
- Ícones **Font Awesome** (kit via CDN).

## Como rodar localmente

```bash
git clone https://github.com/math4ez/portfolio00.git
cd portfolio00
python3 -m http.server 8000
```

Depois abra <http://localhost:8000> no navegador. Também dá para abrir o `index.html` direto no navegador. É preciso estar online: a fonte e os ícones vêm de serviços externos.

## Estrutura de arquivos

```text
portfolio00/
├── README.md
├── index.html            # página única: título, sobre, projetos, contato
├── css/
│   └── style.css         # layout, cartões, animações de revelação
├── javascript/
│   └── main.js           # efeito de digitação e revelação ao rolar
└── images/
    ├── login.png         # miniatura do projeto Tela de Login
    ├── memoria.png       # miniatura do projeto Jogo da Memória
    ├── portfolio.png     # miniatura do projeto 1° Portfólio
    └── soundpad.png      # miniatura do projeto SoundPad
```

## Limitações e observações

- É um projeto de aprendizado de 2023; o conteúdo (textos e projetos) está desatualizado em relação ao perfil atual.
- Os links dos 4 projetos apontam para as demos hospedadas em outros repositórios do GitHub Pages — se alguma demo sair do ar, o link quebra.
- Os textos da página misturam português ("Sobre mim") e inglês (subtítulo "Aspiring Developer & Content Creator").
- O repositório não tem arquivo de licença, testes automatizados nem sistema de build.

## Licença

© 2026 Matheus Brasil. Todos os direitos reservados. Este código é disponibilizado apenas para visualização no portfólio; não é permitido copiar, usar, modificar ou redistribuir sem autorização prévia.
