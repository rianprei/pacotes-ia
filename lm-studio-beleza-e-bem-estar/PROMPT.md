# Tarefa: criar o site de 1 página da LM STUDIO BELEZA E BEM ESTAR

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha salão, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "LM STUDIO BELEZA E BEM ESTAR" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "4,9 no Google · 232 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548996812414?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (232) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/LM+STUDIO+BELEZA+E+BEM+ESTAR/data=!4m7!3m6!1s0x95273759661ce0dd:0xf64f56f102f1dd4c!8m2!3d-27.6081761!4d-48.6284349!16s%2Fg%2F11h030g52m!19sChIJ3eAcZlk3J5URTN3xAvFWT_Y
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>LM STUDIO BELEZA E BEM ESTAR — Salão de beleza em Praia Comprida</title>, e tags Open Graph:
    og:title = "LM STUDIO BELEZA E BEM ESTAR — Salão de beleza em Praia Comprida"
    og:description = "4,9 estrelas no Google com 232 avaliações. Praia Comprida, São José."
    og:image = "https://lm-studio-beleza-e-bem-estar.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://lm-studio-beleza-e-bem-estar.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de salão de beleza: fundo claro (off-white/creme), detalhes em rosé/nude ou dourado suave, tipografia elegante com serifa nos títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Agende seu horário direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da LM STUDIO BELEZA E BEM ESTAR com letreiro", "Corte degradê feito na LM STUDIO BELEZA E BEM ESTAR"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: LM STUDIO BELEZA E BEM ESTAR
- Tipo: Salão de beleza
- Endereço: R. Domingos Filomeno, 108 - Praia Comprida, São José - SC, 88103-430
- Bairro / cidade: Praia Comprida / São José - SC
- Telefone: (48) 99681-2414
- Link do WhatsApp (usar nos botões): https://wa.me/5548996812414?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 4,9 (232 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/LM+STUDIO+BELEZA+E+BEM+ESTAR/data=!4m7!3m6!1s0x95273759661ce0dd:0xf64f56f102f1dd4c!8m2!3d-27.6081761!4d-48.6284349!16s%2Fg%2F11h030g52m!19sChIJ3eAcZlk3J5URTN3xAvFWT_Y
- Instagram: não tem (não mostrar)
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: 09:00–22:00
- terça-feira: 09:00–22:00
- quarta-feira: 09:00–22:00
- quinta-feira: 09:00–22:00
- sexta-feira: 09:00–22:00
- sábado: Fechado
- domingo: Fechado

### Fotos enviadas (pasta fotos/) — 6 fotos postadas pelo próprio estabelecimento
- fotos/01.jpg
- fotos/02.jpg
- fotos/03.jpg
- fotos/04.jpg
- fotos/05.jpg
- fotos/06.jpg

### AVALIAÇÕES PARA O SITE (82 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Marcela P. · 2 semanas atrás · ★★★★★
   "Se você procura um lugarzinho pra chamar de seu, recomendo o salão da Lu! Ambiente super aconchegante e profissionais de primeira!! Fui fazer meu pé com a manicure Bárbara para conhecer e há mais de 1 ano virei cliente. Gratidão pelo excelente atendimento de todas vocês meninas 🩷"
2. Delumfinanceiro · 2 semanas atrás · ★★★★★
   "Um lugar aconchegante e acolhedor, com profissionais dedicadas, atenciosas e que fazem tudo com muito carinho. Um ambiente que transmite cuidado e faz a gente se sentir especial! ❤️"
3. Rayanne A. · 2 semanas atrás · ★★★★★
   "O melhor da região 🤍
   Minha experiência com essas meninas é sempre maravilhosa, chega a ser terapêutica 😂
   Além do atendimento e trabalho excepcionais, são uns amores!"
4. Eliane V. · um mês atrás · ★★★★★
   "Minha experiência com a LM Studio foi maravilhosa pois achei que meu cabelo não teria mais jeito, pois uma irresponsável destruiu meu cabelo e a LM fez um trabalho maravilhoso, pessoas simpática e umas verdadeiras profissionais, eu fiz luzes,super recomendo.  Obrigado LM 😘"
5. Emanuele C. · 2 semanas atrás · ★★★★★
   "Ótimo atendimento sempre! Serviços de qualidade. Mudo de endereço mas o salão é sempre o mesmo, vale muito a pena."
6. Beatriz C. · 2 semanas atrás · ★★★★★
   "O atendimento sempre impecável da recepção até o atendimento com a profissional. A Malu sempre uma querida, faz as unhas que meu deus."
7. Luana S. · 4 meses atrás · ★★★★★
   "Bom dia! 😍💕 Eu amei o tom do loiro do meu cabelo! Ficou exatamente do jeito que eu sonhava. O resultado ficou maravilhoso!
   Também amei o procedimento e o atendimento. Estou apaixonada pelo meu cabelo! Muito obrigada pelo carinho e pelo excelente trabalho. 💕"
8. Stephanie S. · 5 meses atrás · ★★★★★
   "Minha experiência foi a melhor possível, excelentes profissionais maravilhosas  entregam o resultado de qualidade impecável 🤌🏼🥰 além de uma equipe super atenciosas e simpáticas desde a recepção... voltarei em breve sem dúvidas!"
9. Andréia L. · 10 meses atrás · ★★★★★
   "Estou absolutamente encantada com o resultado do tratamento. A cor ficou impecável e atendeu perfeitamente às minhas expectativas. Parabéns pela excelência do serviço, vocês todas desde a recepção são extremamente fofas e me senti acolhida ."
