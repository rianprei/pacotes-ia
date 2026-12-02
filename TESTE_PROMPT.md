# TESTE_PROMPT — teste das 14 regras do PROMPT.md em 3 leads

Data: 2026-12-02 · Testado por: OpenCode (agente "IA da web") · Leads: `barbearia-pires`, `beauty-artisan`, `nossa-barbearia`

## Método

1. `PROMPT.md` lido integralmente nos 3 leads (149 / 146 / 120 linhas).
2. `index.html` gerado a partir **só** dos dados do `PROMPT.md` (sem fonte externa, sem Google Fonts, sem imagem de banco).
3. Conferência automática regra por regra (grep/parse do HTML gerado × parse do `PROMPT.md`):
   `/tmp/opencode/verify_pacotes.py` → 14/14 por lead.
4. Smoke test em navegador real (Playwright + Chromium, viewport 390×844): carregamento das 7 imagens, 12 avaliações, 7 dias de horário, dia de hoje destacado, FAB aparece no fim e some no topo, CTA e FAB com o mesmo link `wa.me`, zero erro de console; screenshots em `/tmp/opencode/full_<slug>.png`.
   `/tmp/opencode/smoke_pacotes.py` → `SMOKE: PASS` nos 3.
5. Escolha das fotos por **inspeção visual** das 12 fotos de cada lead (contact sheets em `/tmp/opencode/*_sheet.jpg`), não por nome.

**Resultado:** `barbearia-pires` 14/14 · `beauty-artisan` 14/14 · `nossa-barbearia` 14/14 · 0 erros de console · 0 imagens quebradas · HTML entre 15,3 KB e 17,1 KB (limite 60 KB).

Nada foi enviado a cliente, nada foi commitado, `msgs/`, `wa/`, `leads/` e `sites/` não foram tocados.

---

## Ambiguidades globais (regras idênticas nos 3 `PROMPT.md`)

