---
codigo: A.01
titulo: Como funciona este sistema
bloco: A
status: consolidada
data_criacao: 2025-10-30
tags: [A, workflow, meta, zettelkasten]
conexoes_ascendentes: []
conexoes_relacionadas:
  - [[A.02 Glossário multilíngue (PT-EN-ES-DE)]]
  - [[A.03 Método dialético]]
  - [[I.01 Mapa de argumentos]]
conexoes_descendentes: []
---

# A.01 Como funciona este sistema

## Formulação categorial

Este Zettelkasten operacionaliza o método da economia política de Marx: parte das determinações mais simples (B–C) e reconstrói o concreto como síntese de múltiplas determinações (D–F–H). O sistema articula 9 blocos funcionais onde cada nota permanente conecta-se a pelo menos duas outras, formando uma rede de conhecimento cumulativa. A nota é infraestrutural: opera como protocolo de funcionamento do vault e não como nota categorial substantiva. As seções "Formação histórica", "Correntes derivadas", "Articulação com a tese" e "Tensões internas" do padrão revisado não se aplicam diretamente; a articulação metodológica substantiva está em A.03 (método dialético) e A.04 (níveis de abstração).

## Formação histórica

[Seção não aplicável — nota infraestrutural. A genealogia metodológica do método do abstrato ao concreto está em A.03 Método dialético; a genealogia da Neue Marx-Lektüre como matriz está em A.07 NML como matriz metodológica.]

## Correntes derivadas

[Seção não aplicável — nota infraestrutural. O Zettelkasten como prática inspira-se em Ahrens (2017) e em Luhmann; o método do abstrato ao concreto opera sob inspiração marxiana dos *Grundrisse* (Introdução de 1857). As correntes da Neue Marx-Lektüre estão tratadas em A.07 e em B.01.]

## Articulação com a tese

O sistema articula a operação cotidiana da pesquisa em desigualdade ecológica. A arquitetura dos blocos materializa, na operação de fichamento e produção de notas permanentes, o movimento metodológico do abstrato ao concreto: o bloco B (determinações simples), o bloco C (formas sociais), o bloco D (configurações históricas), o bloco E (dispositivos jurídico-ambientais), o bloco F (domínios materiais) e o bloco G (teorias da desigualdade ecológica) reproduzem em estrutura de pastas a passagem entre níveis de abstração. A infraestrutura mínima é dada por A (workflow e glossário), H (dados) e I (escrita).

## Tensões internas

[Seção não aplicável — nota infraestrutural. O sistema é instrumento de trabalho, não objeto teórico; as tensões pertinentes são tensões de prática (volume versus perfeição, conexão versus isolamento, autoria versus compilação, evolutivo versus fixo), tematizadas adiante como princípios operacionais.]

## Referências canônicas

- AHRENS, S. (2017): *How to Take Smart Notes*. Inspiração para a prática zettelkasteniana contemporânea.
- LUHMANN, N.: sistema original de Zettelkasten. Referência fundadora.
- MARX, K. (1857-1858): *Grundrisse*, Introdução de 1857. Método do abstrato ao concreto que organiza a arquitetura do sistema.

---

## Arquitetura do sistema

### Blocos epistemológicos (núcleo da pesquisa)
- **B** — Determinações simples (valor, metabolismo, ruptura metabólica)
- **C** — Formas sociais (Estado, direito, concorrência, finança)
- **D** — Configurações históricas (neoliberalismo, financeirização, neoextrativismo)
- **E** — Dispositivos jurídico-ambientais (5 lógicas de governança)
- **F** — Domínios materiais (território, energia, resíduos)
- **G** — Teorias da desigualdade ecológica (8 tradições + escalas integradas)

### Infraestrutura mínima
- **A** — Workflow (esta nota + glossário)
- **H** — Dados (indicadores, corpus)
- **I** — Escrita (mapas de argumentos, banco de sínteses)

---

## Fluxo de trabalho

### 1. LEITURA → FICHAMENTO
```
Leitura de fonte → Fichamento em 2 - Source Material/
```

Como fichar:
- Use Template_Fichamento.md (em `5 - Templates/`)
- Estrutura: Metadados + Referência + Conteúdo + Citações + Glosa + Conexões
- Princípio: minimalismo para volume (não precisa ser exaustivo)
- Ao final: liste em "Notas a criar/atualizar" quais notas permanentes este fichamento alimenta

Localização: `2 - Source Material/Fichamentos/`

---

### 2. FICHAMENTO → NOTA PERMANENTE
```
Fichamento → Nota permanente em 4 - Zettelkasten/ (todos os blocos do Zettelkasten)
                ↓
           Conexões ↑↔↓ com outras notas
```

