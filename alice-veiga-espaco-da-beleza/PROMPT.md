# Tarefa: criar o site de 1 página da Alice Veiga Espaço Da Beleza

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha salão, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Alice Veiga Espaço Da Beleza" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "4,8 no Google · 68 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548984660469?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (68) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Alice+Veiga+Espa%C3%A7o+Da+Beleza/data=!4m7!3m6!1s0x952749d8f5ed914f:0x1b7d4dca1988509!8m2!3d-27.5921518!4d-48.6113987!16s%2Fg%2F11b7qb6d5l!19sChIJT5Ht9dhJJ5URCYWYodzUtwE
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Alice Veiga Espaço Da Beleza — Salão de beleza em Campinas</title>, e tags Open Graph:
    og:title = "Alice Veiga Espaço Da Beleza — Salão de beleza em Campinas"
    og:description = "4,8 estrelas no Google com 68 avaliações. Campinas, São José."
    og:image = "https://alice-veiga-espaco-da-beleza.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://alice-veiga-espaco-da-beleza.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de salão de beleza: fundo claro (off-white/creme), detalhes em rosé/nude ou dourado suave, tipografia elegante com serifa nos títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Agende seu horário direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Alice Veiga Espaço Da Beleza com letreiro", "Corte degradê feito na Alice Veiga Espaço Da Beleza"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Alice Veiga Espaço Da Beleza
- Tipo: Salão de beleza
- Endereço: Rua Papa João XXIII, 75, R. Papa João XXIII, 440 - Campinas, São José - SC, 88101-340
- Bairro / cidade: Campinas / São José - SC
- Telefone: 048984660469
- Link do WhatsApp (usar nos botões): https://wa.me/5548984660469?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 4,8 (68 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Alice+Veiga+Espa%C3%A7o+Da+Beleza/data=!4m7!3m6!1s0x952749d8f5ed914f:0x1b7d4dca1988509!8m2!3d-27.5921518!4d-48.6113987!16s%2Fg%2F11b7qb6d5l!19sChIJT5Ht9dhJJ5URCYWYodzUtwE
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

### Fotos enviadas (pasta fotos/) — 2 fotos postadas pelo próprio estabelecimento
- fotos/01.jpg
- fotos/02.jpg

### AVALIAÇÕES PARA O SITE (9 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Claudia B. · 2 anos atrás · ★★★★★
   "Frequento o salão da Alice Veiga a 3 anos  e posso dizer que adoro o trabalho dela, minha manicure 😍, o meu cabelo feito com carinho por um profissional ótimo, e sem falar da minhas sobrancelha feita pela própria Alice😍😍… profissionais de qualidade!!"
2. Adriana D. · 2 anos atrás · ★★★★★
   "Adoro esse Espaço, sempre fui muito bem atendida, profissionais muito simpáticos, capacitados, a gente se sente em casa e ainda sai linda de lá. Super indico! Nota 10"
3. Glaciela S. · 3 anos atrás · ★★★★★
   "Foi indicação da minha colega de trabalho. Cortei meu cabelo cacheado com a cabeleireira Maria e gostei muito. Todos simpáticos e atenciosos. Salão bonito e bem equipado. Vou voltar!"
4. Maria K. · 3 anos atrás · ★★★★★
   "Mãos d fada da profissional Maria com um corte perfeito para os meus cabelos. Ambiente tranquilo e preço acessivel"
5. Cassia S. · 4 anos atrás · ★★★★★
   "Não tive a oportunidade de fazer nada ainda por causa do recesso de ano novo. Mas assim que os atendimentos voltaram irei agendar."
6. DEISE A. · 2 anos atrás · ★★★★★
   "Lugar incrível!
   Profissionais altamente qualificados!
   Ambiente agradável e acolhedor !
   Super recomendo!"
7. Silvia E. · 5 anos atrás · ★★★★★
   "Amo esse salão. Equipe maravilhosa! Ótimos preços e ótimo atendimento. Super recomendo 😸"
8. Cristiane K. · 3 anos atrás · ★★★★★
   "Profissionais competentes e atenciosos.  Produtos de qualidade  e resultados excelentes."
9. Valquiria A. · 7 anos atrás · ★★★★★
   "Amei, Alice e uma linda profissional, admirável, força, responsabilidade e dedicação no que faz💯🔝👏👏👏"
