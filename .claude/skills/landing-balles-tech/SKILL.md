---
name: landing-balles-tech
description: 'Padrão, regras e fluxo da landing page da Balles Tech Energia (energia solar em Sapezal/MT, ballestech.com.br), repositório geffersonballes/ballestech-landing-page. Use em QUALQUER pedido que mude visual, texto, estrutura, simulador, diagrama, cores, seções, fotos, contatos ou publicação desta página — inclusive pedidos curtos como "muda o título do site da Balles", "tira essa seção", "coloca financiamento", "publica o site" — e também para criar páginas de campanha da Balles Tech (rural, bateria, comercial) a partir do mesmo padrão.'
---

# Landing page Balles Tech

Página de captação da **Balles Tech Energia**: energia solar fotovoltaica para casas, comércios, indústrias e propriedades rurais em **Sapezal/MT e região**. O objetivo é um só: **o visitante abrir o WhatsApp já sabendo o valor da conta de luz e o tipo de imóvel** (lead qualificado). Não há venda online nem preço fixo: a venda é por orçamento.

- Arquivo da página: `index.html` na raiz (HTML + CSS + JS num arquivo só, sem build). Imagens em `img/` (webp).
- Repositório: `geffersonballes/ballestech-landing-page`. A branch `main` é a que vai ao ar; o trabalho é feito numa branch de desenvolvimento e passa para a `main` quando o dono aprova a prévia.
- Publicação: **Hostinger** em https://ballestech.com.br (plano Premium do dono, ligado ao GitHub com implantação automática da `main`). Enquanto o plano não estiver ativo, o domínio ainda aponta para o site antigo da agência Winner (HostGator, `162.241.61.38`).
- Modelo pronto: `assets/template.html` + `assets/img/`. Detalhes do diagrama: `references/diagrama.md`. Scripts: `scripts/gerar_previa.py` (prévia em HTML único) e `scripts/verificar.js` (prints e checagens).

## REGRA DE OURO

**Toda instrução do usuário que mude a página é registrada nesta skill, na mesma alteração e no mesmo commit.** Se a instrução contradiz uma regra daqui, a regra nova substitui a antiga (apague a antiga, não deixe as duas) e entra no **Registro de decisões** com a data. A skill tem que descrever a página como ela está no repositório — se alguém abrir só a skill, deve entender a página sem ler o código.

## Identidade visual

**Direção:** página clara, limpa e confiável, com um toque de energia em movimento (faixas de luz animadas). Azul da marca transmite confiança; amarelo-sol é reservado para a ação (WhatsApp). Referência de estilo: vídeo enviado pelo dono com luz fluindo, cards interativos e controle deslizante com brilho — adaptado às cores da marca.

**Tokens CSS** (`:root` do `index.html`):

| Token | Cor | Uso |
|---|---|---|
| `--bg` | `#F6F9FE` | fundo da página |
| `--bg-2` | `#EAF1FB` | faixa da seção do diagrama |
| `--card` / `--card-2` | `#FFFFFF` / `#F1F5FB` | cartões, caixas de status |
| `--line` / `--line-2` | azul-marinho 10% / 18% | bordas |
| `--ink` | `#0B1A36` | texto principal |
| `--muted` / `--dim` | `#4A5B78` / `#6B7A93` | texto secundário / legendas |
| `--navy` / `--navy-2` | `#00297D` / `#061A45` | cartão do simulador, rodapé, botão ▶, botões de seta |
| `--accent-text` | `#0062C9` | `<em>` dos títulos, eyebrows, ícones, "+" do FAQ |
| `--blue` | `#008CEF` (azul da logo) | bateria, faixas de luz, foco, chave ligada |
| `--volt` | `#FFC21A` (amarelo-sol), hover `#FFCD3F`, texto `--volt-ink` `#1A1300` | **só** botões de ação, controle do simulador, números de economia, sol/energia no diagrama |
| coral | `#FF7A59` | energia puxada da rede no diagrama |