Como criar nota permanente:
- Use Template_Nota_Permanente.md (em `5 - Templates/`)
- Estrutura: Síntese + Desenvolvimento (sua voz) + Conexões + Fontes
- Crítico: estabeleça ao menos duas conexões (↑ mais abstrata, ↔ relacionada, ↓ mais concreta)
- Diferença chave: fichamento registra o que o autor disse; a nota permanente desenvolve o que você pensa

Localização: `4 - Zettelkasten/` (cada bloco tem sua subpasta de letra única: A, B, C, D, E, F, G, H, I, J)

---

### 3. NOTAS PERMANENTES → ESCRITA
```
Notas permanentes (B–G) → Mapa de argumentos (I.01)
                             ↓
                    Escrita em 6 - Minutes/
```

Como planejar a escrita:
- Use Template_Mapa_Argumentos.md (em `5 - Templates/`)
- Estrutura: objetivo + estrutura por seções + notas mobilizadas + banco de trechos + checklist
- Princípio: 80% do trabalho intelectual está no mapa; escrever vira execução
- Preencha o mapa antes de escrever (planejamento como eficiência)

Localização: `6 - Minutes/`

---

## Sistema de conexões

### Lógica das conexões

Cada nota permanente deve ter no mínimo duas conexões:

↑ Mais abstrata (fundamentação teórica)
- Aponta para categorias mais gerais que fundamentam esta nota
- Ex: E.2 (Mercantilização) → ↑ B.01 (Valor), ↑ C.04 (Finança)

↔ Relacionada (mesmo nível de abstração)
- Aponta para notas que dialogam, tensionam ou complementam
- Ex: E.2 (Mercantilização) ↔ E.1 (Regulação estatal) [tensão entre lógicas]

↓ Mais concreta (manifestações empíricas)
- Aponta para aplicações, casos, domínios materiais
- Ex: E.2 (Mercantilização) → ↓ F.2 (Energia/carbono), ↓ G.30 (Imperialismo ecológico)

### Fluxo típico de conexões entre blocos

```
B (fundamentos) 
    ↓
C (mediações) 
    ↓
D (história) 
    ↓
E (dispositivos) 
    ↓
F (domínios materiais)
    ↕
G (teorias) — atravessa todos
```

---

## Estrutura de pastas do vault

```
0 - Personal/        → Notas pessoais (fora da pesquisa)
1 - Rough Notes/     → Ideias iniciais, rascunhos, insights súbitos
                       Use Template_Rough_Note.md para captura rápida
2 - Source Material/ → FICHAMENTOS ficam aqui
   └── Fichamentos/  → Organizar por autor ou por bloco (sua escolha)
3 - Index/           → MOC.md fica aqui + trilhas de leitura
4 - Zettelkasten/    → NOTAS PERMANENTES (todos os blocos: A–J)
   ├── A/
   ├── B/
   ├── C/
   ├── D/
   ├── E/
   ├── F/
   ├── G/
   ├── H/
   ├── I/
   └── J/
5 - Templates/       → Os 4 templates ficam aqui
6 - Minutes/         → Minutas de artigos/capítulos
```

---

## Sistema de tags

### Tags estruturais (blocos)
- `#RamoI` (B), `#RamoII` (C), `#RamoIII` (D), `#RamoIV` (E), `#RamoV` (F), `#RamoVI` (G)
- Use para filtrar notas por bloco

### Tags tipológicas
- `#teoria` — nota teórica conceitual
- `#dispositivo` — instrumento jurídico-ambiental concreto
- `#caso` — análise de caso empírico
- `#dado` — nota sobre indicadores/fontes

### Tags disciplinares (use livremente)
- `#geografia-critica` `#economia-ecologica` `#direito-critico`
- `#marxismo` `#ecologia-politica` `#justica-ambiental`

---

## Codificação das notas

### Sistema de numeração
- **Letra.NN** → nota permanente regular (ex: B.04, E.2, H.30)
- **Letra.90** → síntese do bloco (ex: B.90 sintetiza todo bloco B)
- **Letra.99** → índice do bloco (ex: B.99 lista todas as notas do bloco B)

### Exemplos
- `B.01` — Nota permanente "Valor; valor de uso × valor de troca; trabalho abstrato"
- `E.2` — Nota permanente "Mercantilização e instrumentos econômicos"
- `G.30` — Nota permanente "Imperialismo ecológico & troca desigual (Norte-Sul)"
- `B.90` — Síntese de todo o bloco B
- `B.99` — Índice com lista de todas as notas do bloco B

---

## Checklist de qualidade para notas permanentes

Antes de considerar uma nota permanente "pronta":

