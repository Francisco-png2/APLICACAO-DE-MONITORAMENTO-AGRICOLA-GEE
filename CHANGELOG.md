# Histórico de versões

## 2.1.0

### Adicionado
- Classificação K-means (3 classes, bandas B2, B3, B4, B8, B11 e B12) com um único modelo para as duas datas e classes ordenadas por NDVI, ativada e desativada por botão.
- Mapa de diferenças entre as datas (*Ganho*, *Sem mudança*, *Perda*), com área em hectares e porcentagem de cada classe.
- Botões para alternar entre as classes por data e o mapa de diferenças; o K-means é recalculado automaticamente ao trocar de cena ou de talhão.

### Alterado
- Comparação sempre em cortina deslizante; o botão de alternar para quadros lado a lado foi removido.

### Publicação no Earth Engine
- Os quatro talhões da propriedade foram reunidos na coleção `talhoes_campo_4`, com nomes e áreas conferidos no aplicativo.
- O aplicativo publicado recebeu permissão de leitura da coleção e passou a usá-la como fonte principal (*Talhões da propriedade*), no lugar da tabela antiga que continha apenas o Campo Nativo.
- O import duplicado (`table2`/`table3`) foi removido.
- O aplicativo abre no Campo Nativo e permite escolher qualquer um dos quatro talhões em **Selecionar talhão importado**.
- Link do aplicativo publicado: <https://teste-508614.projects.earthengine.app/view/projetobolsaadvance360>

## 2.0.0

### Adicionado
- Seleção de talhões importados (`ee.Geometry`, `ee.Feature`, `ee.FeatureCollection`), com lista, filtro por nome e clique no mapa.
- Registro de imports (`TALHOES_IMPORTADOS`) para variáveis com outros nomes, com campo de nome opcional (`campoNome`).
- Suavização visual com os modos *Desativada*, *Suave* (bilinear) e *Intensificada* (bicúbica), aplicada somente à exibição.
- Indicador de consultas em andamento.
- Repetição automática (até 2 vezes) de lotes da série que falham e retomada a partir do último lote concluído.

### Alterado
- Validação do talhão antes da troca: uma geometria inválida não descarta a análise em andamento.
- Escala de cores dos índices pelos percentis 2–98, com mínimo e máximo reais na legenda.
- Fila de consultas com uma vaga reservada à interface e lotes maiores nas séries.
- Desenho manual passa a ser um recurso opcional.

### Corrigido
- Reduções estatísticas passam a usar a grade nativa da cena (`crs` com a própria projeção).
- Critério único de NDVI válido no cartão de classes e na série temporal.
- Talhões vindos de coleções deixam de ser enviados às ferramentas de desenho.

## 1.0.0

- Versão inicial: pesquisa Sentinel-2, índices espectrais, classes de NDVI, comparação de datas e clima ERA5-Land.
