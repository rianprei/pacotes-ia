# Tarefa: criar o site de 1 página da Studio Mix Centro de Beleza

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha salão, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Studio Mix Centro de Beleza" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "4,8 no Google · 118 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548988557800?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (118) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Studio+Mix+Centro+de+Beleza/data=!4m7!3m6!1s0x9527494866bd3657:0x23d6b854a1acb41f!8m2!3d-27.5535964!4d-48.6238072!16s%2Fg%2F11gsmvxc_j!19sChIJVza9ZkhJJ5URH7SsoVS41iM
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Studio Mix Centro de Beleza — Salão de beleza em Areias</title>, e tags Open Graph:
    og:title = "Studio Mix Centro de Beleza — Salão de beleza em Areias"
    og:description = "4,8 estrelas no Google com 118 avaliações. Areias, São José."
    og:image = "https://studio-mix-centro-de-beleza.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://studio-mix-centro-de-beleza.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de salão de beleza: fundo claro (off-white/creme), detalhes em rosé/nude ou dourado suave, tipografia elegante com serifa nos títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Agende seu horário direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Studio Mix Centro de Beleza com letreiro", "Corte degradê feito na Studio Mix Centro de Beleza"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Studio Mix Centro de Beleza
- Tipo: Salão de beleza
- Endereço: R. Jardim Recreio, 790 - Areias, São José - SC, 88113-630
- Bairro / cidade: Areias / São José - SC
- Telefone: 048988557800
- Link do WhatsApp (usar nos botões): https://wa.me/5548988557800?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 4,8 (118 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Studio+Mix+Centro+de+Beleza/data=!4m7!3m6!1s0x9527494866bd3657:0x23d6b854a1acb41f!8m2!3d-27.5535964!4d-48.6238072!16s%2Fg%2F11gsmvxc_j!19sChIJVza9ZkhJJ5URH7SsoVS41iM
- Instagram: não tem (não mostrar)
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: Fechado
- terça-feira: 09:00–19:00
- quarta-feira: 09:00–19:00
- quinta-feira: 09:00–19:00
- sexta-feira: 09:00–19:00
- sábado: 09:00–17:00
- domingo: Fechado

### Fotos enviadas (pasta fotos/) — 12 fotos postadas pelo próprio estabelecimento
- fotos/01.jpg
- fotos/02.jpg
- fotos/03.jpg
- fotos/04.jpg
- fotos/05.jpg
- fotos/06.jpg
- fotos/07.jpg
- fotos/08.jpg
- fotos/09.jpg
- fotos/10.jpg
- fotos/11.jpg
- fotos/12.jpg

### AVALIAÇÕES PARA O SITE (28 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Ketlly K. · 6 meses atrás · ★★★★★
   "Thiago e Maria ótimos profissionais, atendimento de excelência e cuidado com o cliente…
   Recomendo de olhos fechados!"
2. Juliana M. · um ano atrás · ★★★★★
   "Sou cliente há bastante tempo e sempre fui muito bem atendida. Desejo muito sucesso para vocês! O salão é excelente, e as manicures são maravilhosas.
   Gosto de ser atendida pela Maria também ❤️"
3. Mari M. · um ano atrás · ★★★★★
   "Conheci o salão da Maria Dutra em 2011 qdo estava transacionando do preto para o loiro . Ela foi a única que dxou meu cabelo totalmente loiro do jeito que queria. Hoje estou saindo da progressiva para meus cachinhos naturais, e mais uma vez estou fazendo o processo com ela."
4. Giovanna S. · um ano atrás · ★★★★★
   "Já estive no local algumas vezes para fazer botox e sempre fui bem atendida pela recepção, e pelo Thiago que realiza o procedimento. Muito bom!"
5. Fatima D. · um ano atrás · ★★★★★
   "Fiquei surpresa com a recepção e atendimento dos profissionais, tudo perfeito, esse salão é alto padrão.
   Amei tudooo e com certeza voltarei outras vezes."
6. Manuela M. · 11 meses atrás · ★★★★★
   "Nunca vi um atendimento tão humanizado! Excelência em todos os sentidos! Parabéns por tudo!"
7. Laay L. · um ano atrás · ★★★★★
   "Ótimo atendimento da profissional Rita, amei o resultado do meu cabelo, super indico. Com certeza voltarei mais vezes!!!"
8. Sara C. · 5 anos atrás · ★★★★★
   "Muito bom o atendimento, recomendo. Pedi que a moça cortasse apenas as pontas do meu cabelo e foi exatamente o que ela fez, diferente de alguns salões que você pede e mesmo assim retiram um grande pedaço. Fora os mimos para as clientes como espumante e cafezinho. ✨🍸"
