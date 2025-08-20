# Hello World com Apache no Docker

Este projeto demonstra como executar uma aplicação web simples em **HTML puro** dentro de um **container Apache**, utilizando **Docker Compose**.

---

## 📂 Estrutura do Projeto

```

docker-desafio-dio/
│
├── docker-compose.yml
└── html/
    └── index.html

````

- `html/index.html` → Arquivo HTML da aplicação (Hello World).
- `docker-compose.yml` → Configura o container Apache e mapeia a pasta HTML.

---

## 🛠️ Pré-requisitos

- Docker e Docker Compose instalados no seu computador.
- Conhecimento básico de HTML.
- Navegador web.

---

## 🚀 Como Executar

1. Abra o terminal e navegue até a pasta do projeto:

`````bash
cd docker-desafio-dio
``````

2. Suba o container com Docker Compose:

`````bash
docker-compose up -d
`````

3. Abra o navegador e acesse:

`````
http://localhost:8080
`````

Você verá a mensagem **Hello World!** exibida pelo Apache.

---

## ⚙️ Explicação

* `image: httpd:latest` → Utiliza a imagem oficial do Apache.
* `ports: "8080:80"` → Mapeia a porta do container (80) para a porta local (8080).
* `volumes: ./html:/usr/local/apache2/htdocs/` → Sincroniza a pasta local com o diretório padrão do Apache dentro do container, permitindo alterações em tempo real.

---

## 📝 Personalização

Você pode:

* Substituir `index.html` por uma página web completa com HTML, CSS e JS.
* Adicionar múltiplos arquivos HTML e diretórios para criar um site completo.
* Alterar a porta do Apache no `docker-compose.yml` conforme necessário.

---

## 🔗 Referências

* [Apache HTTP Server Docker Hub](https://hub.docker.com/_/httpd)
* [Documentação Docker Compose](https://docs.docker.com/compose/)

---

Feito por Ellizeu Sena