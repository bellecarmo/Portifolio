# Portfólio de Isabelle Carmo Lima

Portfólio pessoal de Isabelle Carmo Lima, estudante de Cinema e Audiovisual e técnica em Programação de Jogos Digitais. O site reúne uma apresentação pessoal, formação, habilidades, trabalhos audiovisuais e formas de contato.

## Visão geral

O portfólio foi construído como um site estático, sem framework ou etapa de compilação. A identidade visual remete a cadernos, papel pautado, recortes e anotações, com tipografia serifada e detalhes em roxo e azul.

O site inclui:

- Layout responsivo para telas grandes e dispositivos móveis.
- Conteúdo em português e inglês, com seletor de idioma.
- Menu de navegação para as seções Sobre, Formação, Habilidades, Trabalhos e Contato.
- Interações visuais com estrelas ao clicar na foto de perfil e na Polaroid.
- Menu de contato junto à foto de perfil.
- Incorporações de vídeos do YouTube.
- Galeria sequencial de fotos do projeto “Café da Manhã”, com botões para avançar e voltar.
- Links de email e Instagram.

## Tecnologias

- HTML5 para a estrutura e o conteúdo.
- CSS3 para o layout, a identidade visual, as animações e os estilos responsivos.
- JavaScript sem dependências para interações, galerias e alternância de idioma.
- Google Fonts para as famílias DM Sans e Playfair Display.
- YouTube para os players dos projetos em vídeo.

## Estrutura do projeto

```text
.
├── index.html                 # Conteúdo e estrutura das seções
├── style.css                  # Estilos, responsividade e animações
├── script.js                  # Idiomas, navegação, efeitos e galerias
├── fotominha.jpg              # Foto usada no menu do cabeçalho
├── IMG-20260912-WA0152~2.jpg  # Foto principal da Polaroid
├── IMG_2758.jpg ... IMG_2849.jpg
│                              # Fotos da galeria Café da Manhã
├── 1.png ... 21.png           # Imagens numeradas incluídas no projeto
├── cybershot-camera.svg       # Ilustração vetorial de câmera
└── crt-tv.svg                 # Ilustração vetorial de televisão
```

Os arquivos de imagem são carregados por caminhos relativos. Mantenha-os na pasta do site, com os mesmos nomes e letras maiúsculas ou minúsculas, para que continuem aparecendo corretamente.

## Executar localmente

Não é necessário instalar dependências. Abra `index.html` no navegador ou inicie um servidor local na pasta do projeto.

Com Python:

```bash
python -m http.server 8000
```

Depois, acesse [http://localhost:8000](http://localhost:8000).

Um servidor local é útil para conferir o comportamento dos vídeos incorporados e dos caminhos das imagens antes de publicar.

## Publicar

Como o projeto é estático, pode ser hospedado em serviços que publiquem arquivos HTML, CSS, JavaScript e imagens, como GitHub Pages, Netlify ou Vercel. Publique o conteúdo desta pasta mantendo os arquivos de mídia junto ao `index.html`.

As fontes do Google Fonts e os vídeos incorporados dependem de conexão com a internet. O restante da página é servido a partir dos arquivos do próprio projeto.

## Atualizar conteúdo

- Edite o texto e a estrutura das seções em `index.html`.
- Ajuste cores, tipografia, espaçamento e comportamento em telas menores em `style.css`.
- Atualize interações, navegação e itens das galerias em `script.js`.
- O seletor de idioma usa os objetos de tradução `pt` e `en` no início de `script.js`. Ao criar ou renomear elementos com `data-i18n` em `index.html`, mantenha a chave correspondente nos dois idiomas.
- Para trocar as fotos da galeria “Café da Manhã”, atualize a lista `breakfastPhotos` em `script.js` e confira se cada arquivo existe na pasta publicada.
- Para trocar a foto principal, altere o caminho de `IMG-20260912-WA0152~2.jpg` no elemento correspondente de `index.html`.

## Contato

- Email: [bellecarmoolima@gmail.com](mailto:bellecarmoolima@gmail.com)
- Instagram: [@isabelleclma](https://www.instagram.com/isabelleclma/)
