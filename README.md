
# Lah em Casa 🗝️

Site institucional do **Lah em Casa**, uma marca de nail design que oferece atendimento personalizado no conforto da casa das clientes.

O projeto foi desenvolvido para apresentar a identidade da marca, divulgar os serviços, compartilhar inspirações de unhas e facilitar o contato para solicitação de atendimentos.

🌐 **Acesse o site:** https://lahemcasa.com.br

---

## ✨ Funcionalidades

- **Página inicial:** apresentação da marca e destaques do site.
- **Sobre mim:** apresentação da profissional e da proposta da Lah em Casa.
- **Cuidados:** informações sobre cuidados com as unhas e biossegurança.
- **Inspirações:** galeria de referências de nail design integrada à API do Pinterest, com filtros por categorias.
- **Atendimento:** página para facilitar o contato e a solicitação de atendimento.
- **Política de privacidade:** informações sobre privacidade e utilização de dados.
- **Layout responsivo:** adaptação para diferentes tamanhos de tela.

## 🛠️ Tecnologias utilizadas

- React
- JavaScript
- Vite
- Tailwind CSS
- React Router DOM
- Netlify Functions
- Pinterest API v5

## 🔗 Integração com Pinterest

A galeria de inspirações utiliza a API do Pinterest para consultar pastas e imagens e exibi-las dinamicamente no site.

A integração é realizada por meio de funções serverless do Netlify, responsáveis por realizar as requisições à API de forma segura.

O token de acesso é armazenado em variável de ambiente (`PINTEREST_ACCESS_TOKEN`), evitando sua exposição no código-fonte.

## 📁 Estrutura do projeto

```text
lah-em-casa/
├── netlify/
│   └── functions/
│       ├── pinterest-conta.js
│       ├── pinterest-estacao.js
│       ├── pinterest-inspiracoes.js
│       ├── pinterest-pastas.js
│       └── pinterest-pins.js
├── public/
├── src/
│   ├── components/
│   ├── pages/
│   ├── App.css
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── index.html
├── netlify.toml
├── package.json
└── vite.config.js
```

## 💻 Como executar o projeto localmente

### Pré-requisitos

- Node.js
- npm
- Git

### 1. Clone o repositório

```bash
git clone https://github.com/SEU-USUARIO/lah-em-casa.git
```

### 2. Acesse a pasta do projeto

```bash
cd lah-em-casa
```

### 3. Instale as dependências

```bash
npm install
```

### 4. Configure as variáveis de ambiente

Para utilizar a integração com o Pinterest, configure a variável `PINTEREST_ACCESS_TOKEN` no ambiente do Netlify.

Não compartilhe ou envie seu token para o repositório.

### 5. Execute o projeto

```bash
npm run dev
```

O Vite disponibilizará um endereço local para acessar o site pelo navegador.

## 🚀 Build de produção

Para gerar a versão de produção:

```bash
npm run build
```

Para visualizar a versão gerada localmente:

```bash
npm run preview
```

## 🌐 Deploy

O projeto está hospedado na Netlify, com deploy automatizado e utilização de Netlify Functions para a integração com o Pinterest.

**Site:** https://lahemcasa.com.br
## 🎥 Demonstração

https://github.com/user-attachments/assets/d3a7b460-e0a4-43bc-99ae-bd918175e7af









