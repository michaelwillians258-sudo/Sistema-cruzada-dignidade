# Plataforma Institucional – Associação Cruzada pela Dignidade

Portal institucional em página única (*single-page*) desenvolvido como projeto extensionista do curso de Análise e Desenvolvimento de Sistemas (UniEVANGÉLICA) para a **Associação Cruzada pela Dignidade**, em Anápolis – GO.

🔗 **Acesse o site online (GitHub Pages):** https://michaelwillians258-sudo.github.io/Sistema-cruzada-dignidade/

🔗 **Repositório:** https://github.com/michaelwillians258-sudo/Sistema-cruzada-dignidade

---

## 📋 Sobre o Projeto

O sistema apresenta a identidade institucional, os projetos sociais realizados, a rede de parceiros, a localização da entidade e um módulo interativo de apoio financeiro voltado à comunidade.

## ✨ Funcionalidades

- **Apresentação institucional:** seções Início e Sobre com informações da Associação e sua atuação.
- **Projetos sociais:** apresentação das ações em cards com conteúdos complementares em janelas modais.
- **Parcerias e contato:** áreas para apresentar parceiros, localização e canais de contato.
- **Doações via Pix:** QR Code para contribuição de valor livre e geração de QR Code e código Pix Copia e Cola com base no valor informado.
- **Cópia do código Pix:** ação para copiar o código e utilizá-lo no aplicativo bancário.
- **Navegação adaptável:** menu e conteúdo organizados para diferentes larguras de tela.

## 💸 Como funciona o Pix

O site monta no navegador os dados do Pix e gera o QR Code conforme o valor digitado. A pessoa pode copiar o código ou escanear o QR no aplicativo do banco e revisar os dados antes de concluir a operação. O pagamento acontece no aplicativo bancário; o site não recebe confirmação da transação.

O recurso de valor livre permite que a pessoa informe o valor diretamente no banco. Para valores personalizados, o código é gerado para o valor informado na página.

## 🛠️ Atualizações do Sprint 4.0

- Corrigido o tratamento do valor decimal no campo de doação.
- Implementada a geração dinâmica do payload Pix, do QR Code e do código Copia e Cola para o valor informado.
- Atualizadas partes da interface, incluindo a página inicial, contraste, barra de rolagem e organização das imagens.
- Adicionado um `index.html` na raiz do repositório para encaminhar o acesso do GitHub Pages ao site, que permanece dentro da pasta `Sistema-cruzada-dignidade-main`.
- Movido este README para a raiz para que a documentação apareça ao abrir o repositório.

## 🌐 Publicação no GitHub Pages

O GitHub Pages publica a branch `main` a partir da pasta raiz (`/(root)`). O arquivo `index.html` da raiz encaminha para `Sistema-cruzada-dignidade-main/index.html`, onde está a página principal. As alterações enviadas à branch `main` iniciam uma nova publicação pelo fluxo `pages build and deployment`.

- **Página publicada:** https://michaelwillians258-sudo.github.io/Sistema-cruzada-dignidade/
- **Arquivo de entrada do site:** [`Sistema-cruzada-dignidade-main/index.html`](Sistema-cruzada-dignidade-main/index.html)
- **Encaminhamento da raiz:** [`index.html`](index.html)

## ⚠️ Limitações conhecidas

- O site é estático e não possui servidor, banco de dados ou integração com instituição financeira/PSP.
- O site não processa pagamentos, não confirma doações e não mantém histórico de doadores, transações ou comprovantes.
- O limite máximo do valor personalizado ainda deve ser definido e validado de forma adequada com a instituição.
- A validação em dispositivos físicos, navegadores diferentes e o critério de carregamento em até 3 segundos precisam de evidências de teste completas antes de serem declarados como aprovados.
- Recursos externos, como mapa e ícones, dependem da conexão e da disponibilidade dos respectivos serviços.

## 🔭 Próximos passos

- Definir com a instituição um limite máximo de doação e mensagens claras para valores inválidos.
- Testar o QR Code e o Pix Copia e Cola em diferentes aplicativos bancários, sem confundir a leitura do código com a confirmação do pagamento.
- Completar os testes de responsividade, navegadores e desempenho e registrar os resultados.
- Manter README, relatório, código e quadro de tarefas sincronizados com as próximas versões.
- Avaliar integração de pagamento somente se houver necessidade e aprovação institucional.

## 📁 Estrutura do repositório

```text
Sistema-cruzada-dignidade/
├── README.md                              # Esta documentação, na raiz do repositório
├── index.html                             # Encaminha para a página principal
└── Sistema-cruzada-dignidade-main/
    ├── imagens/                           # Imagens utilizadas pelo portal
    ├── index.html                         # Página principal do site
    ├── qrcode.min.js                      # Biblioteca para geração do QR Code
    ├── style.css                          # Estilos e regras de layout
    └── Relatorio.txt                      # Registro complementar do projeto
```

## 🧰 Tecnologias e ferramentas

- HTML5
- CSS3
- JavaScript
- Biblioteca QRCode.js
- GitHub para controle de versão e GitHub Pages para hospedagem estática
- Trello para organização das tarefas e sprints

## 🗂️ Histórico resumido

- **Sprint 1:** estrutura inicial e conteúdo institucional.
- **Sprint 2:** projetos, parceiros, modais e área de doações.
- **Sprint 3:** melhorias de navegação e responsividade.
- **Sprint 4.0:** correção de valores decimais, geração dinâmica do Pix e ajustes visuais.
- **Publicação:** correção do caminho de entrada do GitHub Pages e confirmação de que o site está acessível.
- **Documentação:** README transferido para a raiz do repositório.

---

Projeto acadêmico extensionista — Associação Cruzada pela Dignidade.
