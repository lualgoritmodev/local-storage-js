# LocalStorage com JavaScript

Exercício de JavaScript no navegador para entender como ler, salvar e remover dados simples no armazenamento local. A página em [index.html](index.html) mostra uma lista estática. O script lê duas chaves e remove uma delas.

## Como experimentar

Abra o arquivo em um servidor local e inspecione o console do navegador. Os comandos abaixo demonstram as três operações com uma chave de teste.

```js
localStorage.setItem('exemplo', 'Olá')
console.log(localStorage.getItem('exemplo')) // Olá
localStorage.removeItem('exemplo')
console.log(localStorage.getItem('exemplo')) // null
```

O armazenamento pertence à origem da página e guarda os valores como texto. A lista HTML é apenas a interface do exercício.

## Origem

Exercício registrado em fevereiro de 2022 na minha [conta anterior](https://github.com/lualgoritmo/local_storage) e migrado para reunir meus projetos na conta atual.
