# Canta a nota

Site de treino de afinação e percepção para quem estuda canto. O piano toca uma nota, a pessoa canta de volta e vê a própria voz como uma linha.

## Como trabalhar comigo
- Estou aprendendo. Explique cada mudança em português simples, antes de fazer.
- Uma funcionalidade por vez. Só passe para a próxima depois que eu testar.
- Sei o básico de HTML, CSS e JS.

## Regras do projeto
- HTML, CSS e JS puros, sem framework e sem etapa de build.
- O áudio é analisado no aparelho. Nunca gravar nem enviar o som.
- Tem que funcionar bem no celular (Safari e Chrome) e num aparelho antigo.
- Textos em português, com nomes de nota em solfejo (dó, ré, mi).
- O repositório pode ser público: não escrever dados pessoais de ninguém no código.

## O que já existe (tudo em index.html)
- `INST`: receita de som de cada instrumento (piano, violão, baixo, órgão).
- `som(m)`: toca a nota no instrumento escolhido, sintetizada com Web Audio. `m` é o número MIDI da nota.
- `mic()`: pede o microfone.
- `altura(x, sr)`: descobre a frequência da voz pelo método McLeod, de 38 a 1200 Hz. Abaixo de `CLAREZA`, não conta como nota. Usa `compara()` e `fft()`.
- `dobra(x)`: aceita a nota em qualquer oitava.
- `passo(t)`: laço principal. Chama `escuta(t, dt, tol)` umas 30 vezes por segundo (ouve e compara) e `desenha(t, tol)` a cada quadro, mas só quando algo mudou. A linha é suavizada só no desenho; a bolinha e o acerto usam o valor medido.
- `escreve(m, bemol)` e `nomeDe(n)`: nota escrita, com altura, letra e acidente (dó♯ e ré♭ são diferentes).
- `pauta(...notas)`: desenha notas escritas na partitura, em clave de sol ou de fá (o baixo sempre em fá, escrito uma oitava acima).
- `braco(m, b)`: desenha o braço do baixo, a posição da nota `m` e a da nota de partida `b`. O baixo sorteia de mi (28) a sol (55).
- `modo`: "canta" ou "ouve". As classes `canta` e `ouve` no HTML marcam o que só aparece em cada um. `treino`: "uma", "inter", "escala", "melodia" (solfejo em Cantar, ditado em Ouvir) ou "acorde". `data-so="uma inter"` no HTML marca o que só aparece nesses treinos. Há um placar para cada combinação.
- `INTERVALOS`, `sorteiaIntervalo()` e `distancia(m)`: treino de intervalos. A oitava só aparece no Ouvir.
- `TREINOS`: o que muda de um treino para outro (textos, sorteio, som, respostas). `tr()` dá o atual.
- `ESCALAS`, `seq` e `grau`: treino de escalas. `seq` é a lista de notas a cantar, `grau` a nota do momento e `avanca()` passa para a próxima.
- `sorteiaMelodia()`, `sorteiaGraus()` e `notaDoGrau(d)`: solfejo. A melodia é uma lista de graus a partir da `tonica`.
- `ACORDES`, `notasAcorde(m, t)` e `tocaAcorde()`: acordes, também numa `seq`. `cifra()` dá a cifra.
- `ditado()`, `escrito`, `vez` e `mostraDitado()`: ditado. `escrito` são os graus que a pessoa pôs na pauta, comparados com `graus` no botão Conferir.
- `emSerie()`: verdadeiro nos treinos em que se canta uma nota por vez (escalas, solfejo e acordes).
- `pautaLarga()` e `armadura()`: pauta das escalas, com os acidentes fixos do tom.
- `botoes()` e `responde(v, b)`: respostas do modo Ouvir. Só vale ponto acertar de primeira.
- `pinta()`: aplica o tema (automático, claro, escuro) e tira a paleta das cores principal e secundária, garantindo contraste.
- `inicio()`, `abre(m, t)`, `LISTA` e `NOMES`: tela inicial, com cinco treinos. `data-tela` no `body` é "inicio" ou "treino". Na primeira visita, o botão leva para Uma nota, no fácil, com piano.
- `GATOS`, `desenhaGato(nome)`, `montaCena()`, `mia(i)` e `abertura()`: os três gatos e a animação da tela inicial. Manhoso é o preto e branco, energético o preto, ranzinza o laranja. No treino, `data-m` em `#gato` escolhe qual aparece dentro do círculo: espera (manhoso), feliz (energético) ou errou (ranzinza), e `QUADRO` diz o tamanho de cada um.
- `HUMOR`, `companhia()` e `mostraCompanhia()`: "Como tu tá hoje?". O gato tocado na tela inicial acompanha o treino até o fim do dia, guardado só no aparelho. `data-g` diz qual aparece. Em "tres", eles se revezam.
- Reações no treino: curtas e iguais para os três. Pulinho no acerto, cabeça inclinada no erro, nunca com cara de reprovação.
- O gato que está cantando recebe a classe `cantando`. Não usar `canta` nem `ouve` para outra coisa: elas escondem o que é do outro modo.
- Os gatos ficam sempre em cima de uma cor clara (`--disco` ou a lua do início), para nunca sumirem no fundo. Por isso não têm contorno.
- O corpo dos gatos continua por baixo da cabeça, para ela poder subir e inclinar sem descolar.
- `pausa()` e `telaAcesa()`: desliga o microfone ao sair da página e não deixa a tela apagar enquanto a pessoa canta.
- `fase(f)`: diz em que pé está o treino (`data-fase` no `body`: parado, exemplo, joga, mostra, calibra). Mostra só os botões de baixo que servem, e o primeiro vira o principal.
- No exemplo, quem canta é o site: o rótulo diz "Exemplo", não "Tua voz", e a frase final não usa o ✓ de acerto.
- `duvida(x, y, tam)`: o "?" na pauta do Ouvir, no lugar da nota que falta descobrir. `tampo(nome)`: as teclas embaixo do gato do convite.
- `mostraPlacar()`: o placar só aparece depois do primeiro ponto.
- `CONVITES`: a frase grande de antes de começar. `voaGato()`: o gato grande encolhe até virar retrato ao lado da dica.
- `ajustes(abre)`: painel de ajustes. No celular sobe de baixo; a partir de 1000 px fica sempre ao lado.
- `rotulo(id, texto)` e `icone(id, nome)`: trocam o nome ou o desenho de um botão. Os ícones são `<symbol>` no começo do HTML, todos com o mesmo traço.
- `dica(texto, tom)`: a frase do balão. `tom` é opcional: 'certo', 'erro' ou 'mic' põe um desenho na frente.
- `anima(e, classe)`: recomeça uma animação do CSS. `barra(q)`: quanto a nota já foi segurada, de 0 a 1. `entra()`: entrada suave ao trocar de modo ou treino.
- `vePainel()`: fecha os ajustes e volta ao topo quando o exercício começa.
- `foca(e)`: só para quem usa o teclado, leva o foco para o próximo botão útil.
- `pedindo`: verdadeiro enquanto o navegador pergunta do microfone. Um pedido por vez.
- Estados: parado, tocando, ouvindo, responde, mostra, calibra.

