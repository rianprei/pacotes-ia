# Tarefa: criar o site de 1 página da Mosart Beauty Center - Mechas - Salão de Beleza

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha salão, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Mosart Beauty Center - Mechas - Salão de Beleza" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "4,9 no Google · 324 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548996057374?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (324) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Mosart+Beauty+Center+-+Mechas+-+Sal%C3%A3o+de+Beleza/data=!4m7!3m6!1s0x952735f9b506441f:0x992fdfc7395badd8!8m2!3d-27.6092307!4d-48.6474864!16s%2Fg%2F11c44dkf3b!19sChIJH0QGtfk1J5UR2K1bOcffL5k
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Mosart Beauty Center - Mechas - Salão de Beleza — Salão de beleza em Picadas do Sul</title>, e tags Open Graph:
    og:title = "Mosart Beauty Center - Mechas - Salão de Beleza — Salão de beleza em Picadas do Sul"
    og:description = "4,9 estrelas no Google com 324 avaliações. Picadas do Sul, São José."
    og:image = "https://mosart-beauty-center-mechas-salao-de-bel.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://mosart-beauty-center-mechas-salao-de-bel.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de salão de beleza: fundo claro (off-white/creme), detalhes em rosé/nude ou dourado suave, tipografia elegante com serifa nos títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Agende seu horário direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Mosart Beauty Center - Mechas - Salão de Beleza com letreiro", "Corte degradê feito na Mosart Beauty Center - Mechas - Salão de Beleza"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Mosart Beauty Center - Mechas - Salão de Beleza
- Tipo: Salão de beleza
- Endereço: Rua Luiz Fagundes, 2380 - Picadas do Sul, São José - SC, 88104-300
- Bairro / cidade: Picadas do Sul / São José - SC
- Telefone: 048996057374
- Link do WhatsApp (usar nos botões): https://wa.me/5548996057374?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 4,9 (324 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Mosart+Beauty+Center+-+Mechas+-+Sal%C3%A3o+de+Beleza/data=!4m7!3m6!1s0x952735f9b506441f:0x992fdfc7395badd8!8m2!3d-27.6092307!4d-48.6474864!16s%2Fg%2F11c44dkf3b!19sChIJH0QGtfk1J5UR2K1bOcffL5k
- Instagram: https://www.instagram.com/mosartbeautycenter?igsh=MTQ5aDJmMWgwdjRmeA%3D%3D&igsi=MTQ5aDJmMWgwdjRmeA%3D%3D&utm_source=qr
- Serviços listados no Google: api.whatsapp.com

### Horários (segunda a domingo)
- segunda-feira: sem informação no Google
- terça-feira: sem informação no Google
- quarta-feira: sem informação no Google
- quinta-feira: sem informação no Google
- sexta-feira: sem informação no Google
- sábado: sem informação no Google
- domingo: sem informação no Google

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

### AVALIAÇÕES PARA O SITE (82 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Viviane H. · 2 meses atrás · ★★★★★
   "Sou cliente desde que o salão abriu, só tenho elogios, sempre fui muito bem atendida, um espaço agradável com excelentes profissionais.
   Sempre oferecendo água, café e bolo de chocolate 😊
   Faço inclusive minhas unhas lá também, é  as meninas são maravilhosas.
   Que Deus abençoe sempre vcs e continuem entregando um excelente trabalho."
2. Francielle S. · 2 meses atrás · ★★★★★
   "Amo esse salão! Já faço meus cuidados aqui há um bom tempo e sempre saio muito satisfeita. Atendimento excelente, profissionais caprichosos e um ambiente acolhedor. Dá para perceber o carinho e a dedicação em cada detalhe. Super recomendo! ♥️"
3. Bárbara M. · 2 meses atrás · ★★★★★
   "O trabalho do Gustavo é IMPECÁVEL! Comecei a frequentar o salão depois de uma grande cagada que uma cabelereira fez e ele salvou o meu cabelo e a minha autoestima, não troco por outro! As meninas do salão são sempre muito queridas e atenciosas. 💖"
4. Júlia J. · 2 meses atrás · ★★★★★
   "atendimento humanizado, pensando no cuidado, sempre! toda a equipe maravilhosa, mas deixo menção honrosa ao Gu e a Talita que sempre fizeram o proposto. indico de olhos fechados 💘"