| ID | Regra | Ambiguidade / quase violação | Evidência | Decisão tomada | Conf. |
|----|-------|------------------------------|-----------|----------------|-------|
| G1 | R3 × R6 | R3 manda exibir o total de avaliações (96 / 130 / 114) e R6 manda exibir até 12 da lista (29 / 48 / 21 elegíveis). O prompt **não diz** se a página deve informar "12 de 96" nem se o total pode aparecer ao lado de 12 cards — a leitura ingênua é "faltam avaliações". | `barbearia-pires/PROMPT.md:10` + `:70`; `beauty-artisan/PROMPT.md:10` + `:70`; `nossa-barbearia/PROMPT.md:10` + `:70` | Total literal da R3 no topo + link "Ver todas as avaliações no Google" abaixo das 12 (`barbearia-pires/index.html:160`) | [MÉDIO] |
| G2 | R6 | "use até 12 ... na ordem dada" — não define **quais** 12: as 12 primeiras da lista, as mais recentes, as mais longas? Só a lista vem "na ordem do Google", e a elegibilidade (nota 5, 80–400 caracteres) é do gerador do pacote, não está explicada no prompt. Duas IAs podem escolher conjuntos diferentes. | `barbearia-pires/PROMPT.md:16` + `:70` | 12 primeiras da lista, na ordem | [MÉDIO] |
| G3 | R7 | "Destaque o dia de hoje com JavaScript" não diz se o dia **fechado** também é destacado quando é hoje (segunda em beauty/nossa, domingo no pires). Destaque de dia fechado pode sugerir "aberto hoje". | `beauty-artisan/PROMPT.md:17` + `:48`; `nossa-barbearia/PROMPT.md:17` + `:48`; `barbearia-pires/PROMPT.md:17` + `:54` | Dia corrente sempre destacado, com `aria-current="date"` (`nossa-barbearia/index.html:213-219`) | [MÉDIO] |
| G4 | R7 | A cláusula "'sem informação no Google' aparece assim mesmo (não é 'Fechado')" existe, mas nenhum dos 3 prompts usa esse caso; não há rótulo/estilo definido para os dois estados e não se "Fechado" no prompt significa "não abre" (tratei como fechado). | `barbearia-pires/PROMPT.md:17`; `beauty-artisan/PROMPT.md:17`; `nossa-barbearia/PROMPT.md:17` | "Fechado" exibido literalmente; cláusula não exercitada | [BAIXO] |
| G5 | R4 | "Deixe ~90px de espaço no fim da página" não diz **onde** aplicar (padding do `body`, spacer, margin do rodapé) nem se os 90px já incluem a altura do FAB (58px + 16px de margem inferior = 74px). | `barbearia-pires/PROMPT.md:13` | `body{padding-bottom:100px}` (`barbearia-pires/index.html:22`) | [BAIXO] |
| G6 | R4 | "botão flutuante ... aparece quando o botão do topo sai da tela" não define o gatilho: saída do viewport, `scrollY > X`, ou após o primeiro `h2`. | `barbearia-pires/PROMPT.md:13` | `IntersectionObserver` no `#cta-top`; sem suporte → FAB sempre visível (`barbearia-pires/index.html:208-216`) | [BAIXO] |
| G8 | R5 | "Escolha a melhor foto de ambiente/fachada/trabalho para o topo" e "no máximo 6" na galeria não dão critério de desempate nem prioridade (ambiente > trabalho > retrato), não dizem se a foto do topo pode repetir na galeria e não dão formato mínimo do hero. | `barbearia-pires/PROMPT.md:14` | Hero não repete na galeria; galeria prioriza ambiente/trabalho | [MÉDIO] |
| G9 | R11 × R5 | `og:image`/`og:url` com host fixo (`https://<slug>.pages.dev/`) assumem que o site será publicado exatamente nesse host; se for outro host ou um subdiretório, as tags quebram. E a foto do hero é quadrada (1020×1020 no pires) ou landscape (1200×540 na nossa) — não há proporção/rota definida para OG (o padrão social é 1.91:1). | `barbearia-pires/PROMPT.md:24-25`; `nossa-barbearia/PROMPT.md:24-25` | Host do próprio prompt; `og:image` = foto do hero (`nossa-barbearia/index.html:10`, `:75`) | [MÉDIO] |
| G10 | R12 | "Fontes do sistema ou Google Fonts (no máximo 2)" — "máximo 2" não diz se são 2 famílias ou 2 arquivos/pesos, e o prompt só proíbe **foto** externa, não requisição externa (Google Fonts = requisição a terceiros). | `barbearia-pires/PROMPT.md:27` | Zero fontes externas (fontes do sistema) → única requisição externa é o iframe do Maps | [BAIXO] |
| G11 | R14 | "alt descritivo nas fotos ('Foto de Barbearia Pires')" — o exemplo é genérico e não descreve o conteúdo; "descritivo" e o exemplo não podem ser satisfeitos ao mesmo tempo. | `barbearia-pires/PROMPT.md:29` | Segui o padrão do exemplo (`barbearia-pires/index.html:75`, `:166-171`) | [BAIXO] |
| G12 | R8 | "<nome+endereço codificado>" não define a codificação (`+` × `%20`, `!`, acentos). Nome com `!` vira `%21` na URL do mapa. | `barbearia-pires/PROMPT.md:18`; `nossa-barbearia/index.html:187` | `+` para espaços, `%XX` para acentos e `!` | [BAIXO] |
| G13 | R1 × R13 | R13 permite "UMA frase de apresentação neutra" e o exemplo dela é quase o rótulo do botão; não define o limite entre "neutra" e "promessa", nem se a frase pode repetir a informação do CTA. | `barbearia-pires/PROMPT.md:28` | Uma frase neutra, sem repetir promessa | [BAIXO] |
| G14 | R6 | "Mostre 5 estrelas" é fixo, enquanto a lista só traz nota 5 hoje — se entrar uma avaliação de 4 estrelas na lista, a regra manda mostrar 5 (falso para o dono). | `barbearia-pires/PROMPT.md:16` + `:71` | 5 estrelas (todas da lista são 5) | [BAIXO] |

## `barbearia-pires` — 3 itens específicos (16 no total, com 13 globais)