O amarelo **nunca** vai em texto sobre fundo claro (contraste ruim) e não é espalhado: se tudo for amarelo, o botão do WhatsApp deixa de chamar atenção.

**Tipografia:** Sora 600–800 (títulos; parte do título em `<em>` itálico 500 azul) + Inter 400–600 (texto). Google Fonts.

**Marca:** `img/logo-colorida.webp` no topo (fundo claro), `img/logo-branca.webp` no rodapé (fundo azul-marinho), `img/favicon.png`. Fotos: **somente fotos reais de obras** (`img/projeto1..11.webp`). Nada de banco de imagens.

**Componentes:** botões em pílula (`.btn-volt` amarelo para ação; `.btn-ghost` branco); selo `.pill`; eyebrow com bolinha amarela; cartão do simulador azul-marinho com borda em degradê amarelo→azul; cards de serviço brancos; carrossel com scroll-snap; FAQ com `<details>`; rodapé azul-marinho; botão flutuante verde do WhatsApp.

**Interações que devem ser mantidas:**
- Cabeçalho fixo que ganha fundo ao rolar.
- Faixas de luz (SVG `.beams`) animadas no topo e na chamada final.
- Elementos revelam ao rolar (`.rv` + IntersectionObserver).
- **Simulador**: controle R$ 150–20.000, tipo de imóvel, resultado ao vivo, botão "Quero minha proposta" com WhatsApp pré-preenchido (valor + tipo).
- **Diagrama "um dia na sua casa"**: hora do dia arrastável, ▶/⏸ que passa o dia (toca sozinho uma vez ao aparecer), chave de bateria, energia painéis → inversor → **dentro da casa**, à noite **a luz do cômodo acende** e, com bateria, a energia **sai da bateria → inversor → casa**; números usam o sistema do simulador. Ver `references/diagrama.md`.
- Carrossel de projetos com setas.
- Todos os botões de WhatsApp com `data-msg` própria.
- `prefers-reduced-motion` desliga animações.

## Ordem das seções

1. Cabeçalho (logo, menu: Simulador · Veja funcionando · Serviços · Projetos · Dúvidas, botão "Pedir orçamento").
2. **Topo** (`.hero`): selo "Energia solar em Sapezal e região – MT", título "Sua conta de luz pode cair *até 95%*.", subtítulo, números (+300 projetos realizados · 1,5 a 2,4 anos retorno médio · 25 anos de garantia de produção) **e o simulador** (`#simulador`) ao lado (desktop) ou abaixo (celular).
3. **Veja funcionando** (`#energia`): diagrama interativo.
4. **Como funciona** (`#como-funciona`): 4 passos de 1 linha.
5. **Serviços** (`#servicos`): 6 blocos (Residencial, Comercial, Rural, Industrial, Com bateria, Manutenção).
6. **Projetos** (`#projetos`): carrossel com 6 fotos reais.
7. **Dúvidas** (`#duvidas`): 4 perguntas.
8. **Chamada final**: "Pare de pagar caro na *conta de luz*" + "Enviar minha conta de luz". Logo abaixo, um cartão branco "Ainda pesquisando?" com o botão secundário (contorno, não amarelo) "Quero o Kit grátis" do **Kit Troca de Conta** (isca grátis): abre o WhatsApp com "Vim pelo site da Balles Tech e quero receber o Kit Troca de Conta grátis" (a automação capta o contato e manda o PDF `kit/Kit-Troca-de-Conta_Balles-Tech.pdf`) e registra o evento `kit_download` (dataLayer e `fbq trackCustom KitDownload`). O WhatsApp continua sendo o botão principal.
9. Rodapé (contato, endereço) + WhatsApp flutuante.

A página deve continuar **curta**: ~5.300 px de altura no celular (375 px). Acima de ~6.500 px, avise o dono antes.