- [ ] Título assertivo (3-8 palavras, expressa uma ideia)
- [ ] Síntese de 1-2 frases (captura a essência da nota)
- [ ] Desenvolvimento em sua voz (não compilação de citações)
- [ ] Mínimo de duas conexões (↑ e/ou ↔ e/ou ↓)
- [ ] Links para fichamentos de apoio (fontes principais)
- [ ] Tags estruturais e tipológicas
- [ ] Bloco correto no YAML (B, C, D, E, F, G)

Se 6 de 7 estão OK, a nota está pronta para integrar ao sistema.

---

## Princípios operacionais

### Volume sobre perfeição
- Fichamentos não precisam ser exaustivos
- Notas permanentes podem ser revisitadas e expandidas
- Comece simples, refine iterativamente

### Conexão sobre isolamento
- Nota sem conexões não pertence ao Zettelkasten
- Mínimo de duas conexões por nota
- Backlinks automáticos do Obsidian ajudam a descobrir conexões inesperadas

### Autoria sobre compilação
- Fichamento é voz do autor
- Nota permanente é sua voz (síntese, interpretação, crítica)
- Mapa de argumentos é seu argumento (mobiliza notas para construir tese)

### Evolutivo sobre fixo
- Sistema cresce organicamente
- Novas notas podem ser adicionadas dentro dos blocos
- Estrutura não engessa: adapte conforme necessário

---

## Ferramentas complementares

### Backlinks (Obsidian nativo)
- Todo link `[[Nota]]` cria backlink automático
- Use o painel de backlinks para descobrir conexões inesperadas
- Visualização de grafo ajuda a ver a estrutura da rede

### Graph view
- Visualize a rede de conexões
- Identifique notas isoladas (= problema)
- Veja clusters temáticos emergentes

### Tags
- Filtros rápidos por bloco, tipo, disciplina
- Útil para revisar conjunto de notas (ex: todas `#dispositivo`)

### Search/Query
- Busca por palavras-chave
- Combine com tags para buscas precisas
- Use para localizar notas quando esquecer título exato

---

## Armadilhas a evitar

### 1. Fichamento enciclopédico
Errado: tentar capturar tudo do livro.
Certo: capturar essência + citações-chave + conexões.

### 2. Nota permanente "órfã"
Errado: criar nota sem conexões.
Certo: sempre estabelecer ao menos duas conexões (↑↔↓).

### 3. Escrever antes de mapear
Errado: começar a escrever artigo sem estrutura.
Certo: criar mapa de argumentos primeiro (I.01).

### 4. Acumular rough notes
Errado: deixar `1 - Rough Notes/` virar lixeira.
Certo: revisar semanalmente; promover para permanente ou descartar.

### 5. Perfeccionismo paralisante
Errado: não criar nota até estar "perfeita".
Certo: criar versão inicial, marcar status "em-desenvolvimento", refinar depois.

---

## Métricas de saúde do sistema

### Indicadores positivos
- Notas permanentes crescem consistentemente (alvo: 2-5 novas por semana)
- Cada nova nota conecta-se a ao menos duas existentes
- Rough notes são processadas regularmente (não acumulam)
- Fichamentos alimentam notas permanentes (não ficam "órfãos")
- Mapas de argumentos são criados antes de escrever

### Sinais de alerta
- Muitas notas isoladas (sem conexões)
- Rough notes acumulando sem processamento
- Fichamentos não geram notas permanentes
- Escrever sem planejamento (sem mapa de argumentos)
- Sistema não cresce (sem novas notas por semanas)

---

## Conexões

### ↑ Fundamentação
Esta nota é infraestrutural; não há notas mais abstratas no sentido categorial. A articulação metodológica substantiva está em A.03.

### ↔ Relacionadas
- [[4 - Zettelkasten/A/A.02 Glossário multilíngue (PT-EN-ES-DE)]]: termos técnicos do sistema.
- [[4 - Zettelkasten/A/A.03 Método dialético]]: a operação metodológica que o sistema materializa.
- [[4 - Zettelkasten/I/I.01 Mapa de argumentos]]: planejamento de escrita.

### ↓ Manifestações práticas
- Todos os blocos B–G aplicam este workflow.
- Templates em `5 - Templates/` materializam este workflow.
- Estrutura de pastas concretiza a organização descrita.

---

## Histórico

- 2025-10-30: criação da nota.
- 2026-05-16: migração formal ao padrão revisado (Frente 6a).

---

## Nota final

Este sistema é uma ferramenta de pensamento, não um arquivo morto. Use-o para acumular conhecimento de forma estruturada, conectar ideias através de múltiplas fontes, desenvolver seu próprio pensamento (não apenas compilar) e escrever com eficiência (notas → mapa → texto). O sistema serve você; adapte conforme necessário. A estrutura deve facilitar o trabalho, não engessá-lo.