| ID | Regra | Ambiguidade / quase violação | Evidência | Decisão tomada | Conf. |
|----|-------|------------------------------|-----------|----------------|-------|
| P1 | R5 | R5 proíbe "print de tela", mas o prompt declara que as 12 fotos foram "postadas pelo próprio estabelecimento" — e `fotos/10.jpg`, `fotos/11.jpg` e `fotos/12.jpg` são prints de post do Instagram. Print é print: a regra na letra bane material que é do próprio cliente. Sem critério, uma IA pode usar (ou descartar) os 3 e mudar o resultado. | `barbearia-pires/PROMPT.md:14` + `:56` + `:66-68` | Excluí 10/11/12 (prints) → hero `fotos/01.jpg` (fachada com letreiro) + galeria 02, 03, 06, 07, 08, 09 (`barbearia-pires/index.html:75`, `:166-171`) | [ALTO] |
| P2 | R6 | R6 exige texto exato e proíbe corrigir/resumir/traduzir; nada define o que fazer com "hehe" (avaliação 2), "vlw Pires vc é o melhor de são José" e o emoji 🫡 (avaliação 8) — conteúdo informal que fica exposto numa demo mostrada ao dono. | `barbearia-pires/PROMPT.md:77`, `:90` | Mantido literal (R6 é específica) | [MÉDIO] |
| P3 | R9 × R8 | R9 define o topo como "foto, nome, nota, bairro/cidade, botão" mas não diz se o endereço completo também aparece no topo; aqui o endereço contém bairro + cidade ("Jardim Cidade de Florianopolis / São José - SC"), então o topo repetiria a mesma informação da seção de endereço. | `barbearia-pires/PROMPT.md:19`, `:38-39` | Topo com bairro/cidade; endereço completo só na seção "Endereço e horários" (`barbearia-pires/index.html:177`) | [BAIXO] |

## `beauty-artisan` — 4 itens específicos (17 no total, com 13 globais)

| ID | Regra | Ambiguidade / quase violação | Evidência | Decisão tomada | Conf. |
|----|-------|------------------------------|-----------|----------------|-------|
| B1 | R1 × R6 | R1 proíbe inventar "nomes de profissionais", mas as avaliações citam nomes reais (Júlio, Naty, Joice, Adriana, Paola, Jessica, Sam Flores, Andriele, Diogo) e R6 exige o texto exato. Colisão aparente entre duas regras: censurar o texto quebra R6. | `beauty-artisan/PROMPT.md:8`, `:16`, `:80-81`, `:84-85`, `:94-95` | Texto literal, nomes preservados | [MÉDIO] |
| B2 | R5 | Só "escura/borrada/print" são motivos objetivos de exclusão; `fotos/04.jpg` (grade escura) entra por "muito escura", mas `06`, `09`, `10`, `11` (retratos redundantes) saíram por critério não previsto — sem regra, outra IA inclui todas as 12 na galeria. | `beauty-artisan/PROMPT.md:14` | Galeria: 02, 03, 05, 07, 08, 12 (`beauty-artisan/index.html:167-172`) | [BAIXO] |
| B3 | R3 × R11 | O mesmo dado (nota 4,9 / 130) aparece em duas formatações: "4,9 no Google · 130 avaliações" (R3) e "4,9 estrelas no Google com 130 avaliações" (og:description). Nada diz qual usar onde — sem conflito real, mas exige seguir duas strings literais. | `beauty-artisan/PROMPT.md:10`, `:23` | Ambas literais, cada uma no seu lugar | [BAIXO] |
| B4 | PROMPT | Erro de concordância no próprio prompt: "ele precisa abrir no celular e pensar 'isso é a minha salão'" (o sujeito é o site/salão, não a IA). Ruído que pode puxar erro de concordância no texto gerado. | `beauty-artisan/PROMPT.md:4` | Não afetou o site | [BAIXO] |

## `nossa-barbearia` — 5 itens específicos + 1 global (19 no total)

