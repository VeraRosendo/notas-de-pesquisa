# Blog da Manu — Pesquisa

Site estático simples (HTML, CSS e JS em arquivos separados, sem build), pronto para publicar no GitHub + Vercel.

## Estrutura

```
index.html              → página inicial
artigos/*.html           → cada artigo
css/style.css            → estilo compartilhado
guias/*.html             → cada guia prático
fisiologia/*.html        → textos de Fisiologia do Exercício
populacoes-especiais/*.html → textos por população (idosos, crianças, gestantes, PcD, doenças crônicas)
mitos.html               → catálogo de mitos
js/mapa-dados.js         → estrutura do site (fonte única do mapa, da trilha e dos menus suspensos)
js/mapa.js               → monta o mapa, a trilha, o "Nesta página" e os menus suspensos
```

## Como publicar (GitHub + Vercel, sem domínio .br)

### 1. Criar o repositório no GitHub
1. Acesse github.com e crie um novo repositório (ex: `manu-blog`), público ou privado.
2. Envie estes arquivos para o repositório. O jeito mais simples, sem usar linha de comando:
   - Na página do repositório vazio, clique em "uploading an existing file"
   - Arraste a pasta `manu-blog` inteira (ou os arquivos e a pasta `artigos`)
   - Confirme o commit

### 2. Conectar ao Vercel
1. Acesse vercel.com e faça login (pode usar a conta do GitHub)
2. Clique em "Add New" → "Project"
3. Selecione o repositório `manu-blog`
4. O Vercel detecta automaticamente que é um site estático — não precisa mudar nenhuma configuração de build
5. Clique em "Deploy"

Em cerca de 1 minuto o site estará no ar em um endereço como `manu-blog.vercel.app`. Esse domínio gratuito do Vercel não usa `.br`, como combinado.

### 3. Publicar novos artigos depois
Para adicionar um novo artigo:
1. Duplique um dos arquivos em `artigos/` como modelo
2. Ajuste título, autoria, DOI e texto
3. Adicione uma nova entrada em `index.html`, na seção `<section class="index">`
4. Envie os arquivos atualizados para o GitHub (upload direto ou `git push`) — o Vercel republica o site automaticamente a cada atualização do repositório


## Pauta editorial: temas a desenvolver

Lacunas identificadas no mapeamento de 27/09/2026, a priorizar com os dados do Google Search Console e do Vercel Analytics:

- Fisiologia do exercício: seção criada em 28/09/2026 (fisiologia.html); primeiro texto publicado, "O corpo em exercício funciona como um sistema integrado"
- Emagrecimento e composição corporal (guia prático)
- Exercício e doenças crônicas: hipertensão, diabetes tipo 2, obesidade, dor lombar crônica
- Ciclo de vida: pós-parto, menopausa, crianças e adolescentes
- Progressão de treino: periodização, controle de intensidade, dor muscular tardia, retorno após pausa, prevenção de lesões
- Síntese do Guia de Atividade Física para a População Brasileira (Ministério da Saúde, 2021)
- Trilhas por perfil na página inicial ("Estou começando", "Tenho mais de 60 anos", "Estou gestante", "Sou profissional ou estudante de EF")
- Populações Especiais: pilar criado em 06/12/2026 (populacoes-especiais.html); primeiro texto publicado, sobre idosos. Próximos temas a desenvolver: crianças e adolescentes, pessoas com deficiência, pessoas com doenças crônicas (diabetes, hipertensão, obesidade), gestantes (cruzar com o artigo já existente sobre treinamento resistido na gestação)

## Como acrescentar um texto novo ao mapa

1. Crie a página do texto normalmente (ex.: `fisiologia/novo-texto.html`), com os dois scripts do mapa antes de `</body>`, como nas demais páginas.
2. Abra `js/mapa-dados.js`, encontre o tema correspondente e acrescente uma linha na lista `itens`:
   `{ "titulo": "Título do texto", "url": "fisiologia/novo-texto.html" }`
3. Pronto: o mapa da página inicial, a trilha de localização e o menu suspenso se atualizam juntos. O "Nesta página" é montado sozinho a partir dos subtítulos (`<h3>`) do texto.