## Conteúdo e regras de copy

**Promessa central:** reduzir a conta de luz em até 95% com energia solar, sem dor de cabeça — a Balles Tech cuida de projeto, homologação, instalação e suporte. "A burocracia é nossa."

**Nunca prometer:**
- "conta zerada" (pela Lei 14.300 sobram taxa mínima, iluminação pública e parte da tarifa de rede);
- valor exato de economia ou preço sem visita técnica — todo número do simulador é "estimativa";
- financiamento, prazos de instalação, marcas de equipamento ou condições que o dono não informou.

**Nunca inventar** depoimentos, números, clientes, prêmios ou certificações. Dado faltando vira marcador visível `[PREENCHER: ...]` ou `[CONFIRMAR: ...]` e o dono é avisado. Depoimentos só com texto, nome e cidade fornecidos pelo dono.

**Estilo:** português do Brasil, frases curtas e concretas, foco em economia e tranquilidade (não em tecnologia), sem adjetivos vazios.

**Dados do negócio:**
- Empresa: Balles Tech Energia — energia solar fotovoltaica. Atende Sapezal/MT e região.
- Endereço: Rua 3 de Junho, 1740SW, Quadra 136, Lote 10B, Sala 01A – Jardim Ipê, Sapezal/MT, CEP 78365-000.
- WhatsApp/telefone: (65) 99640-1269 → `5565996401269` (confirmado pelo dono em 23/11/2026) (constante `CONFIG.whatsapp`). Instagram: @ballestecnologia.
- Números em uso: +300 projetos realizados (confirmado pelo dono em 23/11/2026); retorno médio de 1,5 a 2,4 anos (confirmado pelo dono em 23/11/2026); economia de até 95%.
- **Garantia (confirmada pelo dono em 23/11/2026):** 25 anos é a **garantia de produção** (desempenho) dos painéis. A garantia do produto varia por fabricante e se consulta no datasheet de cada um — não publicar um número único. Não prometer vida útil ("duram mais de 25 anos").
- Serviços: residencial, comercial, rural/agronegócio, industrial, sistemas com bateria, manutenção e limpeza.
- Venda: **WhatsApp**, por orçamento (sem preço publicado). Visita técnica gratuita e sem compromisso.
- Parâmetros do simulador (`CONFIG`): tarifa R$ 1,19/kWh (concessionária local, informada pelo dono em 23/11/2026), economia 86% da conta, 125 kWh/mês por kWp, painel 580 W, bateria 10 kWh.

## Pendências

- [x] Dono aprovou a versão atual; ela está na `main` (23/11/2026).
- [ ] Dono contratar o plano **Premium** da Hostinger; depois: criar o site, ligar Git com implantação automática da `main`, trocar o registro A do domínio para o IP do plano, SSL e HTTPS.
- [ ] Depoimentos reais de clientes (seção removida até existirem).
- [x] Números e WhatsApp confirmados pelo dono: +300 projetos realizados, retorno de 1,5 a 2,4 anos, 25 anos de garantia de produção, (65) 99640-1269.
- [x] Tarifa da concessionária local: R$ 1,19/kWh (`CONFIG.tarifa`).
- [ ] Se houver financiamento/parcelamento: condições reais para incluir (a pesquisa indica que ajuda a converter).
- [ ] Outros exemplos de landing pages de energia solar que o dono vai enviar para análise.

## Fluxo de trabalho técnico

