# Tarefa: criar o site de 1 página da Zpires Concept Hair

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha salão, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Zpires Concept Hair" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 23 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548991391750?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (23) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Zpires+Concept+Hair/data=!4m7!3m6!1s0x6c2c293ae19ada75:0x79df137f2b26e39!8m2!3d-27.558081!4d-48.6266966!16s%2Fg%2F11zf3qvmtd!19sChIJddqa4TopLGwROW6y8jfxnQc
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Zpires Concept Hair — Salão de beleza em Areias</title>, e tags Open Graph:
    og:title = "Zpires Concept Hair — Salão de beleza em Areias"
    og:description = "5,0 estrelas no Google com 23 avaliações. Areias, São José."
    og:image = "https://zpires-concept-hair.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://zpires-concept-hair.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de salão de beleza: fundo claro (off-white/creme), detalhes em rosé/nude ou dourado suave, tipografia elegante com serifa nos títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Agende seu horário direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Zpires Concept Hair com letreiro", "Corte degradê feito na Zpires Concept Hair"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Zpires Concept Hair
- Tipo: Salão de beleza
- Endereço: R. São Pedro, 1215 - Lj 01 - Areias, São José - SC, 88113-250
- Bairro / cidade: Areias / São José - SC
- Telefone: 048991391750
- Link do WhatsApp (usar nos botões): https://wa.me/5548991391750?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (23 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Zpires+Concept+Hair/data=!4m7!3m6!1s0x6c2c293ae19ada75:0x79df137f2b26e39!8m2!3d-27.558081!4d-48.6266966!16s%2Fg%2F11zf3qvmtd!19sChIJddqa4TopLGwROW6y8jfxnQc
- Instagram: https://www.instagram.com/reel/DTbsAT4jCJK/?igsi=Y21od29mamJtazBn
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: 09:00–18:00
- terça-feira: 09:00–16:00
- quarta-feira: 09:00–18:00
- quinta-feira: 09:00–18:00
- sexta-feira: 08:00–18:00
- sábado: 08:00–17:00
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

### AVALIAÇÕES PARA O SITE (11 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Aline P. · 2 semanas atrás · ★★★★★
   "Uma profissional excelente com anos de experiência, muito cuidadosa e especialista em ruivos."
2. Vera M. · 2 semanas atrás · ★★★★★
   "Super indico os serviços  da profissional  zileide. Competência  aliada ao profissionalismo so tem a dar certo."
3. Larissa F. · 2 semanas atrás · ★★★★★
   "Profissional excelente. O trabalho de muita qualidade. Eu recomendo de olhos fechados"
4. Zucleide R. · 2 semanas atrás · ★★★★★
   "Otima profissional recomendo.Trabalha com otimos produtos e tem uma vasta experiência."
5. Bruno F. · 2 semanas atrás · ★★★★★
   "Profissional muito experiente e agradável. Trabalha c ótimas linhas de produtos."
6. Jéssica O. · um mês atrás · ★★★★★
   "Zileide profissional maravilhosa, entende realmente de cabelos e salvou o meu cabelo que tinha tido corte químico em outro local."
7. Hendrich K. · 3 semanas atrás · ★★★★★
   "Eu recomendo ela é uma super profissional 👏🏻👏🏻👏🏻👏🏻faz tudo com muito amor e carinho 🙏🙏"
8. Carla C. · 2 semanas atrás · ★★★★★
   "A Zileide é uma excelente profissional. Suas técnicas são modernas e completamente consciente para cada tipo de cabelo. Seu corte é impecável. É super detalhista nos acabamentos. Sem contar nos produtos de alta qualidade ulitizados no seu salão. Sou cliente desde muito tempo e recomendo de olhos fechados."
9. Andreza T. · 3 semanas atrás · ★★★★★
   "Ótima  ambiente. Dona Zileide é atenciosa e experiente no q faz. Saio já pensando em voltar não deixa a desejar 😊😊"
10. Karina B. · 2 meses atrás · ★★★★★
   "A Zileide é uma profissional maravilhosa! Faz um excelente trabalho com alinhamento de fios, coloração, mechas, corte e entende muito de tratamentos e terapias capilares. Sou cliente e super indico!"
11. Shirlei D. · 2 meses atrás · ★★★★★
   "Obrigada por salvar o meu cabelo, depois de suas mãos ele parou de cair e está lindo."