| ID | Regra | Ambiguidade / quase violação | Evidência | Decisão tomada | Conf. |
|----|-------|------------------------------|-----------|----------------|-------|
| G15 | R6 | O metadado de data vem como "Editado um mês atrás" / "Editado 9 meses atrás"; R6 fala só em "a data relativa" e não diz se o prefixo "Editado" faz parte do dado a exibir. 3 das 12 avaliações exibidas são "Editado". | `nossa-barbearia/PROMPT.md:75`, `:87`, `:89` | Mantido literal (`nossa-barbearia/index.html:104`, `:130`, `:135`) | [BAIXO] |
| N1 | R1 × R9 × R10 | "Serviços listados no Google: linkr.bio" é dado que existe no prompt, mas R9 fixa a ordem das seções **sem** seção de serviços e R10 proíbe link extra no rodapé. O dado sobra sem lugar — e `linkr.bio` é um link curto de terceiro, não um serviço do Google. | `nossa-barbearia/PROMPT.md:45` (vs `:19`, `:20`) | Link omitido: nenhuma seção de serviços, nada inventado | [ALTO] |
| N2 | R2 | O nome "NOSSA!BARBEARIA" tem `!` no meio; R2 só autoriza ajustar maiúsculas/minúsculas, mas não diz se o `!` pode ser reinterpretado como separador ("NOSSA! BARBEARIA"). Também não diz como tratar o nome em URL de mapa (`%21`) e em `og:title`. | `nossa-barbearia/PROMPT.md:9`, `:21-22` | Nome exato em todo lugar, `!` preservado e codificado na URL | [MÉDIO] |
| N3 | R5 × R1 | `fotos/01.jpg` é um pôster/arte ("AGENDA ABERTA") e `fotos/02.jpg` mostra três homens — nenhum dos dois se enquadra em "ambiente/fachada/trabalho", e a foto com 3 pessoas sugere equipe (R1 proíbe inventar profissionais). A regra não diz o que fazer com foto que não é nenhuma das três categorias. | `nossa-barbearia/PROMPT.md:14`, `:57-58` | Excluí 01, 02, 05 (fachada distante), 10 e 12; hero = `fotos/03.jpg` (interior) | [MÉDIO] |
| N4 | R5 | A foto do hero é landscape (1200×540) e vira capa vertical com `object-fit:cover` — em 390px o corte é pesado. R5 não define formato mínimo do hero nem permite recorte. | `nossa-barbearia/PROMPT.md:14`; `nossa-barbearia/index.html:75` + `:28` | `object-position:center 40%` para preservar o enquadramento | [BAIXO] |
| N5 | R8 | Endereço sem número: "R. Otto Júlio Malina - Ipiranga, São José - SC, 88111-500". R8 exige "endereço exato" e mapa incorporado com esse endereço — sem número, o embed pode cair no ponto errado e o botão "Como chegar" perde precisão. | `nossa-barbearia/PROMPT.md:38`, `:18` | Endereço exibido literal; mapa com o mesmo texto | [MÉDIO] |

---

## Resumo

| Lead | Regras ok | Ambiguidades atribuídas | Itens de maior risco |
|------|-----------|---------------------------|----------------------|
| `barbearia-pires` | 14/14 | 16 | P1 (prints de Instagram × "print de tela") |
| `beauty-artisan` | 14/14 | 17 | B1 (nomes de profissionais × R1 × R6) |
| `nossa-barbearia` | 14/14 | 19 | N1 (link de serviços sem seção na regra 9) |

### Sugestões de ajuste no gerador do PROMPT (curtas e acionáveis)

1. **R5**: "prints de tela" → "prints de tela de WhatsApp/DM/menu; posts de Instagram do próprio estabelecimento são permitidos".
2. **R5**: definir ordem de prioridade da galeria (ambiente → trabalho → retrato) e proibir repetir a foto do hero.
3. **R9**: acrescentar a regra dos dados que não têm seção (ex.: link de serviços externo): "dado sem seção correspondente não aparece no site".
4. **R3/R6**: "exiba o total de avaliações (96); a lista mostra até 12 avaliações completas — o link leva às 96".
5. **R6**: "use as 12 primeiras da lista, na ordem dada" + "a estrela deve ser a nota da própria avaliação".
6. **R7**: "destaque o dia de hoje mesmo se estiver fechado".
7. **R11**: "og:image e og:url devem usar o host final publicado; confirme o domínio antes de gerar" + proporção 1.91:1 ou imagem quadrada.
8. **R4**: "reserva no fim da página = `padding-bottom` do `body` ≥ 100px (inclui a altura do FAB)".
9. **R14**: "alt descritivo do conteúdo da foto (ex.: 'Fachada da Barbearia Pires com letreiro'), não apenas o nome do negócio".
10. **R12**: "no máximo 2 famílias de fonte, no máximo 2 arquivos; preferir fontes do sistema para não gerar requisição externa".
