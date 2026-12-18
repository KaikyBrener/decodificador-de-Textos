# Decodificador de Textos

Página que "criptografa" e "descriptografa" mensagens trocando as vogais por códigos. Foi feita em agosto de 2024 como desafio do programa Oracle Next Education (Alura), para praticar HTML, CSS e manipulação do DOM com JavaScript.

**Demonstração:** https://decodificador-de-textos-sigma.vercel.app

## Como funciona

Cada vogal vira uma palavra, e a descriptografia faz o caminho inverso:

| Letra | Vira |
|---|---|
| `e` | `enter` |
| `i` | `imes` |
| `a` | `ai` |
| `o` | `ober` |
| `u` | `ufat` |

Exemplo: `gato` → `gaitober`.

O campo aceita só letras minúsculas sem acento: ao digitar, acentos e maiúsculas são convertidos e outros caracteres são removidos. O resultado pode ser copiado com um botão.

> É um exercício de lógica, não uma criptografia de verdade: qualquer pessoa que conheça a tabela desfaz a troca. Não use para proteger informação sensível.

## Tecnologias

HTML, CSS e JavaScript, sem bibliotecas. Publicado na Vercel.

## Estrutura

```
index.html          página
Styless.css         estilos
script.js           filtro do campo, criptografar, descriptografar e copiar
assets/imagens/     logotipo e ilustrações
```

## Como rodar

```bash
git clone https://github.com/KaikyBrener/decodificador-de-Textos.git
cd decodificador-de-Textos
python3 -m http.server 8000
# http://localhost:8000
```

As imagens usam caminhos a partir da raiz (`/assets/...`), por isso a página precisa ser servida na raiz do endereço, como acima ou na Vercel.

## Estado atual

Concluído. Projeto de estudo, sem manutenção planejada.