1. **Editar** o `index.html` (e imagens em `img/`, sempre webp). Valores de negócio só na `CONFIG`; cores só nos tokens.
2. **Testar** servindo a pasta (`python3 -m http.server 8765`) e rodando `node .claude/skills/landing-balles-tech/scripts/verificar.js http://localhost:8765/ <pasta-no-scratchpad>`: prints em 375 px e 1280/1366 px, diagrama em 3 horários. Precisa dar **zero erros no console** e **scrollWidth = largura** nas duas larguras. **Olhe os prints.** Arquivos de teste ficam no scratchpad, nunca no repositório.
3. **Atualizar esta skill** (conteúdo que mudou + linha no Registro de decisões) e, se o padrão mudou, o `assets/template.html`.
4. **Prévia para o dono**: `python3 .claude/skills/landing-balles-tech/scripts/gerar_previa.py . <saida>.html` e enviar o arquivo.
5. **Commit em português** com página e skill juntas, **push** na branch de desenvolvimento. Passar para a `main` só com aprovação do dono.
6. **Conferir no ar** (depois que a `main` estiver ligada à Hostinger): `curl -s https://ballestech.com.br/ | grep -o "<title>[^<]*"` e um texto que mudou, a cada 15 s por até 3 min. **Se não publicar:** a sessão principal confere pelo conector Hostinger a implantação Git do site (status, último deploy, forçar nova implantação) e limpa o cache; se ainda falhar, relata ao dono. O domínio ainda servir o site antigo (React da Winner) significa que o DNS não foi trocado — não é falha de deploy.

**DNS (Hostinger):** só a sessão principal mexe, e só no registro do site (A `@`), anotando o valor antigo. **Nunca** tocar em MX, TXT (SPF, verificações Google), DKIM `hostingermail-*`, `autodiscover`, `autoconfig`, `_dmarc`, nem nos subdomínios `naoerremais` e `docenciacriativa` (outros projetos). O `.htaccess` bloqueia `.md`, `.json`, `.yml`, `.py`, `.sh`, `.log`, `.git` e `.claude`, desliga a listagem de pastas e envia os cabeçalhos de segurança (nosniff, X-Frame-Options, Referrer-Policy, Permissions-Policy, CSP básica e HSTS) — mantenha. Script de CDN entra sempre com versão fixa e `integrity` (SRI).

**Autonomia (regra do dono):** reversível → faça direto. Irreversível (apagar site/arquivos/e-mails, resetar DNS inteiro, cancelar/alterar planos, force-push, apagar branch) → explique e espere um "sim". **Compras e pagamentos sempre ficam com o dono.**

## Equipe de subagentes

Definidos em `.claude/agents/`:
- `copywriter-balles-tech` — textos da página.
- `designer-interacoes` — visual, layout, animações e celular.
- `conteudo-balles-tech` — lê materiais (PDF, áudio, vídeo, Drive) e extrai dados.
- `qa-publicacao` — testa, faz commit/push e confere no ar quando pedido.

Regras de orquestração estão no `CLAUDE.md` da raiz.

## Páginas de campanha

Para uma página focada (ex.: produtor rural, bateria contra queda de luz): copie `assets/template.html` e `assets/img/`, mantenha visual, simulador e diagrama, pré-selecione o tipo no simulador (e a bateria, se for o tema), troque título, fotos e `data-msg` ("Vim pela página de energia rural") e corte o que não serve ao tema.

## Página /ia/ (automações com IA e infoprodutos)

Página separada em `ia/index.html` (endereço `ballestech.com.br/ia/`), para o lado de tecnologia da Balles Tech: CRM, painel de métricas, automações com IA e infoprodutos. Também é o site usado nas inscrições em programas de crédito de IA.

