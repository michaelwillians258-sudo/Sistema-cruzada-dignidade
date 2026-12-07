# Plataforma Institucional – Associação Cruzada pela Dignidade

Portal institucional em página única (*single-page*) desenvolvido como projeto extensionista do curso de Análise e Desenvolvimento de Sistemas (UniEVANGÉLICA) para a **Associação Cruzada pela Dignidade**, em Anápolis – GO.

🔗 **Acesse o site online (GitHub Pages):** https://michaelwillians258-sudo.github.io/Sistema-cruzada-dignidade/

🔗 **Repositório:** https://github.com/michaelwillians258-sudo/Sistema-cruzada-dignidade

---

## 📋 Sobre o Projeto

O sistema apresenta a identidade institucional, os projetos sociais realizados, a rede de parceiros, a localização da entidade e um módulo interativo de apoio financeiro voltado à comunidade.

### Funcionalidades Implementadas (Versão atual – Sprint 04)

- **Navegação Responsiva:** Cabeçalho fixo com menu hambúrguer (`#menu-btn`) adaptado para dispositivos móveis e tablets (`<= 768px`).
- **Apresentação Institucional:** Seções *Início* e *Sobre Nós* detalhando a missão e atuação social da entidade.
- **Catálogo de Ações e Projetos:** Grade responsiva com modais interativos (`<dialog>`) exibindo detalhes das campanhas realizadas.
- **Carrossel de Parceiros:** Exibição contínua das instituições apoiadoras com suporte à redução de movimento (`prefers-reduced-motion`).
- **Módulo de Doações via Pix:**
  - Valores predefinidos + campo de valor personalizado
  - Reconhecimento correto de números decimais (vírgula ou ponto)
  - Validação de valor mínimo (≥ R$ 1,00) com feedback via PopUp
  - Geração dinâmica de **QR Code Pix** e **código Pix Copia e Cola** com a chave oficial da instituição
  - Função de copiar o código Pix com confirmação visual
- **Localização e Contato:** Mapa incorporado via Google Maps e links diretos para Instagram e WhatsApp.

## ⚠️ Limitações Atuais (Escopo MVP)

Por se tratar de uma aplicação estática (*front-end* puro) hospedada no GitHub Pages, o sistema ainda possui as seguintes restrições:

1. **Operação em modo de simulação de pagamento:** Não há servidor *back-end*, banco de dados ou integração com APIs bancárias/PSP para confirmação automática de pagamento. O QR Code e o código Pix são gerados corretamente no front-end, mas a confirmação da transação depende do aplicativo bancário do usuário.
2. **Sem Persistência de Histórico ou Comprovantes:** As simulações de doação e interações do usuário não são armazenadas após o recarregamento da página.
3. **Dependência de Serviços Externos:** O mapa de localização (Google Maps) e os ícones externos dependem de conexão ativa com a internet.

## 🚀 Próximos Passos (Melhorias Futuras)

- Integração com gateway de pagamento real (via backend)
- Painel administrativo para gestão de conteúdos e doações
- Persistência de registros de contribuições
- Melhorias adicionais de acessibilidade e performance

---

## 📌 Histórico de Versões (Tags)

- **`v1.0` (Sprint 01):** Estrutura base em HTML5/CSS3, cabeçalho, seções institucionais e contatos.
- **`v2.0` (Sprint 02):** Inclusão da grade de projetos com modais, carrossel de parceiros e estrutura visual da seção de doações.
- **`v3.0` (Sprint 03):** Correção da responsividade mobile (`menu-btn`), atualização da documentação de escopo simulado e mapeamento de melhorias do `RF04`.
- **Sprint 04 (atual):** 
  - Correção completa do RF04 (reconhecimento de decimais + validação)
  - Implementação da geração dinâmica de QR Code e Pix Copia e Cola (RF04 + RF05)
  - Inserção da chave e código Pix oficiais da instituição (RF03)
  - Ajustes de estilização da barra de rolagem (RNF02)

> ⚠️ **Nota de Escopo:** Este projeto é um MVP (*Minimum Viable Product*) estático hospedado no GitHub Pages. A geração do Pix é funcional no front-end, porém ainda não há confirmação automática de pagamento junto a instituições financeiras.

---

## 🛠️ Tecnologias Utilizadas

- **HTML5** (estrutura semântica e modal nativo `<dialog>`)
- **CSS3** (variáveis CSS, Flexbox, CSS Grid, animações e *Media Queries* para responsividade mobile)
- **JavaScript Vanilla** (controle do menu mobile, alternância de abas, seleção/validação de valores, geração de Pix e cópia para área de transferência)
- **Git & GitHub Pages** (controle de versão por tags e hospedagem estática)
- **Trello** (gestão ágil do backlog, sprints e rastreamento de bugs)
- **Inteligência Artificial** (utilizada como apoio durante o desenvolvimento, auxiliando na análise e na correção do código)

---

## 📁 Estrutura de Arquivos

```text
Sistema-cruzada-dignidade/
├── index.html
├── style.css
├── script.js
├── images/
└── README.md
```
Projeto acadêmico extensionista — Associação Cruzada pela Dignidade.
