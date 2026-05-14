# skill-deep-market-research

Skill do Claude Code que captura a **linguagem real** do comprador em 5 plataformas (Google, YouTube, TikTok, Instagram, LinkedIn), mapeia objeções por trás de cada termo e gera ponte estratégica busca → produto.

Diferente de `/deep-research` (relatórios formais multi-pass com format-control rígido), esta skill é **tática pra marketing** — extrai matéria-prima REAL pra alimentar copy, anúncio, persona, headline e calendário editorial.

Criada por [Tata Gonçalves](https://mentoriaimperioia.com) — parte do ecossistema Mentoria Império IA.

---

## O que ela faz

Quando você invoca `/deep-market-research` no Claude Code, ela:

1. **Entrevista o usuário** em 8 perguntas de escopo (nicho, produto, ICP, ticket, consciência Schwartz, geografia, idioma, concorrentes).
2. **Monta query set por plataforma** (8-12 queries por canal, baseadas em modificadores de dor / comparação / jornada / demografia / impostor / desistência).
3. **Coleta multi-plataforma ao vivo** via WebSearch/WebFetch.
4. **Extrai termos EXATOS** (sem parafrasear) — 50 termos top.
5. **Mapeia 3 objeções por termo** (150 objeções totais, framework PADC).
6. **Gera ponte busca → produto** — ideias de conteúdo conectando intent + oferta.
7. **Valida contra 10 anti-patterns** (paráfrase, jargão do dono, viés de plataforma, etc).
8. **Empacota** em relatório mestre + relatórios por canal + JSON canônico no vault.

## Modos

| Modo | Quando usar | Saída |
|------|-------------|-------|
| `--full` (padrão) | Pesquisa completa 5 plataformas | Relatório mestre + JSON |
| `--canal=<google\|youtube\|tiktok\|instagram\|linkedin>` | Foco em um único canal | Relatório por canal |
| `--rapido` | 20 termos top, 1 objeção por termo, ~1h | Mini-relatório acionável |
| `--auditar=<arquivo>` | Audita pesquisa existente contra 10 anti-patterns | Relatório de drift + correções |
| `--atualizar=<arquivo>` | Refaz pesquisa antiga, mostra o que mudou | Diff temporal |

## Quando usar

- "pesquisa de mercado profunda pro meu nicho"
- "o que meu público pesquisa de verdade"
- "quais as objeções escondidas do meu cliente"
- "ideias de conteúdo do zero" / "não sei sobre o que postar"
- "social listening" / "voice of customer" / "VOC"
- "mapeamento de audiência multi-plataforma"
- "thinking with the buyer's head"
- Antes de rodar `/skill-persona-profunda`, `/calendario-imperatriz`, `/briefing-copy-360` quando o nicho é novo

**NÃO use pra:** relatório acadêmico/policy brief (→ `/deep-research`), análise de concorrente específico (→ `/competitors-analysis`), análise de anúncio existente (→ `/analise-anuncio-1000`).

## Como instalar

No terminal:

```bash
cd ~/.claude/skills/
git clone https://github.com/tatagoncalvesof/skill-deep-market-research.git deep-market-research
```

Pronto. Reinicie o Claude Code e a skill `/deep-market-research` aparece disponível.

> **Nota:** o nome da pasta precisa ser `deep-market-research` (sem o prefixo `skill-`) pra bater com o `name` declarado no `SKILL.md`. Por isso o `git clone` acima já clona pra esse nome final.

## Como usar

Dentro do Claude Code:

```bash
# Pesquisa completa (padrão)
/deep-market-research

# Foco em um canal
/deep-market-research --canal=youtube

# Versão rápida (~1h)
/deep-market-research --rapido

# Auditar pesquisa existente
/deep-market-research --auditar=~/Documents/pesquisa-antiga.md

# Refazer pesquisa antiga e mostrar diff
/deep-market-research --atualizar=~/Documents/pesquisa-2025.md
```

Ou simplesmente pedir em linguagem natural:

- "faz uma pesquisa profunda do mercado de mentoria pra dentista"
- "captura o que minhas leads pesquisam no YouTube"
- "mapeia objeções escondidas pra meu produto X"
- "preciso de ideias de conteúdo do zero pro nicho Y"

## Os 7 fases do workflow

```
[1] Briefing de Escopo         → 8 perguntas direcionadas
[2] Plano de Queries           → query set por plataforma
[3] Coleta Multi-Plataforma    → WebSearch/WebFetch ao vivo
[4] Extração de Linguagem      → termos EXATOS (sem paráfrase)
[5] Mapeamento de Objeções     → 3 objeções por top-50 termo
[6] Ponte Busca → Produto      → ideias de conteúdo + ofertas
[7] Empacotamento + Validação  → 10 validadores + salva no vault
```

## Os 10 anti-patterns que ela detecta

A skill bloqueia o output se detectar:

1. **Paráfrase** do termo (perdeu a voz literal)
2. **Jargão do dono** (linguagem do vendedor, não do comprador)
3. **Viés de uma plataforma** (só pegou Google, ignorou TikTok)
4. **Objeção genérica** ("preço alto" sem especificidade)
5. **Ausência de prova social literal** (não capturou comentários reais)
6. **Termo fora da geografia** declarada no briefing
7. **Mistura de estágios Schwartz** sem segmentar
8. **Ponte fraca** (intent não conecta com oferta)
9. **Termo inventado** (não veio da pesquisa, veio do ego)
10. **Falta de timestamp/fonte** rastreável

Detalhe completo em `references/05-anti-ai-slop.md`.

## Estrutura de arquivos

```
deep-market-research/
├── SKILL.md                              ← Cérebro (sempre carregado)
├── references/
│   ├── 01-platforms-playbook.md          ← Como pesquisar em cada plataforma
│   ├── 02-objection-mapping.md           ← Framework PADC + 3-por-termo
│   ├── 03-content-bridge.md              ← Busca → Produto: ponte estratégica
│   ├── 04-output-formats.md              ← Estrutura dos relatórios
│   ├── 05-anti-ai-slop.md                ← 10 anti-patterns + validadores
│   └── 06-integracao-stack.md            ← Como alimenta persona/headline/etc
├── scripts/
│   └── research_engine.py                ← Motor de coleta multi-plataforma
├── templates/
│   ├── relatorio-mestre.md               ← Output principal
│   ├── relatorio-por-canal.md            ← Output por plataforma
│   └── saida-canonica.json               ← Schema JSON pra integração
└── README.md                             ← Este arquivo
```

## Integração com o ecossistema

```
/deep-market-research          ← VOCÊ ESTÁ AQUI (matéria-prima crua)
       ↓
/skill-persona-profunda        (persona com 30 dimensões — agora com voz real)
       ↓
/briefing-copy-360             (briefing pré-escrita)
       ↓
/mecanismo-unico               (mecanismo proprietário)
       ↓
/headline-imperatriz           (headline por temperatura)
       ↓
/linha-editorial-imperatriz    (pilar editorial)
       ↓
/calendario-imperatriz         (30 dias de conteúdo)
```

**Por que rodar PRIMEIRO:** sem VOC literal, persona vira ficção, copy vira chute, calendário vira pauta de ego.

## Regras duras (não negocia)

1. **Não parafrasear** termos — captura literal ou marca como gap
2. **Não inventar** dado, comentário ou objeção — só usa o que coletou
3. **Não usar** menos de 3 plataformas no modo `--full`
4. **Não entrega** objeção genérica sem especificidade
5. **Não salva** pesquisa sem timestamp + fontes rastreáveis
6. **Sempre roda** os 10 validadores antes de empacotar
7. **Sempre marca** "INVESTIGAR" no briefing quando usuário não sabe
8. **Sempre integra** com pelo menos 2 skills downstream

## Versionamento

- **v1.0** (atual) — 5 plataformas, 7 fases, 10 validadores, 5 modos, integração com 5 skills downstream
- **v1.5** (planejado) — adicionar Reddit + Pinterest + Twitter/X
- **v2.0** (planejado) — modo recorrente com diff automático mensal
- **v3.0** (planejado) — auto-feed pra dashboard de VOC

## Filosofia

> **Pesquise com a cabeça do comprador, não com a do dono do produto.**

A maioria das pesquisas de mercado falha porque o pesquisador já sabe a resposta que quer. Esta skill força captura literal — o que o comprador DIGITA, não o que o dono ACHA que ele pensa.

Quem tem VOC literal escreve copy que parece carta pessoal. Quem não tem escreve panfleto.

Método Imperatriz de Pesquisa Profunda — propriedade intelectual Tata Gonçalves.
