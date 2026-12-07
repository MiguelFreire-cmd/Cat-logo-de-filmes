# 🎬 Catálogo de Filmes

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-brightgreen?style=for-the-badge)

## 1. Sobre o Projeto

Este projeto foi desenvolvido como parte da minha jornada prática de aprendizado em desenvolvimento front-end, aplicando na prática conceitos fundamentais de estruturação web, tabelas de dados, incorporação de mídia e acessibilidade. Como estudante de Desenvolvimento de Sistemas, meu objetivo com esta aplicação foi consolidar o domínio das tecnologias base da web, construindo uma interface organizada, funcional e acessível sem depender de bibliotecas ou frameworks externos[cite: 7, 8].

---

## 2. O que o Projeto Faz

A aplicação apresenta um **catálogo interativo de lançamentos do cinema**, estruturado de forma tabular para facilitar a leitura e a comparação entre os títulos[cite: 7]. Na página, o usuário encontra:

* **Cabeçalho informativo:** Apresentação direta do propósito da aplicação e das categorias exibidas[cite: 7].
* **Catálogo principal:** Tabela estruturada contendo **cartaz oficial, sinopse completa, trailer incorporado do YouTube, elenco principal, data de estreia, período em cartaz e sinopse narrada em áudio** para os filmes *Jogos Vorazes: Amanhecer na Colheita*, *Os Farofeiros 3* e *Duna: Parte Três*[cite: 7].
* **Seção de Destaque:** Área dedicada no rodapé (`<footer>`) evidenciando o lançamento principal (*Vingadores: Doutor Destino*) com os mesmos recursos multimídia[cite: 7].

---

## 3. Tecnologias e Tomada de Decisão

* **HTML5**
* **CSS3** (`./src/css/style.css`)[cite: 7]

**Por que construir com base nativa?**
Optei por desenvolver este projeto utilizando exclusivamente HTML5 e CSS3 puros para demonstrar domínio real dos fundamentos da web. Ao evitar frameworks neste estágio, garanto um código leve, de carregamento rápido, com zero dependências externas e total controle sobre a estrutura do DOM e a estilização dos elementos.

---

## 4. Boas Práticas (HTML Semântico e aria-label)

Durante o desenvolvimento, priorizei a qualidade estrutural do código pensando tanto em mecanismos de busca (SEO) quanto na experiência de usuários que utilizam tecnologias assistivas:

* **HTML Semântico:** Utilizei tags com significado claro (`<header>`, `<main>`, `<table>`, `<thead>`, `<tbody>`, `<th>`, `<td>` e `<footer>`) para definir a hierarquia real da informação, facilitando a indexação e a manutenção do código[cite: 7].
* **Acessibilidade com `aria-label` e atributos descritivos:** Apliquei o atributo `aria-label` para identificar regiões e elementos para leitores de tela (como o cabeçalho da tabela principal, a tabela de destaque e os frames de vídeo)[cite: 7]. Além disso, todas as imagens possuem textos alternativos (`alt`) descritivos, os `<iframe>` contam com atributos `title` específicos para cada trailer e os players `<audio>` oferecem alternativa sonora às sinopses escritas[cite: 7].

---

## 5. Como Executar Localmente

Para visualizar e testar o projeto na sua máquina, siga os passos abaixo:

1. **Clone o repositório:**
   ```bash
   git clone [https://github.com/MiguelFreire-cmd/display.git](https://github.com/MiguelFreire-cmd/display.git)