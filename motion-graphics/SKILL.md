---
name: motion-graphics
description: "Dirige e implementa motion graphics autoral no MotionCut. Use em explicadores, demos de produto, gráficos animados e tipografia cinética quando o movimento precisa comunicar o roteiro, a locução ou a interação."
---

# Direção de motion graphics

Transforme o pedido em uma composição autoral. Escolha ritmo, linguagem visual e movimentos pela mensagem, pelas restrições do briefing e pelos materiais do usuário. Use esta skill como método de direção. Registre os gráficos no projeto da sessão.

## Do pedido à timeline

1. Identifique o que o público precisa entender, em que ordem e qual informação comprova a mensagem. Anote formato, duração, marca, assets disponíveis, dados confirmados, locução e movimentos pedidos. Em uma revisão, localize a cena e a propriedade solicitada e preserve o restante do encadeamento.
2. Divida o roteiro em ideias com função clara. Para cada ideia escreva o trecho da fala ou o tempo na timeline, o elemento focal, o estado inicial, o evento que dispara o movimento, o estado final e quanto tempo ele fica legível. Planeje transições a partir da relação entre a cena atual e a seguinte. Use fala e ação como referências de tempo quando disponíveis. Use batidas e segundos planejados em motion sem fala.
3. Converta conceitos em mudanças visíveis. Uma interface deve mostrar ação e consequência. Um indicador deve mostrar o dado, unidade e contexto. Uma comparação precisa manter escala e rótulos equivalentes. Uma metáfora visual deve ajudar a entender o conceito antes de entrar a explicação detalhada.
4. Escolha uma âncora visual que sobreviva à passagem quando houver continuidade, como o ponto tocado, o contorno do cartão, a faixa de progresso ou a posição de um ícone. Faça as camadas secundárias responderem ao evento da principal. Reserve cortes secos para mudanças reais de assunto ou contraste intencional.
5. Por cena, teste a cadeia **entrada → ação → leitura → saída**. Entrada e saída podem ocupar poucos quadros. A leitura precisa do tempo que o conteúdo exige. Use aceleração, desaceleração e pausa com intenção. Em títulos, dê contraste à palavra que carrega a ideia. Em telas densas, enquadre a região útil e estabilize antes de pedir leitura ou clique.
6. Monte primeiro os estados legíveis e as transições entre cenas. Depois acrescente resposta ao clique, traços, brilho, parallax ou som quando reforçarem um evento. Deixe respiro após um resultado, alerta ou CTA. Ajuste os tempos ao reproduzir a sequência inteira.

## Escolha de movimento

| Intenção | Escolha pelo que a cena precisa comunicar |
| --- | --- |
| Mostrar uma ação | Preserve o alvo, faça a interação e revele a resposta em seguida. Cursor e objeto precisam reconhecer o mesmo ponto no mesmo quadro. |
| Explicar uma sequência | Use stagger em etapas da mesma família. Fixe o layout final ou reposicione o grupo de forma explícita para que os itens já lidos continuem reconhecíveis. |
| Quantificar | Compartilhe um progresso entre número, barra e marcador. Use unidade estável, valor final exato e tempo para leitura. Para um total que só precisa ser lido, revele o valor sem contagem. |
| Mudar de contexto | Use uma forma, faixa ou contorno com origem na cena anterior. Quando a relação não for espacial, um corte seco ou dissolve curto pode bastar. |
| Dar ênfase | Escolha peso, escala, máscara, aproximação ou cor de acento para a palavra ou ação focal. Evite combinar efeitos quando um resolve. |
| Mostrar espera e confirmação | Faça a espera progredir por etapas reconhecíveis. Termine com resposta, confirmação ou estado de erro que possa ser lido. |
| Fechar um arco | Reduza movimento ao chegar ao resultado. Mantenha o CTA legível pelo tempo necessário e use os elementos de marca solicitados ou cadastrados conforme as regras do projeto. |

Para termos como *fade*, *stagger*, *spring*, *morph*, *count up* e *wipe*, use [efeitos e implementação em Remotion](references/efeitos-remotion.md). Para decidir como adaptar uma observação de referência, consulte [as sete decompilações](references/observacoes.md).

## Trabalhar no MotionCut

- Para motion autoral, use a direção por cena do projeto e componentes próprios do projeto, mais primitivas do kit quando forem úteis. Trate o catálogo como fonte de peças pontuais. Se o usuário escolher explicitamente um componente da Biblioteca para esta sessão, honre essa escolha.
- Em `.motioncut/direcoes/<projectId>.json`, use `formato: "motion-graphics"`. Para motion com locução, copie o trecho exato em `cenas[].fala` e vincule os elementos à timeline editada via `naPalavra/atePalavra`. Para uma composição sem fala, use `cenas[].inicio` em segundos. Cada cena gráfica nomeia um `elemento` que aparece nos metadados em `graficos[]`, `efeitos[]` ou `capitulos[]`. Em um gráfico próprio, a mesma janela `{id, at, dur}` deve alimentar a validação e a `Sequence`.
- Registre a composição no `Root.tsx`. Calcule estado visual a partir do frame e do FPS. Mantenha títulos, dados, cores e durações relevantes em props ou parâmetros da cena. Use vetores e texto nítidos na resolução da composição. Considere áreas seguras e a proporção do canal solicitado.
- Em material real, use capturas autorizadas para representar o produto. Se precisar ilustrar um fluxo conceitual, faça uma maquete legível sem insinuar que se trata de uma tela real. Preserve escala, unidade, alegações, logos e CTA conforme briefing e marca.
- Em modo Planejar, apresente a direção. Em modo Dirigir, implemente, confira as cenas inicial, intermediária e final de cada movimento relevante e revise a prévia no Studio sem exportar por conta própria.

## Revisão

Confira legibilidade em tamanho de celular, textos completos, foco das camadas, área de segurança e contraste. Faça seek para antes da entrada, durante a ação, no estado final e na emenda. Cheque tipografia com acentos, quebras e números tabulares. Procure atraso entre clique e resposta, saltos de posição, caudas de molas interrompidas, recortes severos durante wipes e loops com emenda visível. Quando houver voz, cheque fala, pausas e efeitos no mesmo trecho. Confirme a duração, as props e os assets antes de mostrar a composição.