5. Vanessa G. · 2 meses atrás · ★★★★★
   "Maravilhoso! A equipe é incrível, o salão é super agradável e nos tratam com muito carinho! O meu cabelo é só elogios!! ❤️"
6. Jade C. · 9 meses atrás · ★★★★★
   "Eu amo estar no Mosart! Gu é o proprietário do meu cabelo há 2 anos e não troco a técnica dele por nada. Não é o tipo de cabeleireiro que vai te prometer qualquer cabelo do Instagram, ele é sincero quanto a resultado. Afinal, as referencias do Instagram tão cheias de Photoshop, né? rsrsrs A qualidade dos produtos e serviços do Mosart são impecáveis!"
7. Maria B. · um ano atrás · ★★★★★
   "Fiz o moreno iluminado e simplesmente amei o resultado! O atendimento foi maravilhoso, todos muito simpáticos e atenciosos. Estávamos sempre conversando, o que fez o tempo passar super rápido. Além disso, estavam sempre oferecendo café ou água, o que me fez sentir muito bem recebida e querida. Saí do salão me sentindo linda e muito satisfeita com o trabalho. Super recomendo!"
8. Carolina N. · um ano atrás · ★★★★★
   "Fui pelas avaliações do Google. Estava bem loira, e queria voltar p/ moreno. Deixei nas mãos do Gustavo e simplesmente ele ahazou!!! Fez do jeitinho que eu queria! Deixo um antes e depois. Parabéns a todos!"
9. Lua · um ano atrás · ★★★★★
   "Trabalho excelente! Meu cabelo estava em estado crítico, com três cores diferentes. Agendei um moreno iluminado, mas infelizmente não passou pelo teste de mecha. Graças ao Gustavo, obtive um resultado incrível: ele corrigiu a cor e fez um iluminado sutil. Super indico esse salão! Além do resultado incrível, o atendimento foi excepcional. Já estou ansiosa para voltar!
   
   Olhem esse antes e depois:"
10. Ana W. · 3 meses atrás · ★★★★★
   "Eu amo demais essa equipe, atravesso duas cidades inteiras pra ir até eles e nunca me arrependo ❤️"
11. Kelen N. · um ano atrás · ★★★★★
   "Atendimento excelente, equipe super atenciosa e profissional. Saí muito satisfeita com o resultado! Recomendo muito!
   Cabeleireira Sandra, arrasou no meu cabelo 👏🏽"
12. Maria G. · 2 meses atrás · ★★★★★
   "Atendimento maravilhoso e o melhor salão pra cuidar e pintar os cabelos! Recomendo 1000%"
13. Larissa P. · 9 meses atrás · ★★★★★
   "MARAVILHOSOS! Atendimento ótimo, me sinto em casa. Sobre a qualidade, tudo impecável. O Gustavo já é o proprietário do meu cabelo todinho hahah Apenas vão! As profissionais de make e unhas também maravilhosas. Só profissionais extremamente capacitados nesse salãoo"
14. Greici A. · 9 meses atrás · ★★★★★
   "Experiência perfeita!  Gustavo é
   um profissional atencioso, talentoso e com um olhar diferenciado. Além de transformar o visual, ainda registra tudo com fotos lindas que aumentam nossa autoestima. Recomendo demais!"
15. Eloa M. · um ano atrás · ★★★★★
   "✨ Atendimento impecável, equipe super profissional e atenciosa! O espaço é lindo e transmite muito cuidado em cada detalhe. Amei o resultado do meu cabelo, saí de lá maravilhosa e com a autoestima renovada. 💖 Sem dúvidas virei cliente fiel e já estou ansiosa para voltar mais vezes!"
16. Elisa P. · 9 meses atrás · ★★★★★
   "Profissional atualizado, técnica impecável e atendimento de excelência. Ambiente agradável e pontualidade no horário. Se você busca qualidade e resultado sofisticado, recomendo muito!"
17. Bibliane N. · um ano atrás · ★★★★★
   "Foi incrível,  simplesmente eu amei tudo, fui um dia so pra fazer tudo! sobrancelhas, unhas, cabelo e simplesmente fui bem atendida,  os profissionais de cabelo são impecaveis quem me atendeu foi o Gustavo profissional incrível,  junto com o Moisés,  a que fazem unha daí impecáveis"
