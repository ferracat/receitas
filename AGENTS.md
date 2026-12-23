# Receitas

Coleção pessoal de receitas caseiras. Cada receita é uma ficha HTML numa pasta numerada. O `README.md` é o índice.

Escreve sempre em português de Portugal.

## Estrutura

```
README.md
AGENTS.md
01-bolo_chocolate/
  01-bolo_chocolate.html
  bolo-beterraba.jpg
02-bolo_maçã/
  02-bolo_maçã.html
```

- As pastas ficam na raiz. A separação entre doces e salgados existe só no `README.md`.
- Nome da pasta e do HTML: `NN-nome_da_receita`, com número de dois dígitos e palavras ligadas por `_`.
- O próximo número é o maior existente mais um. A numeração é global, não reinicia por categoria.
- Fotografias e outros ficheiros da receita ficam na mesma pasta que o HTML.
- Não cries pastas `doces/` ou `salgados/` enquanto a raiz continuar legível.

## Nova receita

1. Lê uma ficha existente e copia a estrutura e o CSS. Ajusta só as cores de destaque ao prato.
2. Cria a pasta e o HTML com o número seguinte.
3. Preenche título, meta, ingredientes, preparação e notas a partir do que o utilizador deu. Não inventes ingredientes nem passos.
4. Se não houver fotografia, deixa o espaço reservado como em `02-bolo_maçã/02-bolo_maçã.html`.
5. Atualiza o `README.md`: acrescenta a linha na tabela de Doces ou de Salgados, com link relativo para o HTML.

## Ficha HTML

- `lang="pt-PT"`, CSS embutido, layout pensado para ecrã e impressão A4.
- Cabeçalho: `h1` com o nome da receita e uma linha `.meta` com os dados úteis (forno, cozedura, forma, robot, etc.).
- Grelha: ingredientes à esquerda, fotografia à direita.
- Preparação em lista numerada. Cada passo começa com um rótulo curto em `<strong>`.
- Notas no bloco `.notes`, quando houver ajustes, avisos ou truques.
- Quantidades com unidade clara. Intervalos com travessão (`40–55 min`).

## README.md

Mantém duas secções, **Doces** e **Salgados**, cada uma com esta tabela:

| # | Receita | Duração | Dificuldade |
|---|---------|---------|-------------|

- `#` é o número da pasta (`01`, `02`, …).
- `Receita` é o título da ficha, com link para o HTML.
- Se uma categoria estiver vazia, deixa uma frase a dizê-lo. Quando entrar a primeira receita, substitui a frase pela tabela.
- A duração e a dificuldade do índice podem ser estimadas. Na ficha, usa os tempos que a receita indicar.

## Duração e dificuldade

A duração no README é o tempo total aproximado: preparação, esperas longas e cozedura. Soma os tempos escritos na ficha e estima o que faltar (arrefecer, misturar, desenformar). Arredonda e usa `~`.

Dificuldade:

- **Fácil:** poucos ingredientes, passos diretos, pouca técnica.
- **Média:** várias etapas, equipamento específico, ou o ponto depende de observação (teste do palito, consistência da massa).
- **Difícil:** técnica avançada, muitas fases, ou tempos e temperaturas muito precisos.

Se a ficha já trouxer duração ou dificuldade, usa esses valores.
