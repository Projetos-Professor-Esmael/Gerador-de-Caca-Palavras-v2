Acesse agora: https://projetos-professor-esmael.github.io/Gerador-de-Caca-Palavras/
# Gerador de Caça-Palavras em PDF

Site estático que gera caça-palavras em PDF (A4) com três níveis de dificuldade, gabarito e desenhos para colorir. Tudo roda no navegador: não há servidor, banco de dados nem coleta de dados.

## Recursos

- Até 60 palavras, separadas por espaço, vírgula ou nova linha, com remoção de duplicadas.
- Níveis: **Fácil** (horizontal e vertical), **Médio** (inclui diagonal) e **Difícil** (inclui reverso).
- Grade retangular que ocupa toda a folha A4 (mais colunas dos lados e menos espaço em branco), com letras de tamanho fixo. Se as palavras não couberem, as letras diminuem em passos até caber.
- Campos de **Instituição**, **Professor(a)** e **Tema**, impressos no cabeçalho do PDF (salvos apenas no navegador).
- Prévia jogável na tela (toque nas letras para marcar) e botão para mostrar as respostas.
- PDF com cabeçalho, lista de palavras em colunas, grade e página de gabarito, com rodapé indicando o site gerador.
- Desenhos para colorir em arte vetorial (mandala, flor, estrela, coração, notas musicais e microfone), exportáveis em PDF ou PNG.
- Responsivo, com tema claro e escuro automáticos, foco visível no teclado e respeito a `prefers-reduced-motion`.
- PWA: funciona offline depois do primeiro acesso.

## Estrutura

```
index.html            página e tutorial
css/style.css         estilos
js/app.js             gerador, PDF e desenhos
vendor/               jsPDF (MIT), incluído para funcionar offline
sw.js, manifest.*     PWA
.nojekyll             evita processamento do Jekyll
```

## Rodar localmente

Abra o `index.html` direto no navegador ou, para testar o PWA, sirva a pasta:

```bash
python3 -m http.server 8000
```

Acesse http://localhost:8000.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub (por exemplo `caca-palavras`).
2. Envie o conteúdo desta pasta para a branch `main`:
   ```bash
   git init && git add . && git commit -m "Primeira versão"
   git branch -M main
   git remote add origin https://github.com/SEU-USUARIO/caca-palavras.git
   git push -u origin main
   ```
3. No repositório, abra **Settings > Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**, branch `main` e pasta `/ (root)`, e clique em **Save**.
5. Em um ou dois minutos o site estará em `https://SEU-USUARIO.github.io/caca-palavras/`.

## Tutorial de uso

1. Digite as palavras (ou clique em **Usar exemplo**).
2. Escolha o nível de dificuldade.
3. Clique em **Gerar caça-palavras**, confira a grade e baixe o PDF.
4. Para pintar, escolha um tema e clique em **Gerar desenho para colorir**; baixe em PDF ou PNG.

## Personalização

- **Cores e fontes:** variáveis no início de `css/style.css`.
- **Novo tema de desenho:** adicione uma função em `THEMES` no `js/app.js` que devolva elementos SVG em um quadro de 100 x 100, e uma opção no `<select id="tema">`.
- **Limite de palavras:** constante `MAX` em `js/app.js`.
- **Atualizar o cache offline:** altere `C = 'cp-v2'` em `sw.js` a cada nova versão.

## Solução de problemas

- **Site antigo após atualizar:** troque a versão do cache no `sw.js` ou recarregue com Ctrl+Shift+R.
- **Letras com acento fora do PDF:** desmarque *Manter acentos na grade* em Opções avançadas.
- **Palavra longa demais ou muitas palavras:** as letras diminuem automaticamente; se ainda assim não couber, o site pede para reduzir a lista.
- **Tamanho das letras:** `PG.CELLS` em `js/app.js` (o primeiro valor é o padrão, 6,75 mm de célula e letras de 12 pt).

## Licença

Código sob licença MIT. O jsPDF é distribuído sob licença MIT pelos seus autores.
