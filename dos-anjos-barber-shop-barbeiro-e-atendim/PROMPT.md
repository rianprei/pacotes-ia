# Tarefa: criar o site de 1 página da DOS ANJOS BARBER SHOP barbeiro e atendimento Particular a domicílio

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "DOS ANJOS BARBER SHOP barbeiro e atendimento Particular a domicílio" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 181 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548991937486?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (181) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/DOS+ANJOS+BARBER+SHOP+barbeiro+e+atendimento+Particular+a+domic%C3%ADlio/data=!4m7!3m6!1s0x95274d4c0ce3cb15:0xdfe12ae8bc53818b!8m2!3d-27.5258797!4d-48.6457998!16s%2Fg%2F11xs2ccdmz!19sChIJFcvjDExNJ5URi4FTvOgq4d8
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>DOS ANJOS BARBER SHOP barbeiro e atendimento Particular a domicílio — Barbearia em Jardim Janaina</title>, e tags Open Graph:
    og:title = "DOS ANJOS BARBER SHOP barbeiro e atendimento Particular a domicílio — Barbearia em Jardim Janaina"
    og:description = "5,0 estrelas no Google com 181 avaliações. Jardim Janaina, Biguaçu."
    og:image = "https://dos-anjos-barber-shop-barbeiro-e-atendim.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://dos-anjos-barber-shop-barbeiro-e-atendim.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da DOS ANJOS BARBER SHOP barbeiro e atendimento Particular a domicílio com letreiro", "Corte degradê feito na DOS ANJOS BARBER SHOP barbeiro e atendimento Particular a domicílio"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: DOS ANJOS BARBER SHOP barbeiro e atendimento Particular a domicílio
- Tipo: Barbearia
- Endereço: R. Dr. Tancredo Neves, 709 - Jardim Janaina, Biguaçu - SC, 88162-130
- Bairro / cidade: Jardim Janaina / Biguaçu - SC
- Telefone: 048991937486
- Link do WhatsApp (usar nos botões): https://wa.me/5548991937486?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (181 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/DOS+ANJOS+BARBER+SHOP+barbeiro+e+atendimento+Particular+a+domic%C3%ADlio/data=!4m7!3m6!1s0x95274d4c0ce3cb15:0xdfe12ae8bc53818b!8m2!3d-27.5258797!4d-48.6457998!16s%2Fg%2F11xs2ccdmz!19sChIJFcvjDExNJ5URi4FTvOgq4d8
- Instagram: não tem (não mostrar)
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: 09:00–20:00
- terça-feira: 09:00–20:00
- quarta-feira: 09:00–20:00
- quinta-feira: 09:00–20:00
- sexta-feira: 09:00–20:00
- sábado: 08:30–18:30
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

### AVALIAÇÕES PARA O SITE (53 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Vinícius C. · 2 meses atrás · ★★★★★
   "Corte top demais! O barbeiro manda muito bem, caprichoso no acabamento e entrega exatamente o que a gente pede.
   
   Além do corte bom, a comunicação é excelente. Sabe conversar, explica o que está fazendo e deixa a gente à vontade.
   
   O ambiente é limpo, organizado, com música boa e um clima maneiro. Dá pra ver que tem cuidado em cada detalhe.
   
   Recomendo demais e com certeza vou voltar!"
2. Felipe S. · 2 meses atrás · ★★★★★
   "Cara é surreal, trabalho excelente, local adequado organizado simpático ,preço justo e ótimo atendimento nota mil..."
3. Nicole C. · 4 meses atrás · ★★★★★
   "Sensacional! Levei meu filho de 4 anos e fiquei impressionada com o carinho, paciência e profissionalismo. Quem tem filho pequeno sabe como cortar cabelo pode ser um desafio, mas o Carlos soube conduzir tudo de forma leve e divertida. O corte ficou perfeito! Com certeza viramos clientes fiéis. Recomendo de olhos fechados!"
4. Antonia P. · 3 meses atrás · ★★★★★
   "Fiz o primeiro corte no meu bebê ficou lindo também cortei e fiz a barba.. ficou muito perfeito igual ao da foto sugestiva... Super recomendo e voltarei mais vezes!!"
5. MAICON Q. · 5 meses atrás · ★★★★★
   "Tive uma ótima experiência nesta barbearia. O atendimento foi excelente, com profissional atencioso e educado desde a chegada. O corte de cabelo ficou exatamente como eu queria, com muito capricho e atenção aos detalhes. O ambiente é agradável e organizado. Com certeza voltarei e recomendo para quem procura um serviço de qualidade."
6. Williams N. · 5 meses atrás · ★★★★★
   "Eu levei meu filho para corta o cabelo,
   Nao foi so um corte, foi uma experiência  sensacional, o estúdio e muito acolhedor e aconchegante, meu filho saiu com um sorriso  de ponta a ponta, ele ficou satisfeito  com o corte, obrigado e meus parabéns ao profissional  que nos recebeu com muita genteleza e demostrou um carinho gritante pela a profissão, voltaremos senpre!"
7. Renato P. · 7 meses atrás · ★★★★★
   "Foi minha primeira ida na barbearia e achei toppp o atendimento e o corte ficou perfeito, parabéns Carlos"
8. Shardson G. · 2 meses atrás · ★★★★★
   "Excelente profissional, perfeição nos detalhes, ambiente agradável e organizado. Podem ir sem medo!
   Parabéns e sucesso 👏🏻👏🏻👏🏻"
9. Samuel F. · 3 meses atrás · ★★★★★
   "Fui super atendido, o Carlos  é um baita profissional, educado e gente finíssima. E o local é bem aconchegante e agradável. E eu recomendo demais !!!!"
