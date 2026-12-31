# IA na revisão de literatura

Slides (Quarto + reveal.js) do **workshop de 2 h** *"IA na revisão de literatura: como as ferramentas buscam, onde elas falham e como reportar"*, de Diogo B. Provete (Instituto de Biociências, UFMS · [Biodiversity Synthesis Lab](https://provetelab.org)).

Preparado para o PPG em Biologia Animal. Continuação de [*IA na redação científica*](https://provetelab.org/ia-escrita-cientifica/).

Publicado em **<https://provetelab.org/ia-revisao-literatura/>** · listado em [Teaching → Past courses & short-courses](https://provetelab.org/teaching.html#past-courses-short-courses).

Público-alvo: pós-graduação em ecologia e zoologia.

## Conteúdo

| Bloco | Tema |
|---|---|
| 0 | De onde viemos: a palestra anterior parou em "declare"; o que é um LLM; e o editorial de Turchini (2026) fazendo a pergunta em voz alta — inclui **declaração de interesse** (o autor destes slides é editor na Wiley) |
| 1 | **Ver acontecer → entender → medir → contextualizar.** Abre com a demonstração ao vivo de fabricação de referências; depois os dois mecanismos de erro, a escala do problema na literatura publicada, e só então como a web mudou (tráfego automatizado, renderização no cliente, bloqueio de *crawlers*) |
| 2 | Bases legíveis por máquina: OpenAlex, Semantic Scholar, viés de corpus, **o lugar do Google Scholar**, API vs. MCP, `openalexR` e `litsearchr` |
| 3 | **Mão na massa**: a mesma pergunta em Consensus e Undermind + OpenAlex (R ou web); em que estágio o LLM é bom; sensibilidade vs. precisão; reprodutibilidade |
| 4 | Custo e acesso Norte–Sul, e então a demonstração com MCP (ferramenta paga — só demo) |
| 5 | Co-Scientist, **a receita em uma página**, e como declarar a busca |

Todas as citações literais foram extraídas dos documentos originais; todos os DOIs foram conferidos no CrossRef ou no PubMed. Dois preprints citados estão marcados como tal nos slides.

## Roteiro de tempo

São **66 slides**: 57 da capa ao *Obrigado* (6 são aberturas de bloco), 5 de apoio para as perguntas e 4 de links, referências e declaração de IA.

Os minutos abaixo são **estimativa**, refeita depois do enxugamento e ainda não testada em sala.

| Horário | Bloco | Min |
|---|---|---|
| 0:00 | Abertura, como funciona, bloco 0 (inclui o editorial) | 9 |
| 0:09 | **1 · A web que os robôs leem** (8 min só de demonstração ao vivo) | 26 |
| 0:35 | **2 · Bases legíveis por máquina** | 16 |
| 0:51 | *Intervalo / resolver instalação* | 6 |
| 0:57 | **3 · Mão na massa** (20 + 10 min de exercício) | 40 |
| 1:37 | **4 · Custo, acesso e demonstração MCP** | 11 |
| 1:48 | **5 · Fechamento e a receita** | 12 |

**Reserva (cortar nesta ordem, se atrasar):**

1. *"litsearchr"* — vira um link no slide final
2. *"Como fica quando se faz direito"* — agora um slide só, com a figura e a leitura dela

**Slides de apoio (depois do *Obrigado*, para perguntas):** *por que esse editorial abre o workshop*, *"teoria da internet morta"*, *a qualidade dos metadados do OpenAlex*, *um guia aberto, escrito por ecólogos* e *modelos abertos, rodando na sua máquina*.

**Não cortar, em nenhuma hipótese:**

- *"Demonstração ao vivo"* + *"O verificador"* — é o que abre o workshop e o único momento em que eles **veem** acontecer
- *"Por que aquilo aconteceu"* + *"Os dois mecanismos, lado a lado"* — a correção conceitual que justifica o resto
- *"Quanto cada base cobre, em escala"* — o bloco 2 inteiro numa figura
- *"Mas e o Google Scholar?"* + *"A régua aplicada ao Google Scholar"* — é a ferramenta que todos usam; sem isso eles saem sem resposta
- *"A medida que resolve a discussão"* + *"Leia a tabela como estatístico"* + *"A mesma tabela, desenhada"* — a evidência quantitativa que diz quando usar e quando não
- *"A receita, em uma página"* — o slide que vai ser fotografado
- *"Um editor faz a pergunta em voz alta"* — é a moldura do workshop e carrega a declaração de interesse
- *"O outro lado, que seria desonesto omitir"* (Amano et al.) — sem ele o bloco 4 vira militância de mão única

## Enxugamento (dezembro de 2026)

A repetição estava espalhada, com o maior foco no bloco 1: slides vizinhos, meio vazios, sustentando o mesmo argumento. Da capa ao *Obrigado*, eram 70 slides; ficaram 57.

| Bloco | Antes | Depois |
|---|---|---|
| Abertura e 0 | 9 | 8 |
| 1 | 18 | 12 |
| 2 | 13 | 11 |
| 3 | 17 | 15 |
| 4 | 6 | 5 |
| 5 e *Obrigado* | 7 | 6 |
| Apoio | 0 | 5 |
| Links, referências e declaração | 4 | 4 |
| **Total** | **74** | **66** |

As contagens incluem a capa e as aberturas de bloco.

| Antes | Depois | Por quê |
|---|---|---|
| *Por que esse editorial abre o workshop…* | apoio; o aviso sobre *"These tools are good now"* foi para *Um editor faz a pergunta em voz alta* | Aprofundamento que atrasava a demonstração; só o aviso prepara o bloco 3 |
| *Quanto se inventa* + *Uma lição de medição* | *Quanto se inventa, em condição controlada* | Os dois estudos só fazem sentido comparados; agora estão na mesma tabela |
| *Quem é mais atingido* + *E a alucinação não é uniforme no globo* | *Quem é mais atingido: o erro tem direção* | Um argumento só; um slide já anunciava o outro |
| *Os robôs passaram as pessoas* + *O Brasil não é a média mundial* | *Em junho de 2026, os robôs passaram as pessoas* | O segundo era um link para o mesmo indicador |
| *"Teoria da internet morta"* | apoio | O próprio slide dizia que nada disso é necessário ao argumento |
| *Por que uma página deixou de ser um documento* + *Demonstração 1* | *A casca vazia: a página deixou de ser um documento* | Explicação e exemplo da mesma coisa |
| *Quatro motivos distintos* + *Demonstração 2* | *O 403: por que o robô é barrado* | Idem |
| *OpenAlex* + *Semantic Scholar* | *Duas bases com API pública* | A dependência das ferramentas em relação ao Semantic Scholar já está na tabela dos vieses |
| *E a qualidade dos metadados* | apoio; a ressalva dos autores ficou em *Duas bases com API pública* | Detalhe útil se alguém perguntar |
| tabela de *O risco de usar só isso* | um parágrafo | A divisão humano × máquina volta, completa, no bloco 3 |
| *Como fica quando se faz direito* + *O detalhe que salta da figura* | *Como fica quando se faz direito* | Figura e leitura lado a lado |
| tabela de *As outras ferramentas* | só a coluna *quando usar* | *O que é* cada uma já estava no bloco 2 |
| *Um guia aberto, escrito por ecólogos* | apoio | As recomendações repetem o que o bloco 3 acabou de mostrar |
| *O que você vai ver* + *O que observar* | *O que você vai ver (e o que não vai poder repetir hoje)* | O MCP já foi definido no bloco 2; o papel dos itens 5 e 6 foi para *O prompt* |
| *Modelos abertos, rodando na sua máquina* | apoio | O assunto pede workshop próprio |

**O que ficou, de propósito:** as *Três teses* e a *Síntese*, que abrem e fecham o workshop; *O que muda na revisão de literatura*, que retoma o bloco 1 depois de meia hora; e todos os slides da lista "não cortar".

## Por que o bloco 1 está nessa ordem

A ordem é deliberada: **experiência → mecanismo → magnitude → contexto**.

A demonstração ao vivo abre o bloco porque prender a sala nos primeiros dez minutos vale mais que qualquer estatística. Só depois vêm os dois mecanismos (que explicam o que acabou de acontecer na tela), depois os números (que dizem o tamanho), e por último como a web mudou — que é a causa do mecanismo B e, sendo contexto, é a parte que se corta primeiro se o relógio apertar.

A versão anterior deste deck fazia o contrário: trinta minutos sobre Cloudflare antes da primeira coisa acontecer.

## Preparação antes do workshop

**Checagens obrigatórias (fazer na véspera):**

1. **Rodar o código do slide "O verificador"** no seu R. Ele usa `httr2`, `purrr` e `tibble` e não foi testado nesta máquina — teste antes, porque ele roda ao vivo na frente da turma.
2. Rodar a **demonstração ao vivo** inteira uma vez, com um tema de teste, e anotar quanto tempo levou de verdade.
3. Abrir `radar.cloudflare.com/bots/br` e conferir se o painel carrega.
4. **Dizer em voz alta a declaração de interesse** no slide do editorial — ele é de um periódico Wiley, cita o Scholar Gateway (produto Wiley), e o apresentador é editor na Wiley. Está escrito no slide; diga também.
5. Ter em mente a tensão deliberada: o editorial afirma que essas ferramentas *"are good now"*; Lau & Golder e Scherbakov medem o contrário para a etapa de busca. Isso **não** é contradição a esconder — é a discussão que o workshop existe para provocar.
6. Testar a demo do bloco 4 (sessão ao vivo com MCP pode falhar).
7. Preparar o quadro (ou uma planilha compartilhada) para os números da turma no exercício 1: quantos dos 10 primeiros aparecem nas duas listas.

**Participantes — e-mail com pelo menos uma semana de antecedência.** As contas precisam existir **antes**: criar 25 contas ao vivo trava o exercício, e o plano gratuito do Consensus e do Undermind tem limite de buscas que se gasta rápido se a pessoa ficar testando na hora.

Texto sugerido para o e-mail:

> Para o workshop do dia 19, chegue com três coisas prontas:
>
> 1. **Conta gratuita criada e testada** em consensus.app e undermind.ai — crie agora, faça **uma** busca de teste em cada e não gaste mais que isso; o plano gratuito é limitado e vamos precisar dele no dia.
> 2. **R funcionando** com `openalexR`, `litsearchr`, `httr2` e `tidyverse`. Se não conseguir instalar, tudo bem — há uma alternativa pela web para o exercício.
> 3. **Uma revisão publicada cuja lista de referências você conheça bem** — sua, do seu orientador ou do seu grupo. É o padrão-ouro contra o qual vamos medir o que as ferramentas acham.

## Perguntas que vão aparecer — tenha resposta pronta

A discussão é o objetivo, não o efeito colateral. Estas são as que têm maior chance de vir:

- *"Meu orientador disse para não usar IA nenhuma. E agora?"*
- *"Isso conta como má conduta? Preciso declarar na dissertação, ou só em artigo?"* — puxa para a palestra anterior e para a Portaria CNPq nº 2.664/2026
- *"Qual dessas você usa?"* — desviar soa evasivo; responda com o seu fluxo real
- *"Vale pagar? Qual, se eu só puder pagar uma?"*
- *"E o Google Scholar?"* — agora tem dois slides; se não perguntarem, provoque
- *"E se eu pedir para o ChatGPT com busca ativada? Resolve?"* — é o mecanismo B, não o A
- *"Quanto tempo isso realmente economiza?"* — não há slide com esse número, e é honesto dizer que a evidência mede recall e precisão, não horas

## Estrutura do repositório

```
index.qmd                        # os slides
custom.scss                      # tema reveal.js com a paleta do site (--bsl-*)
                                 #   + classes do workshop (.bsl-exercicio, .bsl-alerta, .cronometro)
_quarto.yml                      # projeto Quarto, output-dir: docs, site-url
LICENSE                          # CC BY 4.0 + licenças das figuras de terceiros
assets/qr-slides.png             # QR code do slide final (https://provetelab.org/ia-revisao-literatura/)
assets/figs/jamia-fig1-workflow.png    # Scherbakov et al. 2025, Fig. 1 (CC BY-NC)
assets/figs/jamia-fig6-desempenho.png  # Scherbakov et al. 2025, Fig. 6 (CC BY-NC)
.github/workflows/publish.yml    # render + deploy no GitHub Pages
```

Os quatro diagramas esquemáticos (mapa dos termos; mecanismos de erro; sensibilidade × precisão; cobertura das bases) são **SVG escrito à mão dentro do `index.qmd`**, em blocos ` ```{=html} `. Para editá-los, mexa nas coordenadas ali mesmo — não há arquivo separado.

## Como renderizar e publicar

```bash
quarto render          # gera docs/index.html
quarto preview         # recarrega ao salvar
```

Não há chunks executáveis: o bloco de R nos slides é ilustrativo. O render precisa apenas do Quarto (sem R, sem Python).

`docs/` está no `.gitignore` — a saída é construída pelo GitHub Actions a cada push.

## Depósito no Zenodo (fazer DEPOIS de apresentar)

O `.zenodo.json` na raiz já traz os metadados prontos: título, autoria com ORCID,
afiliação, data, idioma, `upload_type: lesson`, palavras-chave em português e inglês,
identificadores relacionados e a ressalva de licença das figuras.

Passos, na ordem:

1. Apresentar o workshop e incorporar o que a turma mostrar que precisa mudar.
2. Em <https://zenodo.org>, menu do usuário → **GitHub** → ligar o repositório
   `diogoprov/ia-revisao-literatura`.
3. Criar o *release* no GitHub: `gh release create v1.0.0 --title "..." --notes "..."`.
   O Zenodo arquiva e cunha o DOI automaticamente.
4. Conferir o registro. **Um ponto a verificar:** o identificador de licença
   `cc-by-4.0` no `.zenodo.json` não pôde ser validado contra o endpoint
   `/api/licenses` do Zenodo (bloqueado por `robots.txt` — ironia registrada).
   Se o depósito reclamar do campo, escolher *Creative Commons Attribution 4.0
   International* no formulário web; o valor do arquivo é então sobrescrito.
5. Atualizar o `version` do `.zenodo.json` a cada novo release.

O Zenodo cunha **dois** DOIs: um por versão e um *concept DOI* que sempre aponta
para a mais recente. Para citar em Lattes ou relatório, use o concept DOI.

## Licença

Slides, tema, os quatro diagramas SVG e este README sob **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.pt-br)**.

Atribuição sugerida:

> Provete DB (2026). *IA na revisão de literatura: como as ferramentas buscam, onde elas falham e como reportar.* <https://provetelab.org/ia-revisao-literatura/> — CC BY 4.0

As figuras em `assets/figs/` vêm de um artigo de acesso aberto e **mantêm a licença do original** — são **CC BY-NC 4.0**, mais restritiva que a deste repositório. O arquivo [`LICENSE`](LICENSE) detalha a procedência.

## Declaração de uso de IA

O último slide traz a declaração no formato AIdIT (Drobniak et al. 2026, doi:10.1186/s41073-026-00230-1).