9. Lohrane F. · 5 anos atrás · ★★★★★
   "Maravilhoso. Atendimento excelente em todos os momentos. Avaliam e explicam tudo que pode ser feito no seu cabelo de acordo com o resultado que procuramos e ainda tem os mimos ... Gente ... Perfeito. Preço justo. Adorei. Obrigada Maria me senti super bem cuidada e mimada no espaço de vocês."
10. Juliana R. · 3 anos atrás · ★★★★★
   "Atendimento maravilhoso! Ambiente acolhedor, com profissionais gentis e atenciosas. Recomendo!"
11. Mayara S. · um ano atrás · ★★★★★
   "Ótimo atendimento e pontualidade. Todos muito simpáticos e com entrega excepcional do trabalho. Podem confiar!"
12. Regiane M. · um ano atrás · ★★★★★
   "O espaço é lindo e o atendimento excelente! Faço unhas e corto os cabelos também, adoro todos os serviços."
13. Ingrid G. · 6 anos atrás · ★★★★★
   "Excelente lugar para cuidar dos cabelos. Faço as minhas mechas a anos com a Juli e sempre saio muito satisfeita. O atendimento é nota 10 e os profissionais são de confiança. Super recomendo!!"
14. Elisa S. · 5 anos atrás · ★★★★★
   "_Não gostava de frequentar salão de beleza. Mas desde a primeira vez que entrei no Mix, há quase 8 anos atrás, fui conquistada. Me sinto muito diva. Pois vocês tem o melhor atendimento. O mais top de todos. E o domínio do que estão fazendo._ *Amo ser cliente Studio Mix*✨💕"
15. Thays O. · um ano atrás · ★★★★★
   "Sempre muito bem recebida, são atenciosos e entregam tudo com carinho e qualidade. ❤️"
16. A T. · 4 anos atrás · ★★★★★
   "NOTA 1.000🌈 Atendimento  ⭐⭐⭐⭐⭐
   Profissionais super simpáticos e atenciosos.
   
   Serviços prestados são de alta qualidade.
   
   Ambiente seguro, super limpo e elegante me sinto plena."
17. Cristiane D. · um ano atrás · ★★★★★
   "O atendimento no salão de beleza é excelente. Os profissionais são  competentes,  educados e gentis.  Parabéns!!! 👏"
18. Lisi S. · um ano atrás · ★★★★★
   "Rita profissional muito atenciosa e ouvinte! Fez corte maravilhoso usando todas referências que dei! Adorei!!!"
19. Bruno A. · 8 anos atrás · ★★★★★
   "Ótimo local, confortável, pessoal atende bem e são muito atenciosos. O corte de cabelo é show e o preço é muito bom pelo serviço oferecido. Vale muito a pena, recomendo."
20. Ana D. · um ano atrás · ★★★★★
   "Maravilhosa, atendimento perfeito, profissional muito atencioso e a recepção excelente😻"
21. Cristiane C. · um ano atrás · ★★★★★
   "Ambiente acolhedor,colaboradoras simpáticas e competentes.sou cliente há 6 anos e super indico o Studio mix😉😉"
22. Géssica G. · 2 anos atrás · ★★★★★
   "Uma ótima experiência! Fiz mechas no salão e ficaram lindas. Atendimento vip. Obrigada!"
23. Nathalia L. · um ano atrás · ★★★★★
   "Amo! Profissionais excelentes, ambiente acolhedor, elegante e divertido. Vale cada centavo!"
24. Andrieli B. · um ano atrás · ★★★★★
   "Frequento o salão e gosto muito. São muito simpáticas e o atendimento é excelente. Recomendo!"
25. SUELI M. · 5 anos atrás · ★★★★★
   "Ambiente limpo, muito bem decorado. Atendentes, recepção, manicures e cabeleireiras fazem ótimo serviço. Atendimento diferenciado: água, café, coquetel . recomendo"
26. Mislaine I. · um ano atrás · ★★★★★
   "Espaço maravilhoso,  excelente atendimento, produtos de alta qualidade e preço acessível."
27. Rose T. · 5 anos atrás · ★★★★★
   "Muito bem recepcionada! Profissional Jhuly super competente e prestativa!
   Atendimento nota 10🔝👏👏
   SUPER INDICO 🌻🌻"
28. Claudia L. · 3 anos atrás · ★★★★★
   "Lugar aconchegante, super atenciosos os profissionais, trabalho maravilhoso! Super recomendo"
