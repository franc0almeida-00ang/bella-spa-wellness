# Bella Spa & Wellness

Website institucional de página única para a Bella Spa & Wellness, day spa em Recife/PE. Construído em HTML, CSS e JavaScript puros — sem frameworks, sem build tools, sem npm.

## Estrutura

```
bella-spa-wellness/
├── index.html        # Marcação semântica de todas as seções
├── css/
│   └── style.css     # Tema claro pastel via CSS custom properties, layout responsivo
├── js/
│   └── script.js     # Header no scroll, menu mobile, scroll-reveal, contadores animados, formulário de contato
└── README.md
```

## Como rodar localmente

Não é necessário instalar nada. Basta subir um servidor estático simples a partir da pasta do projeto:

```bash
cd bella-spa-wellness
python3 -m http.server 8209
```

Depois acesse `http://localhost:8209` no navegador.

## Notas técnicas

- Tema claro em tons pastel (rose gold + lilás), tipografia `Cormorant Garamond` (títulos) + `Jost` (corpo).
- Menu mobile com painel deslizante abaixo de ~860px de largura.
- Contadores animados via `requestAnimationFrame` + `IntersectionObserver`, disparando uma única vez.
- Animações de revelação ao rolar a página via atributo `[data-aos]` + `IntersectionObserver`.
- Botão flutuante do WhatsApp fixo no canto inferior direito.
- Formulário de contato é apenas demonstrativo (client-side): previne o envio padrão, exibe mensagem de sucesso e limpa os campos — não há backend real.
