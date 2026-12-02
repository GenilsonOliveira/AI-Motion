# Efeitos e implementação em Remotion

Escolha pelo papel do movimento. Os valores abaixo são pontos de partida para testes de timing. Adapte à distância percorrida, densidade da leitura, cadência da fala e resolução.

## Entradas

| Termo | Uso e implementação |
| --- | --- |
| Fade in | Apresente uma camada sem deslocar a atenção espacial. Anime opacidade de 0 a 1 com clamp. Comece testando 0,12–0,25 s em uma entrada curta. |
| Slide in | Mostre origem e relação espacial. Anime translate no eixo do fluxo, com desaceleração ao chegar. Para texto, experimente um deslocamento pequeno em relação à altura da linha. |
| Scale in | Faça um objeto ou estado ganhar protagonismo. Defina a origem no alvo, botão ou centro da peça. Interpole escala a 1 mantendo a linha de base dos outros elementos. |
| Pop in | Dê feedback com chegada rápida e acomodação leve. Use 3 keyframes, por exemplo 0,9 → 1,05 → 1, ou uma mola amortecida. Reserve para alvos que comportam um acento. |
| Blur in | Separe entrada de leitura. Anime o blur a zero rapidamente e mantenha o texto nítido no trecho de retenção. Para simular velocidade de passagem, prefira desfoque direcional à perda de nitidez global. |
| Stagger | Revele um grupo pela sua hierarquia. Calcule um frame local por item, por exemplo `frame - i * intervalo`. Teste 0,06–0,12 s entre itens curtos e compacte o intervalo em listas longas. Preserve agrupamento e ordem semântica. |

## Movimento e ritmo

| Termo | Uso e implementação |
| --- | --- |
| Ease in-out | Use em uma troca de estado com começo e fim controlados. Escolha uma Bézier com aceleração e desaceleração. Modifique a curva de uma propriedade por vez até entender sua contribuição. |
| Spring | Dê resposta orgânica a um controle ou objeto. Use `spring({frame, fps, config})` e ajuste amortecimento, massa e rigidez. Confira o tempo de acomodação antes do corte. |
| Bounce | Use quando há contato e retorno visível. Defina extremos decrescentes e um plano de contato. Funciona para uma peça física ou gesto lúdico que pede impacto. |
| Overshoot | Passe ligeiramente do destino e retorne uma vez. Use keyframe adicional ou mola com pouco rebote. Separe de bounce, que pressupõe contato e novos retornos. |
| Elastic | Faça alongamento e recuperação com amplitudes decrescentes. Preserve a área aparente se o objeto pede squash e stretch. Mantenha texto e logos legíveis no estado final. |
| Loop | Use fase periódica para atividade, espera ou ambiente. Faça início e fim casarem no valor e na direção desejada. Feche no evento da cena e teste a emenda fazendo seek. |

## Texto e números

| Termo | Uso e implementação |
| --- | --- |
| Typewriter | Revele caracteres quando a ideia é digitação. Conte grafemas com `Intl.Segmenter` para acentos compostos e emoji. Reserve a largura final para evitar reflow. |
| Word by word | Revele ou realce em unidades de sentido usando tempos de palavras. Preserve espaços e quebras. Para fala rápida, agrupe palavras pequenas na mesma unidade de leitura. |
| Text reveal | Revele linhas inteiras com clipping ou máscara, animando translate dentro de um contêiner de layout fixo. Dê folga a ascendentes, descendentes e acentos. |
| Kinetic type | Use escala, orientação, posição e peso para fazer a tipografia materializar uma ideia. Planeje quebras e pivôs. Reserve o movimento mais forte à palavra focal. |
| Count up | Interpole o dado e formate com locale, unidade e precisão. Use dígitos tabulares e uma caixa estável. Arredonde só a exibição. Pare no total exato e deixe visível. |
| Highlight sweep | Passe o acento por trás ou por cima do trecho especificado usando máscara ou faixa. Preserve contraste e alinhe o ponto de chegada à palavra importante. |

## Formas e transições

| Termo | Uso e implementação |
| --- | --- |
| Draw-on | Trace linha, seta, contorno ou gráfico. Use `pathLength={1}` com dash e offset normalizados para um SVG simples. Verifique a origem do traço. Use utilitários de caminho quando precisar seguir coordenadas ou tangentes. |
| Mask reveal | Exponha progressivamente um conteúdo dentro de recorte. Use `clip-path`, `overflow: hidden` ou SVG mask, conforme a geometria e a necessidade de alpha. Dê padding a textos, sombras e blurs. |
| Wipe | Faça uma borda atravessar a cena e trocar a camada que ela revela. Dê coerência à direção e assegure cobertura do quadro no momento de troca. `TransitionSeries` sobrepõe cenas nas transições e muda a duração total. |
| Punch zoom | Aproxime rapidamente no ponto de interesse. Use origem de transformação localizada, pouca amplitude quando houver texto e estabilização para leitura. Âncora de ponto é mais importante que intensidade. |
| Bar grow | Faça a barra crescer desde a linha de base. Use `scaleX` com origem à esquerda ou width proporcional, sem distorcer os rótulos do gráfico. Em comparações, preserve a escala comum. |
| Morph | Mantenha a percepção de identidade entre as formas. Para geometria simples, interpole posição, tamanho e raio. Para caminhos SVG, normalize correspondências ou use a interpolação de paths e confira os quadros intermediários. Quando as silhuetas forem incompatíveis, use máscara ou passagem com uma forma intermediária. |