10. Gilson G. · 4 meses atrás · ★★★★★
   "Lugar limpo arejado, otimo atendimento, otimo proficional, minha primeira vez e com certeza cliente fiel.
   Obrigado pelo carinho e atenção."
11. Mauricio A. · Editado uma semana atrás · ★★★★★
   "Ótimo profissional,o cuidado com o cliente faz a diferença,a excelência no atendimento é extremamente ótima, voltarei com toda certeza 😉"
12. Alexandre R. · 6 meses atrás · ★★★★★
   "Excelente profissional! Muito atencioso aos detalhes e ao que o cliente pede. Melhor experiência que já tive em uma barbearia. Recomendo a todos!"
13. Lawrence O. · 6 meses atrás · ★★★★★
   "Excelente atendimento, profissional de primeira qualidade,vantagem de poder agendar o seu horário e, se nao fosse tudo isso, ainda cobra um valor justo. Ganhou esse freguês! Vou voltar!"
14. Victor T. · 6 meses atrás · ★★★★★
   "Primeiramente falar da pessoa do Carlos...
   Humilde. Bom caráter. Extremamente Atencioso com os clientes...
   Excelente o trabalho dele com o corte..
   Parabéns..sucesso...Deus te abençoe..ganhou um cliente"
15. Raphael M. · 5 meses atrás · ★★★★★
   "Ótimo profissional, ambiente super agradável e o preço justo. Tive uma ótima experiência 👏👏👏👏👏😎"
16. Marcus S. · 10 meses atrás · ★★★★★
   "Excelente profissional, pontual e caprichoso. Sempre sai um corte impecável, além do atendimento ser ótimo. Dá pra ver que gosta do que faz. Atendimento nota 10 e aquele papo bom durante o serviço. Recomendo de olhos fechados!!!"
17. Thaís Z. · 8 meses atrás · ★★★★★
   "Trabalho impecável, meu pai e meu marido só cortam barba e cabelo com ele. Detalhista, sem falar no cuidado com a pele. Ótimos produtos utilizados meu marido chega sempre com um super cheirinho na barba tanto que até já compramos os produtos para termos em casa tbm. Super indico 👏🏻 sucesso"
18. Thâniti S. · 10 meses atrás · ★★★★★
   "Adorei o corte do meu filho e ja indiquei pro meu marido também! Profissional muito simpático e com muita paciência durante todo o atendimento, principalmente por se tratar de uma criança. Super indico! Obrigada desde já."
19. Fernando G. · 10 meses atrás · ★★★★★
   "Já corto meu cabelo com o Carlos a um bom tempo e agora que ele está com sua própria barbearia ficou ainda melhor para eu ir toda semana. Grande profissional, recomendo."
20. Thaís C. · 9 meses atrás · ★★★★★
   "Primeira vez que corto com o Carlos e já virei cliente! Atendimento maravilhoso, muito atencioso e detalhista. Dá para ver que faz com dedicação. Saí muito satisfeita, recomendo demais!"
21. Luíz S. · 9 meses atrás · ★★★★★
   "Serviço de qualidade, atendimento muito bom, profissional pontual e bem detalhista. O corte ficou muito bem feito e o acabamento ficou perfeito. Ambiente tranquilo e bem organizado. Voltarei com certeza 😉"
22. Andréa K. · 11 meses atrás · ★★★★★
   "Excelente serviço, e o Carlos ótimo profissional, preço justo , muito bom.
   Levei meu filho para o cortar o cabelo e o mais importante , ele gostou kkkk.
   Ótimo serviço,  recomendo.
   Deus abençoe Carlos !"
23. Renata C. · 3 semanas atrás · ★★★★★
   "Atendimento maravilhoso e a qualidade do serviço sem comentários está de parabéns"
24. Fabio C. · 7 meses atrás · ★★★★★
   "Corte perfeito, detalhista, detalhes que fazem toda a diferença, gostei bastante e recomendo, trabalho de excelente qualidade e preço justo!!"
25. Marcelo O. · 11 meses atrás · ★★★★★
   "Lugar top, ainda está em fase de acabamento, mas a recepção, o serviço e a simpatia ganharam minha fidelidade, o cabelo ficou top, o tratamento de excelência, primeira vez que fui e agora me tornei cliente, top!!!"
26. Daniel N. · 7 meses atrás · ★★★★★
   "S E N S A C I O N A L!!!
   Cheguei para experimentar (sou meio chato com barbeiro) mas fui impressionado pelo serviço e pelo atendimento. Ganhou mais um cliente!"
27. Edvan F. · 7 meses atrás · ★★★★★
   "Um lugar excelente , atendimento vip. E um profissional nota 1000 ,  lugar tooopp... super que recomendo essa barbearia,  Parabéns pelo atendimento."
28. Luan A. · 10 meses atrás · ★★★★★
   "Excelente atendimento e excelente profissional!
   Atencioso e muito bom no que faz. O cabelo ficou top! Ganhou mais um cliente!"
29. Jeovane R. · Editado um ano atrás · ★★★★★
   "Bom foi meu primeiro corte, mais deixo meus sinceros parabéns pela educação, o jeito que ele corta , muito atencioso em cada detalhe show de bola parabéns. Recomendo a todos nota 10"
30. Saturnino · 9 meses atrás · ★★★★★
   "Barbearia excelente! Carlos é uma pessoa simpática, trazendo extrema qualidade e cuidado no corte e um ambiente agradável de estar. Nota 10 ⭐️"
