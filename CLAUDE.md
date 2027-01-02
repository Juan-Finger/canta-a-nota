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
- `passo(t)`: laço principal. Chama `escuta(t, dt, tol)` umas 30 vezes por segundo (ouve e compara) e `desenha(t, tol)` a cada quadro, mas só quando algo mudou.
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
- `GATOS`, `desenhaGato(nome)`, `montaCena()`, `mia(i)` e `abertura()`: os três gatos e a animação da tela inicial. Manhoso é o preto e branco, energético o preto, ranzinza o laranja. No cabeçalho, `data-m` escolhe o gato: espera (manhoso), feliz (energético) ou errou (ranzinza), e `QUADRO` diz o tamanho de cada um.
- `HUMOR`, `companhia()` e `mostraCompanhia()`: "Como tu tá hoje?". O gato tocado na tela inicial acompanha o treino até o fim do dia, guardado só no aparelho. `data-g` no cabeçalho diz qual aparece. Em "tres", eles se revezam.
- Reações no treino: curtas e iguais para os três. Pulinho no acerto, cabeça inclinada no erro, nunca com cara de reprovação.
- O gato que está cantando recebe a classe `cantando`. Não usar `canta` nem `ouve` para outra coisa: elas escondem o que é do outro modo.
- `data-contorno`: em fundo escuro, `pinta()` liga um contorno claro em volta dos gatos. A classe `bigode` é a parte do fio fora do rosto, que também fica clara.
- O corpo dos gatos continua por baixo da cabeça, para ela poder subir e inclinar sem descolar.
- `pausa()` e `telaAcesa()`: desliga o microfone ao sair da página e não deixa a tela apagar enquanto a pessoa canta.
- `dica(texto, tom)`: a frase do painel. `tom` é opcional: 'certo', 'erro' ou 'mic' põe um desenho na frente.
- `anima(e, classe)`: recomeça uma animação do CSS. `barra(q)`: quanto a nota já foi segurada, de 0 a 1. `entra()`: entrada suave ao trocar de modo ou treino.
- `vePainel()`: no celular, rola até o painel quando o exercício começa.
- `foca(e)`: só para quem usa o teclado, leva o foco para o próximo botão útil.
- `pedindo`: verdadeiro enquanto o navegador pergunta do microfone. Um pedido por vez.
- Estados: parado, tocando, ouvindo, responde, mostra, calibra.

## Aparência (um bloco só de CSS, no começo do arquivo)
- Cor, espaço, letra, canto e tempo são variáveis na parte 1 do CSS. Usar sempre elas: `--e1` a `--e6` (espaço, múltiplos de 4), `--t1` a `--t5` (letra, em rem), `--rapido`, `--medio` e `--lento` (150, 220 e 300 ms).
- Animação de interface: até 300 ms, só com `transform` e `opacity`, e nunca antes de um som. Tudo para com "reduzir movimento".
- Coral (`--voz`) é só a voz. Acerto é verde com ✓, erro é creme com ×: nunca só a cor.
- O painel não muda de altura no meio do exercício: `#dica` guarda lugar para a frase mais comprida (`--linhas`).
- A partir de 1024 px, os ajustes ficam ao lado do exercício (`#mesa`).
- Testar sempre nos dois modos, nos dois temas e de 320 a 1280 px.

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
