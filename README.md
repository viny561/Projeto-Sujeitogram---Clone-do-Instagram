## 📝 Sujeitogram - Landing Page (Login e Cadastro)

Este projeto é uma simulação da interface de login e cadastro de uma rede social, inspirada no layout do Instagram, desenvolvida puramente com **HTML5** e **CSS3** (incluindo responsividade). O nome do projeto é **Sujeitogram**.

### 🚀 Tecnologias Utilizadas

O projeto utiliza apenas as tecnologias fundamentais para a criação de páginas web estáticas:

* **HTML5:** Estrutura e marcação do conteúdo.
* **CSS3:** Estilização, layout e responsividade.

### 💻 Páginas do Projeto

#### 1. Página de Login (`index.html`)

Simula a tela de login, apresentando:

* **Layout de Duas Colunas (Desktop):** Uma coluna com uma imagem de celular (em `.column left`) e outra com os formulários.
* **Painel de Login (`.login-painel`):** Contém o logo, o formulário para `Telefone, usuário ou e-mail` e `Senha`, e o botão **Entrar**.
* **Painel Informativo (`.infobox`):** Link para **Cadastre-se**.
* **Painel de Aplicativo (`.get-app-painel`):** Botões para baixar o aplicativo nas lojas (AppStore e GooglePlay).
* **Rodapé (`footer`):** Links de navegação e informações de direitos autorais (`@ 2025 Sujeitogram`).

#### 2. Página de Cadastro (`signup.html`)

Simula a tela de criação de nova conta, apresentando:

* **Mensagem de Incentivo (`.message`):** "Cadastre-se para ver fotos e vídeos dos seus amigos".
* **Botão de Ação (`.cta-button`):** Para `Entrar com Facebook`.
* **Divisor de Opções (`.divisor-container`):** Linha com o texto "ou".
* **Formulário de Cadastro:** Campos para `Número do celular ou e-mail`, `Nome completo`, `Nome do usuário` e `Senha`.
* **Painel Informativo (`.infobox`):** Link para **Conecte-se** (voltar para o login).
* **Painéis de App e Rodapé:** Semelhantes à página de login.

### 📱 Responsividade

O projeto foi construído pensando em diferentes tamanhos de tela, utilizando *media queries* no `style.css`:

* **Layout para Telas Maiores (>= 850px):** O layout de duas colunas é exibido na página de login (`index.html`).
* **Layout para Tablets/Telas Médias (<= 850px):**
    * A coluna da esquerda (imagem do celular) é **ocultada** (`.left { display: none; }`).
    * O container principal (`#container`) se torna mais estreito.
* **Layout para Smartphones (<= 560px):**
    * Os campos de formulário (`input`) se ajustam, ocupando **85%** da largura do painel, garantindo uma boa visualização em telas menores.

### 🎨 Paleta de Cores (Definida com Variáveis CSS)

O projeto utiliza variáveis CSS, facilitando a manutenção e padronização da marca:

| Variável | Valor | Descrição |
| :--- | :--- | :--- |
| `--background` | `#FAFAFA` | Fundo principal da página (cinza claro). |
| `--white` | `#FFFFFF` | Branco (usado no fundo dos painéis de login/info). |
| `--black` | `#000000` | Preto. |
| `--button-primary` | `#3C96ED` | Azul primário (cor dos botões e links). |
| `--border-primary` | `#E6E6E6` | Cor da borda (cinza muito claro). |

### ✨ Como Visualizar

1.  Clone ou baixe o repositório.
2.  Abra o arquivo `index.html` ou `signup.html` em seu navegador.
3.  (Opcional) Redimensione a janela do navegador ou use as Ferramentas do Desenvolvedor para testar a responsividade do layout.