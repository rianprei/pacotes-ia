# Tarefa: criar o site de 1 página da Studio Wela

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha salão, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Studio Wela" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "4,9 no Google · 53 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548996910245?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (53) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Studio+Wela/data=!4m7!3m6!1s0x95274900549170e3:0xf60d358d8ff88df5!8m2!3d-27.5944397!4d-48.6144903!16s%2Fg%2F11w8kvhdfm!19sChIJ43CRVABJJ5UR9Y34j401DfY
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Studio Wela — Salão de beleza em Kobrasol</title>, e tags Open Graph:
    og:title = "Studio Wela — Salão de beleza em Kobrasol"
    og:description = "4,9 estrelas no Google com 53 avaliações. Kobrasol, São José."
    og:image = "https://studio-wela.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://studio-wela.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de salão de beleza: fundo claro (off-white/creme), detalhes em rosé/nude ou dourado suave, tipografia elegante com serifa nos títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Agende seu horário direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Studio Wela com letreiro", "Corte degradê feito na Studio Wela"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Studio Wela
- Tipo: Salão de beleza
- Endereço: Av. Delamar José da Silva, 85 - Kobrasol, São José - SC, 88102-100
- Bairro / cidade: Kobrasol / São José - SC
- Telefone: 048996910245
- Link do WhatsApp (usar nos botões): https://wa.me/5548996910245?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 4,9 (53 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Studio+Wela/data=!4m7!3m6!1s0x95274900549170e3:0xf60d358d8ff88df5!8m2!3d-27.5944397!4d-48.6144903!16s%2Fg%2F11w8kvhdfm!19sChIJ43CRVABJJ5UR9Y34j401DfY
- Instagram: não tem (não mostrar)
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: Fechado
- terça-feira: 09:00–19:00
- quarta-feira: 09:00–19:00
- quinta-feira: 09:00–19:00
- sexta-feira: 09:00–19:00
- sábado: 09:00–19:00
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

### AVALIAÇÕES PARA O SITE (25 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Elimar P. · 2 semanas atrás · ★★★★★
   "A experiência no salão com Raquel e Marcia foi ótima; elas fazem um trabalho impecável."
2. Fatima P. · Editado 2 meses atrás · ★★★★★
   "A manicuri Márcia merece 1000 estrelas.
   Cutícula muito bem feita, esmaltaçao impecável.
   Fiz uma hidratação com e um corte com a profissional Raquel,  estou muitíssima feliz com meus cabelos."
3. Cleusa C. · um mês atrás · ★★★★★
   "Excelente..mto tempo q eu frequento o salão...profissional  competente...uma parceria  p vida toda."
4. Ana Q. · um mês atrás · ★★★★★
   "Sou cliente da Raquel faz anos. Ela tem muita técnica e profissionalismo e sabe fazer cortes modernos!"
5. Cibele R. · um mês atrás · ★★★★★
   "Atendimento excelente, ótimas profissionais, amo fazer meu cabelo e q unha lá com as meninas"
6. Maite G. · 3 semanas atrás · ★★★★★
   "Amei, qualidade do atendimento muito boa. As meninas são maravilhosas.
   Márcia arrasa na unha."
7. Jocelia P. · um mês atrás · ★★★★★
   "Muito bom atendimento .
   Excelente  manicure
   Espaço agradável e aconchegante.
   Suoer recomendo."
8. Michelle S. · um mês atrás · ★★★★★
   "Amei o atendimento às meninas muito educadas e simpáticas, fiz meu cabelo e amei o resultado"
9. Rosangela C. · 4 semanas atrás · ★★★★★
   "Studio maravilhoso, atendimento especial, cabeleireira super profissional e manicure ótima"
10. Fernanda F. · 8 meses atrás · ★★★★★
   "A Raquel é muito atenciosa, uma pessoa muito alto astral!!! Eu e minha filha adoramos o atendimento dela, sempre voltamos porque ela entende exatamente o que a gente quer, orienta no que as vezes não vai funcionar e direciona para o que realmente fica bom para o nosso estilo."
11. Beatriz V. · 8 meses atrás · ★★★★★
   "Eu amo!!
   A Raquel é super atenciosa, ela faz cortes maravilhosos e amo retocar o meu ruivo com ela!!
   E claro a Samantha sempre deixando as minhas unhas impecáveis!"
12. Valmira A. · 9 meses atrás · ★★★★★
   "Profissional maravilhosa,sempre atenciosa, produtos de alta qualidade.
   Salão com estrutura para atender e tratamentos capilares excelentes.Atendimento nota Mil.
   Sou cliente há 25 anos e não troco essa mega profissional (Raquel) por nenhuma."
13. Ivair G. · 8 meses atrás · ★★★★★
   "Para minha surpresa também fazem corte masculino. Ficou ótimo.  Além do profissionalismo,  um atendimento de excelência, uma boa conversa, e um excelente capuccino. Show de bola."
14. Adivaldo A. · 8 meses atrás · ★★★★★
   "Corto o meu cabelo a muito tempo com a Raquel,  não tem ninguém que sempre acerte no corte como
   ela. Excelente profissional.  Recomendo."
15. MICHELI H. · 8 meses atrás · ★★★★★
   "O ambiente e muito acolhedor, os servicos sao maravilhosos. Super recomendo. Tratamento vip. A Raquel sempre fazendo o melhor, muito simpatica e sincera. Sou cliente a muito tempo e nao abro mao do atendimento da Raquel."
16. PAULA V. · 8 meses atrás · ★★★★★
   "O atendimento é maravilhoso. Trabalho realmente profisional e ao mesmo tempo acolhedor. Cabeleireira  e manicure excelente. Realmente recomendo."
17. Ana A. · um ano atrás · ★★★★★
   "Equipe maravilhosa, atendimento vip. Meu cabelo ganhou vida nas mãos poderosas da Raquel e com esses produtos excelentes. Por que lavar os cabelos em casa se posso desfrutar de um gostoso momento no Studio Wela. Parabéns equipe top. Desejo que Deus continue abençoando vocês. ❤️❤️"
18. Raiane S. · um ano atrás · ★★★★★
   "Conheci o espaço por causa da campanha do outubro rosa. Fui para cortar o cabelo e realizar minha doação.
   Adorei a iniciativa da Raquel e adorei o atendimento. Recomendo e pretendo voltar."
19. Jane T. · 8 meses atrás · ★★★★★
   "Ótimo a Raquel me surpreende cada dia, sempre se inovando é um salão com ótimos profissionais."
20. Ana L. · 10 meses atrás · ★★★★★
   "Raquel sempre gentil, preços justos, qualidade e produtos garantidos! Eu e minha filha somos clientes há anos. Super indico."
21. Rosângela S. · 10 meses atrás · ★★★★★
   "Sou cliente há 30 anos, lugar aconchegante e os profissionais são muito bem preparados. Recomendo!"
22. Myriam O. · um ano atrás · ★★★★★
   "Profissionais excelentes, e ambiente aconchegante. Lugar onde me sinto muito bem!"
23. Marcia M. · um ano atrás · ★★★★★
   "Studio super aconchegante ,com profissionais maravilhosos,com ótimo atendimento e com produtos de qualidade ♥️super indico"
24. Marian N. · 2 anos atrás · ★★★★★
   "Local tranquilo, profissionais excelentes, trabalho impecável, atendimento diferenciado."
25. Carla S. · um dia atrás · ★★★★★
   "Local super acolhedor.
   A profissional,super simpática e faz somente o que a cliente pede .
   Sou do Balneário Arroio do Silva ,para cortar meu cabelo com essa mulher maravilhosa."