- **Mesma identidade visual da página principal** (dono, 07/12): fundo claro `#F6F9FE`, texto `#0B1A36`, azul-marinho `#00297D`/`#061A45` nos cartões de infoprodutos, na chamada final e no rodapé, azul de texto `#0062C9` nos destaques, amarelo-sol só nos botões, logo colorida. Por cima disso, elementos 3D: fundo com Three.js (r128, cdnjs) desenhando uma rede de nós e conexões em azul bem suave com pulsos amarelos, que gira com o mouse e a rolagem; cards que inclinam com o mouse.
- **Celulares 3D no topo** com gravações reais dos painéis do dono (`ia/demo-achadinhos.mp4` = painel Achadinhos da Lay; `ia/demo-anuncios.mp4` = painel Balles Sale), em loop e sem som, como GIF. Giram com o mouse ou o dedo. Os trechos foram cortados para não mostrar notificações do celular nem IDs de conta de anúncio; ao trocar os vídeos, confira isso de novo.
- **Seções**: topo com celulares → Automações (CRM, painel, automações com IA) → Painéis funcionando (os dois painéis explicados) → Infoprodutos → Como funciona (3 passos) → chamada final → rodapé.
- Contato: WhatsApp `5565996401269` (constante `CONFIG`) e `acessos@ballestech.com.br`. Sem clientes, números ou preços inventados: só entram se o dono informar.
- **Onde está no ar** (dono, 07/12): enquanto o domínio principal não tem hospedagem, a página `/ia/` é publicada sozinha em **https://ia.ballestech.com.br** pelo GitHub Pages, com a automação `.github/workflows/pages-ia.yml` (publica só `ia/` + logo e favicon a cada push na `main`). DNS: registro CNAME `ia` → `geffersonballes.github.io.` na Hostinger. Quando o plano Premium entrar, a `/ia/` passa a sair também em `ballestech.com.br/ia/`.
- No celular, os chips e o botão "Ver os painéis" do topo ficam escondidos para os celulares 3D aparecerem logo.

## Registro de decisões

