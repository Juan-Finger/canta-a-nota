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
- `altura(x, sr)`: descobre a frequência da voz pelo método McLeod, de 38 a 1200 Hz. Abaixo de `CLAREZA`, não conta como nota. Usa `fft()`.
- `dobra(x)`: aceita a nota em qualquer oitava.
- `passo(t)`: laço principal (ouve, compara, desenha).
- `escreve(m, bemol)` e `nomeDe(n)`: nota escrita, com altura, letra e acidente (dó♯ e ré♭ são diferentes).
- `pauta(...notas)`: desenha notas escritas na partitura, em clave de sol ou de fá (o baixo sempre em fá, escrito uma oitava acima).
- `braco(m, b)`: desenha o braço do baixo, a posição da nota `m` e a da nota de partida `b`. O baixo sorteia de mi (28) a sol (55).
- `modo`: "canta" ou "ouve". As classes `canta` e `ouve` no HTML marcam o que só aparece em cada um. `treino`: "uma" ou "inter", com as classes `uma` e `inter`. Há um placar para cada combinação.
- `INTERVALOS`, `sorteiaIntervalo()` e `distancia(m)`: treino de intervalos. A oitava só aparece no Ouvir.
- `botoes()` e `responde(v, b)`: respostas do modo Ouvir. Só vale ponto acertar de primeira.
- `pinta()`: aplica o tema (automático, claro, escuro) e tira a paleta das cores principal e secundária, garantindo contraste.
- Estados: parado, tocando, ouvindo, responde, mostra, calibra.

## Situação
- Testado com sons gerados e gravações de voz no computador. Falta testar com microfone de verdade, no Safari e num aparelho antigo.

## Próximos passos, nesta ordem
1. Ajustar a detecção depois do teste com voz real.
2. Hospedar no GitHub Pages (o microfone no celular precisa de https).
3. Escalas e tonalidades.
4. Solfejo de 3 ou 4 notas.
5. Ditado melódico curto.
6. Acordes: maior, menor, diminuto, aumentado e com sétima.
7. Sequências de acordes.
8. Ritmo.
9. Modo livre: só ver a linha da voz.
10. Três gatos: um ranzinza, um energético e um manhoso, conforme o resultado.