10. Priscila P. · um mês atrás · ★★★★★
   "Foi ótimo, todos os atendimentos foram muito bem feitos e me senti muito bem.
   Super indico. 🥰"
11. Greice S. · 5 meses atrás · ★★★★★
   "Melhor salão da região! Atendimento nota 10, profissionais qualificadas e um ambiente super agradável. Quem estiver na dúvida, pode ir sem medo porque o serviço é de altíssima qualidade. Recomendo muitoooooo!!"
12. Amanda Z. · 2 semanas atrás · ★★★★★
   "O atendimento é ótimo, com excelentes profissionais, em especial a Bárbara e a Malu, que são maravilhosas."
13. Daiane C. · 4 meses atrás · ★★★★★
   "Equipe ótima qualificada. Desde a recepção a assistência dos procedimentos. O espaço e ótimo confortável. Parabéns 👏🎈"
14. Tati R. · um mês atrás · ★★★★★
   "Otimo atendimento , atenciosas , queridas, trabalho maravilhoso , super indico !! Obrigada a toda equipe!!!"
15. Petry A. · Editado 3 semanas atrás · ★★★★★
   "Ótimos profissionais, trabalho excelente, produtos de alta qualidade, super indico.
   Já sou cliente, voltarei assim que precisar.
   Parabéns a Equipe ❤️😉"
16. Fernanda B. · 6 meses atrás · ★★★★★
   "Ambiente lindo e agradável, as meninas são educadas e simpáticas e os serviços são de muita qualidade. Eu fiz epilação com linha e a unha e amei!"
17. Viviane C. · 4 meses atrás · ★★★★★
   "Atendimento maravilhoso. Inclusivo, humanizado e com qualidade excepcional! Recomendo!"
18. Lidiane C. · 10 meses atrás · ★★★★★
   "Minha experiência foi excelente!
   Desde o primeiro contato, as meninas são atenciosas e extremamente profissionais!
   Queria há tempo encontrar alguém que acertasse meu loiro, mostrei a foto de inspiração e ficou perfeito 🙏🏼🥰"
19. Vanuza R. · 8 meses atrás · ★★★★★
   "Boa tarde! Vim comentar que adorei ter feito o meu cabelo nesse studio. meu atendimento desde a recepção até o tratamento no cabelo e nas unhas foi maravilhoso. Eu recomendo."
20. Laura S. · 11 meses atrás · ★★★★★
   "Quando vim morar em São José há 6  anos fui trocando de cabeleireira até que encontrei no LM Studio a Luzia, que é maravilhosa.
   Todo atendimento no LM Studio é feito por profissionais muito competentes. Mas, além da competência, as clientes são tratadas com muito carinho e respeito. Sempre recomendo os serviços da LM Studio para minhas amigas 😍"
21. Giselle C. · 4 anos atrás · ★★★★★
   "Eu super recomendo, LM Studio de beleza,  ambiente lindo, acolhedor, uma equipe bem treinada,
   o atendimento é muito receptivo, a Kati é uma amor de pessoa e trabalha maravilhosamente bem.
   Obrigada toda equipe."
22. Graziele S. · 8 meses atrás · ★★★★★
   "Conheci o salão atravéz de uma indicação de uma colega de trabalho, que achei o cabelo dela lindo. Meu cabelo ficou lindo também e só recebo elogios do meu cabelo loiro. Super indico também!"
23. Monique R. · 5 anos atrás · ★★★★★
   "Atendimento excelente, a Angela e a Luzia me atenderam muito bem e fizeram um ótimo trabalho com unhas e cabelo. Obrigada meninas!"
24. Nat R. · 10 meses atrás · ★★★★★
   "Amei a experiência no salão! Me senti super bem acolhida, o atendimento foi incrível e saí daqui me sentindo renovada ✨. Com certeza volto mais vezes e recomendo! 😍"
25. REBECA K. · 11 meses atrás · ★★★★★
   "Achei o local super acolhedor e as profissionais, desde recepção à corte e finalização, super atenciosas.
   Gostei bastante do serviço e finalização feita. Realmente me renovou!"
26. Maristela B. · 10 meses atrás · ★★★★★
   "Profissionais atenciosas e super competentes. Resultados que não apenas satisfazem, emocionam! Clientes felizes retornam e indicam (é o meu caso). Excelente!"
27. STUDIO P. · 10 meses atrás · ★★★★★
   "Nossa tô amando , fazia tempo q não ficava com meu cabelo do jeito que eu gosto . Vc deixou impecável!!! Obrigada pelo carinho tb"
28. Sthefany M. · um ano atrás · ★★★★★
   "Fui bem atendida, o ambiente maravilhoso e o resultado ficou do jeitinho que eu queria. Tudo feito com cuidado, o que faz diferença. Com certeza voltaria e indico pra quem quer um bom serviço.💖"
29. Gislaine Z. · um ano atrás · ★★★★★
   "Sou cliente deste salão há 10 anos e não troco por nada! O atendimento é impecável, os profissionais são extremamente qualificados, e o ambiente é sempre acolhedor. Faço todos os meus cuidados aqui – cabelo, unhas, estética – e sempre saio mais do que satisfeita. Um espaço maravilhoso, de alto nível, que recomendo de olhos fechados!"
30. Rafaela A. · 8 meses atrás · ★★★★★
   "Umas querida no atendimento até a finalização dos procedimentos e um trabalho incrivel, superou minhas expectativas! 🩷✨"