| Data | Decisão |
|---|---|
| 2026-11-18 | Substituir o site em React da agência Winner por uma landing estática própria, versionada no GitHub e publicada pela Hostinger do dono. |
| 2026-11-18 | Removido do DNS o IP `2.57.91.91` (página padrão da Hostinger, sem SSL); o domínio aponta só para `162.241.61.38` (site atual) até a troca para o plano próprio. |
| 2026-11-18 | Hospedagem: o dono vai contratar o plano Premium da Hostinger (caminho 1); a página não depende mais da Winner. |
| 2026-11-18 | Simulador de economia com WhatsApp pré-preenchido (valor da conta + tipo de imóvel). |
| 2026-11-18 | Só fotos reais de obras; depoimentos com foto de banco de imagens foram removidos; depoimentos só reais. |
| 2026-11-18 | Página encurtada (~10.800 → ~5.300 px no celular): saíram "Por que a Balles Tech" e depoimentos; serviços em blocos curtos; projetos em carrossel; FAQ com 4 perguntas. |
| 2026-11-18 | Simulador movido para o topo (acima da dobra). |
| 2026-11-18 | Criado o diagrama interativo "um dia na sua casa", inspirado no vídeo de referência do dono. |
| 2026-11-18 | Verde-limão neon rejeitado: usar a paleta da marca (azul-marinho, azul da logo, amarelo-sol). |
| 2026-11-18 | Fundo claro adotado (a versão escura foi substituída). |
| 2026-11-18 | Diagrama: energia sai do inversor para dentro da casa; à noite a luz acende e, com bateria, a energia sai da bateria → inversor → casa. |
| 2026-11-18 | Autonomia: reversível faz direto; irreversível pede "sim"; compras ficam com o dono. |
| 2026-11-19 | Criada a skill `landing-balles-tech` com template, imagens e scripts de prévia/verificação. |
| 2026-11-23 | Vídeo do "Virality Predictor" avaliado e descartado para a landing. |
| 2026-11-23 | Projeto organizado para trabalhar com 4 subagentes; adotada a REGRA DE OURO (toda instrução que muda a página é registrada aqui no mesmo commit). |
| 2026-11-23 | Dono aprovou a página atual (fundo claro, diagrama com luz e bateria); tudo passou para a `main`, inclusive skill, CLAUDE.md e subagentes. |
| 2026-11-23 | Correções do teste, pedidas pelo dono: no diagrama, o sol e a lua não passam mais sobre nenhum texto (rótulos "Painéis", "Sua casa" e "Rede" mudaram de lugar; lua na metade direita do céu); números de reserva do simulador iguais ao cálculo de R$ 800 (R$ 8.256/ano, R$ 688/mês, 6,4 kWp, 12 painéis). |
| 2026-11-23 | Garantia: "até 25 anos de garantia" virou "25 anos de garantia de produção" (topo e FAQ). Garantia do produto varia por fabricante (datasheet); vida útil não é prometida. |
| 2026-11-23 | Dono aprovou as correções (diagrama, simulador, garantia); passaram para a `main`. |
| 2026-11-23 | Dono confirmou "mais de 300 projetos realizados" (topo diz "projetos realizados") e a tarifa local de R$ 1,19/kWh na `CONFIG`; com R$ 800 o simulador passa a mostrar 5,4 kWp e 10 painéis. |
| 2026-11-23 | Retorno médio confirmado pelo dono: 1,5 a 2,4 anos (topo e FAQ; antes 3 a 5 anos). Diagrama mantido como está, mesmo gerando mais que o consumo num dia de sol (créditos sobrando): decisão do dono. |
| 2026-11-23 | WhatsApp corrigido para (65) 99640-1269 (`5565996401269`): o número antigo da página estava sem o 9 do celular. |
| 2026-11-23 | Dono aprovou tarifa R$ 1,19, +300 projetos realizados, retorno de 1,5 a 2,4 anos e WhatsApp (65) 99640-1269; passaram para a `main`. |
| 2026-12-07 | Criada a página `/ia/` (automações com IA, CRM, painel de métricas e infoprodutos); dono pediu versão interativa e imersiva com elementos 3D e os vídeos dos painéis como GIF. |
| 2026-12-07 | Dono pediu a página `/ia/` com o mesmo fundo e identidade da Balles Tech: voltou ao fundo claro e às cores da marca; ficaram os elementos 3D, os celulares com os vídeos e a inclinação dos cards. |
| 2026-12-07 | Dono aprovou e mandou publicar a `/ia/`; sem hospedagem no domínio, escolheu publicá-la em `ia.ballestech.com.br` pelo GitHub Pages (só os arquivos da página). |
| 2026-12-16 | Dono pediu o botão de download do Kit Troca de Conta (isca grátis) no fim da landing: cartão "Ainda pesquisando?" abaixo da chamada final, botão secundário, PDF em `kit/`. Página no celular foi para ~6.460 px. |
| 2026-12-16 | Dono preferiu que o Kit seja entregue pelo WhatsApp (a automação manda o PDF e capta o contato) em vez de download direto. |
| 2026-12-16 | Dono pediu Pixel da Meta e Google Ads na página. Medição num só lugar (função `medir`): todo link de WhatsApp = `Contact` (Meta) e conversão `whatsapp` (Google); botão do Kit = `KitDownload` e conversão `kit`; formulário = `Lead` e conversão `formulario`. Tags só carregam com `CONFIG.pixelId` e `CONFIG.googleAds.id` preenchidos (rótulos em `CONFIG.googleAds.conversoes`). IDs ainda pendentes do dono. |
| 2026-12-16 | Pixel ligado: `1775767847176255` ("[BALLES TECH ENERGIA SOLAR] - ATIVO", conta de anúncios BALLES TECH ENERGIA SOLAR - W). Google Ads: conta própria nova 852-682-3845 criada para a Balles Tech (a 762-936-1644 é da Não Erre Mais e não deve ser usada); tag e rótulos entram quando a forma de pagamento for confirmada pelo dono. |
| 2026-12-16 | Google Ads ligado na conta própria 852-682-3845 (tag `AW-18639500785`). Conversões: "Contato WhatsApp (site)", "Formulário de orçamento (site)" e "Kit Troca de Conta (site)", contagem "Uma", rótulos em `CONFIG.googleAds.conversoes`. |
