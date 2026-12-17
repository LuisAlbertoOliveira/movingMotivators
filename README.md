# Moving Motivators — Board online

Versão online e interativa da prática **Moving Motivators** (Motivadores em Movimento) da filosofia de gestão **Management 3.0**, em português do Brasil.

**Acesse o board:** https://motivators.onrender.com

## O que é o Moving Motivators

Moving Motivators é um exercício do Management 3.0 para refletir sobre a motivação das pessoas e sobre como ela é afetada por mudanças. Ele ajuda a tomar decisões, entender melhor colegas de trabalho e fortalecer relacionamentos. Começou sendo usado por gestores em conversas individuais (1:1) e hoje também é aplicado com times inteiros, fundadores de startups e até em relações pessoais.

O exercício usa **10 cartas**, cada uma representando um motivador. Os dez motivadores são conhecidos pelo acrônimo **CHAMPFROGS**, em inglês: *Curiosity, Honor, Acceptance, Mastery, Power, Freedom, Relatedness, Order, Goal, Status*.

| Carta | Afirmação da carta |
|---|---|
| **Aceitação** | As pessoas ao meu redor aprovam o que eu faço e quem eu sou |
| **Curiosidade** | Eu tenho muitas coisas para investigar e pensar |
| **Honra** | Eu me sinto orgulhoso que meus valores pessoais estão refletidos em como eu trabalho |
| **Liberdade** | Eu sou independente dos outros com meu próprio trabalho e responsabilidades |
| **Maestria** | Meu trabalho desafia minha competência mas ainda está dentro das minhas habilidades |
| **Meta** | Meu propósito na vida é refletido no trabalho que eu faço |
| **Ordem** | Existem regras e políticas o suficiente para um ambiente estável |
| **Poder** | Há espaço o suficiente para que eu influencie o que está acontecendo em torno de mim |
| **Relação** | Eu tenho bons contatos sociais com as pessoas dentro e em torno do meu trabalho |
| **Status** | Minha posição é boa e reconhecida pelas outras pessoas com as quais eu trabalho |

## Como jogar

1. **Ordene as cartas.** Na linha do meio, arraste as cartas da **menos importante (esquerda)** para a **mais importante (direita)**, de acordo com o que mais motiva você no trabalho.
2. **Teste uma mudança.** Pense em uma mudança (por exemplo, trocar de projeto, de time ou de emprego) e avalie como ela afeta cada motivador. Se o efeito for **positivo**, mova a carta para a **linha de cima**; se for **negativo**, mova para a **linha de baixo**. A carta mantém sempre a mesma posição horizontal. Depois compare quantas cartas subiram e quantas desceram.
3. **Reflita e converse.** Converse com o time sobre os motivadores menos e mais importantes de cada pessoa. A conversa é a parte mais valiosa do exercício. Se os seus motivadores mais importantes caem com frequência, pode ser um sinal para refletir.

**Dicas**
- Reserve tempo para a discussão depois de jogar.
- Deixe as pessoas pensarem em voz alta.
- Combinem antes o significado de cada motivador.

### Usando este board

- A **linha do meio** é a linha de prioridades, com 12 posições. A primeira e a última posição são fixas e ocupadas pelas cartas azuis. Os 10 motivadores começam em ordem alfabética nas posições de 2 a 11.
- Arraste uma carta para uma posição vazia, ou solte sobre outra carta para **trocar as duas de lugar**.
- As **linhas de cima e de baixo** também têm 12 posições. Uma carta só pode ser solta na mesma coluna em que está na linha de prioridades.
- Passe o mouse sobre uma carta para destacá-la. Clique na **lupa** (ou dê duplo clique) para ampliar a carta e ler o balão com mais conforto. Na janela ampliada, use as setas ← → para navegar e + / − para ajustar o tamanho.
- **Salvar como imagem** exporta o board em PNG, e **Reiniciar** volta ao estado inicial.

## Tecnologia

O projeto é uma única página estática, sem framework e sem back-end:

- **HTML5, CSS3 e JavaScript** puro (*vanilla*).
- **API de Drag and Drop do HTML5** para mover as cartas.
- **CSS Grid** para as 12 colunas alinhadas entre as três linhas.
- **[html2canvas](https://html2canvas.hertzen.com/) 1.4.1**, carregado por CDN, para exportar o board como imagem PNG.
- Imagens das cartas embutidas no próprio `index.html` (base64), então o arquivo funciona sozinho.
- Hospedagem como *Static Site* no [Render](https://render.com), com deploy automático a cada commit na branch `main`.

Para rodar localmente, basta abrir o `index.html` no navegador.

## Créditos

O **Moving Motivators** foi criado por **[Jurgen Appelo](https://jurgenappelo.com/)**, fundador do **Management 3.0**, que derivou os dez motivadores do trabalho de **Daniel Pink**, **Steven Reiss** e **Edward Deci**. O exercício faz parte do módulo *Energize People* (Motivação e Engajamento) ensinado nos workshops de Management 3.0.

As cartas, os textos e a marca Management 3.0 pertencem à **Management 3.0 B.V.** Este repositório é uma implementação independente e **não é um produto oficial** do Management 3.0. Ele é feito para uso educacional e em facilitações, sem fins comerciais. A revenda do material não é permitida.

## Referências

- Página oficial da prática: [Moving Motivators: A Management 3.0 Game](https://management30.com/practice/moving-motivators/)
- Artigo oficial: [Moving Motivators to discover what makes us tick](https://management30.com/blog/moving-motivators-what-makes-us-tick/)
- Site do Management 3.0: https://management30.com
- Cartas originais e outros idiomas: [management30.com/shop/moving-motivators-cards](https://management30.com/shop/moving-motivators-cards/)
