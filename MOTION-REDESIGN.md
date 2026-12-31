# Redesign de movimento — Tomás Silva Digital

Foi adicionada uma camada visual independente para dar mais profundidade e movimento ao website, mantendo a identidade visual existente (preto, branco e vermelho).

## Efeitos incluídos
- Revelação progressiva de títulos, cartões e secções ao entrar no ecrã.
- Realce de gradiente animado em palavras de destaque.
- Cubos geométricos 3D decorativos na área principal.
- Iluminação ambiente subtil que acompanha o ponteiro em dispositivos com rato.
- Interações hover com elevação, zoom e brilho em cartões, imagens e botões.
- Respeito pela preferência `prefers-reduced-motion` e desativação de efeitos não essenciais em ecrãs táteis.

Os efeitos são aplicados por `css/motion-premium.css` e `js/motion-premium.js`, sem bibliotecas JavaScript adicionais. A camada não substitui nem altera os conteúdos comerciais, formulários, analytics ou mecanismos de consentimento existentes.

## Verificações recomendadas antes da publicação
- Testar cada página em computador e telemóvel.
- Testar navegação por teclado e foco visível.
- Confirmar a experiência com a opção de sistema “reduzir movimento”.
- Verificar o carregamento das imagens e os formulários reais.