## Aparência (um bloco só de CSS, no começo do arquivo)
- Direção "Palco": painel verde-escuro como palco, amarelo em volta, creme nas folhas e cartões.
- As medidas ficam na parte 1 do CSS. Usar sempre elas: `--e1` a `--e6` (espaço), `--t0` a `--t5` (letra, em rem), `--r1` a `--r3` (cantos), `--rapido`, `--medio` e `--lento` (150, 220 e 300 ms).
- As camadas de cor saem de duas cores, em `pinta()`: fundo e faixas do início (`--bg`, `--o1` a `--o4`, `--lua`), superfícies claras (`--folha`, `--cartao`, `--campo`) e superfícies do painel (`--panel`, `--claro`). Cor nova entra lá, com contraste conferido.
- Separar com preenchimento e tom, não com contorno. Contorno só para foco de teclado e alto contraste.
- Letras: Fredoka nos títulos e botões grandes (`--titulo`), Figtree no resto (`--texto`).
- Animação de interface: até 300 ms, só com `transform` e `opacity`, e nunca antes de um som. Tudo para com "reduzir movimento".
- Coral (`--voz`) é só a voz. Acerto é verde com ✓, erro é creme com ×: nunca só a cor.
- O exercício (`#jogada`), o balão (`#falas`), o placar e os botões (`#jogo`) cabem na tela do celular sem rolar. O painel não muda de altura no meio do exercício.
- Larguras: celular, a partir de 600 px, e a partir de 1000 px com os ajustes ao lado. Há regras para tela baixa e para o celular deitado.
- No Safari, botão dentro de caixa que se ajusta ao conteúdo precisa de `width`, não só `flex-basis`, senão encolhe.
- Testar sempre nos dois modos, nos dois temas, de 320 a 1280 px, e no Safari.

## Situação
- No ar pelo GitHub Pages, a partir da `main`: o que entra nela aparece no site.
- Testado com gravações de voz no computador e num celular real. Falta testar num aparelho antigo.

## Antes de entregar, uma etapa por vez
1. Acordes: feito. Falta um teste curto no iPhone.
2. Aparelho: feito. O site baixa uns 130 KB, e a detecção é leve.
3. Outras vozes: feito com vozes simuladas. Falta testar com pessoas.
4. Começo simples: feito.
5. Três gatos e abertura animada: feito. Falta decidir os nomes.

## Para depois do primeiro uso real (não começar sem pedido)
Sequências de acordes, ritmo, modo livre e os opcionais.