## Combinações úteis observadas

- **Cápsula progressiva.** Revele o ícone, acompanhe com texto curto e complete o contorno sob o mesmo progresso. Atrase novos itens e libere seu espaço no layout sem sobrepor o anterior.
- **Interface causal.** Conduza o ponteiro a uma área estável. Marque contato com depressão visual, ripple ou acento. Atualize o estado no quadro do evento e só depois desloque a atenção.
- **Dado coordenado.** Se barra, rótulo e controle têm a mesma variável, derive todos de um único progresso. Para ênfase secundária, anime forma ou fundo sem alterar a precisão do dado.
- **Continuidade por forma.** Um círculo pode servir como marcador, recorte ou passagem desde que centro e direção tenham relação com a ação. Use um corte quando a forma de conexão atrapalhar a leitura.
- **Camadas de profundidade.** Para tela de produto, use perspectiva moderada e converja ao plano legível antes de mostrar detalhes. Separe primeiro plano, fundo e elementos focais. Use parallax, glow ou blur como apoio. Prefira SVG e transforms 2D/2,5D quando reproduzem a função com menos custo para o Studio.
- **Som com função.** Defina a mesma âncora temporal para clique e resposta. Reserve impacto para reversão e transição. Use som de passagem quando há deslocamento perceptível. Preserve clareza da voz e teste o vídeo também sem áudio.

## Implementação determinística

1. Converta tempos usando o FPS da composição. Em cada `Sequence`, `useCurrentFrame()` já é local para a cena. Separe posição do playhead, progresso da entrada, fase de retenção e progresso da saída.
2. Use `interpolate()` com extrapolação delimitada para propriedades que param no valor alvo. Use `spring()` onde a inércia comunica. Clamp em opacidade e em valores de dados. Preserve overshoot apenas nas propriedades que permitem passar do destino.
3. Faça animação, trajetórias, jitter e ruído dependerem do frame. Use fonte instalada/embutida e assets locais resolvidos pelo workspace. Use aleatoriedade com seed estável. Evite CSS transitions, `requestAnimationFrame` e relógio de parede para dirigir frames do vídeo.
4. Se a sequência for editável no Studio, exponha clips com janela e nomes claros, e mantenha dados editáveis em props. Confira se a versão instalada de qualquer pacote suporta a API usada. Para vistas não implementadas no projeto, SVG, CSS e primitives de Remotion são suficientes para a maior parte da lógica deste documento.
5. Em uma saída curta, verifique o frame anterior à emenda e o primeiro da próxima cena. Para SVG e máscara, confira se `viewBox` e transform origin usam o mesmo espaço de referência. Reduza raios de blur, duplicatas e grandes camadas antes de recorrer a nova dependência.

## Bibliotecas e documentação

- Use o frame como relógio do Remotion. Consulte a API de interpolação, a mola e a relação entre sequência e transição. [Conceito de frame](https://www.remotion.dev/docs/idea) · [interpolate](https://www.remotion.dev/docs/interpolate) · [spring](https://www.remotion.dev/docs/spring) · [TransitionSeries](https://www.remotion.dev/docs/transitions/transitionseries)
- Para desenho e passagem por vetor, verifique o tamanho e a compatibilidade dos paths. Para blur de movimento, aplique no elemento que realmente está em movimento. [Paths](https://www.remotion.dev/docs/paths) · [Morph de paths](https://www.remotion.dev/docs/paths/interpolate-paths) · [Motion blur](https://www.remotion.dev/docs/motion-blur)
- Para escolher curvas, estude a diferença entre trajetória e velocidade no Graph Editor. Para as relações entre itens, use *stagger from* e posições relativas de camadas como referências de timing. Transponha esses conceitos para frames ao implementar. [After Effects Speed Graph](https://helpx.adobe.com/after-effects/desktop/animate-in-after-effects/speed-between-keyframes/speed.html) · [Motion stagger](https://motion.dev/docs/stagger) · [GSAP Timeline](https://gsap.com/docs/v3/GSAP/Timeline/)
- Quando o projeto já dispõe de Lottie autorizado e o ativo tem comportamento adequado, sincronize duração e posição ao frame pela integração de Remotion. Faça uma cena própria se a capa, a quantidade ou os estados precisam acompanhar o roteiro ou dados editáveis. [Remotion Lottie](https://www.remotion.dev/docs/lottie/)
