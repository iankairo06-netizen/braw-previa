# Prévia do site da Braw Veículos

Prévia demonstrativa feita por Ian Kairo para apresentar à Braw Veículos (Groaíras – CE).
As fotos foram recortadas dos posts do Instagram @braw.veiculos. Preços, km e anos das motos são ilustrativos.

Site estático de um arquivo só (`index.html`), publicado pelo GitHub Pages em https://iankairo06-netizen.github.io/braw-previa/.
`og.jpg` é a imagem que aparece quando o link é colado no WhatsApp.

## Como atualizar o estoque

No `index.html`, procure a lista `MOTOS` no começo do script: cada moto é uma linha.
Para usar uma foto em arquivo, coloque o caminho no campo `foto` (ex.: `"img/titan-160.jpg"`).
WhatsApp, taxa do simulador e prazos ficam no objeto `LOJA`.

Antes de virar o site oficial, remova a linha `<meta name="robots" content="noindex, nofollow">` e os avisos de prévia.
