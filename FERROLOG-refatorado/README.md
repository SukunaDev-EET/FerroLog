# FERROLOG

Site acadêmico sobre operações de terminais ferroviários e integração logística. O conteúdo foi organizado para complementar a apresentação do TCC com fluxos operacionais e uma maquete didática interativa.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub e envie para a raiz todos os arquivos e pastas deste projeto, mantendo a estrutura original.
2. No repositório, abra **Settings → Pages**.
3. Em **Build and deployment**, selecione **Deploy from a branch**.
4. Escolha a branch publicada (por exemplo, `main`) e a pasta **/(root)**; salve.
5. Aguarde o endereço indicado pelo GitHub Pages e confira a página inicial, a página `Segunda-pagina/segunda.html` e a maquete.

O projeto é estático: não requer etapa de compilação. Preserve as pastas `img`, `maquete` e `Segunda-pagina`, pois as páginas usam caminhos relativos para carregar imagens, estilos e o modelo 3D. A maquete funciona no navegador; suas proporções e operações são ilustrativas, não um projeto de engenharia.

## Estrutura

- `index.html`: apresentação FERROLOG, fluxo operacional, integração e casos ilustrativos.
- `Segunda-pagina/segunda.html`: guia prático complementar sobre coordenação do terminal.
- `maquete/maquete_ferroviaria_interativa.html`: visualizador interativo da maquete.
- `style.css`, `javascript.js`: estilos e interações da página principal.
