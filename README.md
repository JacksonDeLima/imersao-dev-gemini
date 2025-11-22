# Base de Conhecimento Tech

Uma interface de busca simples e elegante para explorar uma coleção de linguagens de programação, frameworks e outras tecnologias. Este projeto foi desenvolvido como uma prática de manipulação do DOM com JavaScript, consumo de dados de um arquivo JSON e criação de uma interface responsiva com HTML e CSS.

## 🚀 Funcionalidades

*   **Visualização de Cards:** Exibe as tecnologias em um layout de lista, cada uma contendo nome, ano de criação, descrição e um link para saber mais.
*   **Busca Dinâmica:** Permite ao usuário buscar por termos específicos. A busca filtra os resultados com base no nome e na descrição das tecnologias.
*   **Interface Responsiva:** O design se adapta a diferentes tamanhos de tela, de desktops a dispositivos móveis, garantindo uma boa experiência de usuário.
*   **Dados Locais:** As informações são carregadas de forma assíncrona a partir de um arquivo `data.json`, facilitando a adição ou modificação de novas tecnologias sem alterar o código principal.

## 🛠️ Tecnologias Utilizadas

*   **HTML5:** Para a estrutura semântica da página.
*   **CSS3:** Para a estilização, utilizando:
    *   **Flexbox** para o layout.
    *   **Variáveis CSS** para um tema escuro e de fácil manutenção.
    *   **Media Queries** para garantir a responsividade em diferentes dispositivos.
*   **JavaScript (ES6+):** Para a lógica da aplicação, incluindo:
    *   A API `fetch` para buscar dados do arquivo JSON de forma assíncrona (`async/await`).
    *   Manipulação do DOM para criar e renderizar os cards de tecnologia dinamicamente.
    *   Implementação da lógica de filtro para a funcionalidade de busca.

## 📂 Estrutura do Projeto

```
/
├── index.html      # Arquivo principal da estrutura HTML
├── style.css       # Folha de estilos para a aplicação
├── script.js       # Código JavaScript com a lógica da aplicação
└── data.json       # Arquivo com os dados das tecnologias
```

## ⚙️ Como Executar

Como o projeto utiliza a API `fetch` para carregar o arquivo `data.json`, ele precisa ser executado a partir de um servidor web local para evitar erros de política de segurança (CORS).

1.  Clone este repositório:
    ```bash
    git clone https://github.com/seu-usuario/seu-repositorio.git
    ```
2.  Navegue até o diretório do projeto:
    ```bash
    cd seu-repositorio
    ```
3.  Inicie um servidor local. Uma maneira fácil de fazer isso é com a extensão **Live Server** do VS Code.
    *   Instale a extensão "Live Server" no VS Code.
    *   Clique com o botão direito no arquivo `index.html` e selecione "Open with Live Server".

4.  Abra seu navegador e acesse o endereço fornecido pelo Live Server (geralmente `http://127.0.0.1:5500`).

---
_Projeto desenvolvido como parte da Imersão Dev da Alura._