18. Vânia V. · um ano atrás · ★★★★★
   "Eu amei o resultado do meu cabelo, Moisés é atencioso, gentil, um profissional incrível. A equipe dele, então?? As meninas, o Gustavo… nossa são maravilhosos!!! Eu super indico o Studio Mosart Hair ❤️"
19. Katrina W. · 9 meses atrás · ★★★★★
   "Atendimento maravilhoso!!
   Excelente profissionais!
   Amooo!!
   Toda semana, com a  minha querida Andressa 💗
   Acho que vou fazer uma carteirinha 🤣"
20. Marina S. · um ano atrás · ★★★★★
   "Experiência maravilhosa! Realizei um moreno iluminado com Moisés, só tenho elogios! No fim a realidade foi melhor que a expectativa. O profissionalismo da equipe é excepcional, pois estavam sem água no dia devido a problemas no abastecimento da cidade e mesmo assim se desdobraram para atender as clientes. Nota 10!"
21. Fernanda H. · 2 anos atrás · ★★★★★
   "Conheci o salão pelo Instagram, fiz meu cabelo com o Gusttavo e me surpreendi positivamente com o resultado, superou minhas expectativas. Trabalho impecável com um resultado maravilhoso. Além de que o salão é lindo e a equipe toda é muito querida, me senti super bem enquanto estava no salão, ambiente leve e divertido. Virei cliente e indico pra todo mundo!"
22. Schirley S. · um ano atrás · ★★★★★
   "Espaço bonito e confortável! Atendimento humanizado, produtos de qualidade, o cabeleireiro Moisés é super experiente e atencioso. Sou cliente nova e com certeza continuarei cuidando dos meus cabelos com ele. Nota mil!!"
23. Camila S. · um ano atrás · ★★★★★
   "Não tenho palavras pra descrever o trabalho do Gu! Minhas expectativas foram totalmente superadas! Trabalho impecável, cuidadoso, rápido, realmente impressionante! Muito satisfeita com as mechas e com a saúde do meu cabelo! Voltarei sempre! 🫶"
24. Stephania N. · 2 anos atrás · ★★★★★
   "Lugar incrível, vc é super bem tratada, o trabalho deles é impecável, eles não “vendem” serviço, eles são sinceros e isso garante a confiabilidade no resultado. Eu amei meu moreno iluminado, super indico pra todo mundo, porque se tem uma coisa que é quase uma loteria é profissional pra cuidar do cabelo. Gustavo, Moisés e Alan vcs arrasam e merecem brilhar tanto quanto os cabelos que vcs entregam!"
25. Jéssica P. · um ano atrás · ★★★★★
   "Minha experiência foi sensacional. Bom atendimento, humor diferenciado e alto astral, ambiente super confortável e agradável. Certamente voltarei mais vezes! ❤️❤️"
26. Ivone S. · 9 meses atrás · ★★★★★
   "Ambiente excelente com profissionais qualificados em todas as áreas amos todos principalmente Andressa minha especialista em mega"
27. Elisandra X. · 10 meses atrás · ★★★★★
   "Todo o atendimento foi excelente, e o resultado final do cabelo ficou exatamente conforme solicitado. 💕"
28. Andreia S. · 2 anos atrás · ★★★★★
   "Vi as postagens pelo Instagram e tomei coragem marquei um horário.  Quem me atendeu foi o Moisés  e  ninguem mexe mas meu cabelo sem ser ele aquele sabe o que faz e digo mas a gente sai super satisfeita  com resultado confia .Lugar naravilhoso com energia boa ."
29. Bianca B. · Editado um ano atrás · ★★★★★
   "O Moisés é maravilhoso e competente. Montou um super time pra atender, ainda melhor, o cliente. O clima do salão é muito bom! Meu filho, desde os 3 anos de idade, só corta o cabelo com ele. ❤️ Adoro!"
30. Juliana H. · 2 anos atrás · ★★★★★
   "Muito satisfeita com o atendimento, a Joci foi muito cuidadosa, me passou tranquilidade e acertou no corte e as mechas ficaram perfeitas sem danificar o cabelo. Fiquei muito feliz, super indico !!"
