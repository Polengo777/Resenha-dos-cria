# Resenha dos Crias - Website

Este é o código-fonte do site oficial para o mapa "Resenha dos Crias" no Roblox.

## 🚀 Começando

1.  **Clone o repositório:**
    ```bash
    git clone <url-do-repositorio>
    ```
2.  **Abra `index.html`** no seu navegador para visualizar o site.

## 🎨 Customização

### Imagens

-   **Logo:** Substitua o arquivo `assets/logo.png` pelo seu.
-   **Imagens do Mapa:** Adicione ou substitua as imagens na pasta `assets/`. Os nomes `map-1.jpg`, `map-2.jpg`, etc., são usados como padrão. Atualize os caminhos no `index.html` se necessário.

### Textos e Links

-   Todos os textos, preços e links (incluindo o do Discord) podem ser editados diretamente no arquivo `index.html`.

## ⚙️ Backend (Placeholder)

Os formulários de contato e negociação enviam dados para um endpoint `/api/submit` (atualmente simulado no `js/main.js`).

Para um backend real, você precisará configurar um servidor (ex: Node.js com Express, ou uma serverless function) que aceite requisições POST em `/api/submit`. O servidor deve ser capaz de processar um corpo de requisição em formato JSON com os seguintes campos:

-   **Formulário de Negociação:** `product`, `name`, `discord`, `offer`
-   **Formulário de Contato:** `name`, `email`, `message`

Após receber os dados, você pode, por exemplo, enviar uma notificação para um canal específico no seu Discord usando um webhook.