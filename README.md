🎬 Catálogo de Filmes

Projeto desenvolvido com o objetivo de praticar e aprofundar conhecimentos em HTML5 e CSS3, focando na estruturação semântica de tabelas (<table>), incorporação de mídia externa (<iframe> e <audio>) e boas práticas de acessibilidade na web.

📋 Sobre o Projeto

A aplicação consiste em uma página web responsiva que exibe uma lista de lançamentos cinematográficos futuros, apresentando informações detalhadas sobre cada obra, além de uma seção especial no rodapé dedicada ao Filme em Destaque.

Funcionalidades e Recursos

Tabela Principal de Lançamentos: Organização clara contendo cartaz, sinopse, trailer oficial, elenco principal, data de estreia, status de exibição e audiodescrição da sinopse.

Mídia Integrada: Trailers incorporados diretamente do YouTube via <iframe> e players nativos de áudio (<audio>) para acessibilidade.

Filme em Destaque: Seção dedicada no rodapé (<footer>) destacando o lançamento principal.

Acessibilidade: Uso de atributos aria-label e textos alternativos (alt) descritivos nas imagens.

🎥 Filmes no Catálogo

Jogos Vorazes: Amanhecer na Colheita (Estreia: 19 de novembro de 2026)

Os Farofeiros 3 (Estreia: 5 de novembro de 2026)

Duna: Parte Três (Estreia: 17 de dezembro de 2026)

Vingadores: Doutor Destino (Filme em Destaque — Estreia: 16 de dezembro de 2026)

🛠️ Tecnologias Utilizadas

HTML5: Estruturação semântica (<header>, <main>, <table>, <footer>, <iframe>, <audio>).

CSS3: Estilização, layout e responsividade dos elementos da tabela.

📁 Estrutura de Pastas

📦 catalogo-de-filmes
 ┣ 📂 src
 ┃ ┣ 📂 audio
 ┃ ┃ ┣ 📜 audio_sinopse_duna.mp3
 ┃ ┃ ┣ 📜 audio_sinopse_farofeiros.mp3
 ┃ ┃ ┣ 📜 audio_sinopse_jogos_vorazes.mp3
 ┃ ┃ ┗ 📜 sinopse_vingadores.mp3
 ┃ ┣ 📂 css
 ┃ ┃ ┗ 📜 style.css
 ┃ ┗ 📂 img
 ┃   ┣ 📜 Duna_poster.jpg
 ┃   ┣ 📜 Jogos_Vorazes_poster.jpg
 ┃   ┣ 📜 Os_farofeiros_poster.jpg
 ┃   ┗ 📜 Vingadores_poster.webp
 ┣ 📜 package.json
 ┣ 📜 projeto_catalogo.html
 ┗ 📜 README.md


🚀 Como Executar o Projeto

Faça o clone deste repositório:

git clone https://github.com/MiguelFreire-cmd/display.git


Acesse a pasta do projeto:

cd display


Abra o arquivo projeto_catalogo.html diretamente no seu navegador de preferência (ou utilize a extensão Live Server no VS Code).

👨‍💻 Autor

Desenvolvido por Freire — GitHub

📄 Licença

Este projeto está sob a licença ISC.
