# Tarefa: criar o site de 1 página da Barbearia Edinho - Barba, Cabelo e Bigode

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Barbearia Edinho - Barba, Cabelo e Bigode" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "4,8 no Google · 300 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548991690168?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (300) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Barbearia+Edinho+-+Barba,+Cabelo+e+Bigode/data=!4m7!3m6!1s0x95274c358aae576b:0x88841947f06f0c5!8m2!3d-27.4983501!4d-48.6601652!16s%2Fg%2F11c2nklwjx!19sChIJa1euijVMJ5URxfAGf5RBiAg
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Barbearia Edinho - Barba, Cabelo e Bigode — Barbearia em Universitarios</title>, e tags Open Graph:
    og:title = "Barbearia Edinho - Barba, Cabelo e Bigode — Barbearia em Universitarios"
    og:description = "4,8 estrelas no Google com 300 avaliações. Universitarios, Biguaçu."
    og:image = "https://barbearia-edinho-barba-cabelo-e-bigode.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://barbearia-edinho-barba-cabelo-e-bigode.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Barbearia Edinho - Barba, Cabelo e Bigode com letreiro", "Corte degradê feito na Barbearia Edinho - Barba, Cabelo e Bigode"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Barbearia Edinho - Barba, Cabelo e Bigode
- Tipo: Barbearia
- Endereço: R. Maj. Livramento, 607 - Universitarios, Biguaçu - SC, 88161-036
- Bairro / cidade: Universitarios / Biguaçu - SC
- Telefone: 048991690168
- Link do WhatsApp (usar nos botões): https://wa.me/5548991690168?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 4,8 (300 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Barbearia+Edinho+-+Barba,+Cabelo+e+Bigode/data=!4m7!3m6!1s0x95274c358aae576b:0x88841947f06f0c5!8m2!3d-27.4983501!4d-48.6601652!16s%2Fg%2F11c2nklwjx!19sChIJa1euijVMJ5URxfAGf5RBiAg
- Instagram: https://www.instagram.com/barbeariaedinhooficial
- Serviços listados no Google: wa.me

### Horários (segunda a domingo)
- segunda-feira: 08:00–19:00
- terça-feira: 08:00–19:00
- quarta-feira: 08:00–19:00
- quinta-feira: 08:00–19:00
- sexta-feira: 08:00–19:00
- sábado: 08:00–18:00
- domingo: Fechado

### Fotos enviadas (pasta fotos/) — 8 fotos postadas pelo próprio estabelecimento
- fotos/01.jpg
- fotos/02.jpg
- fotos/03.jpg
- fotos/04.jpg
- fotos/05.jpg
- fotos/06.jpg
- fotos/07.jpg
- fotos/08.jpg

### AVALIAÇÕES PARA O SITE (28 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Paulo F. · 2 meses atrás · ★★★★★
   "Atendimento excelente, ambiente aconchegante e profissionais muito bons. A melhor de Biguaçu. Recomendo"
2. Nicolas S. · 3 semanas atrás · ★★★★★
   "Excelente atendimento e prestação de serviço. Ambiente agradável e organizado... A melhor barbearia da região"
3. Gabriel S. · 3 semanas atrás · ★★★★★
   "Acabei de cortar o cabelo com o tiago um otimo barbeiro que sabe atender e conversar !
   Otima barbearia recomendo!"
4. Karolina F. · 2 meses atrás · ★★★★★
   "Melhor barbearia😍🙏 já corto a anos no mesmo lugar, barbeiros bons e um excelente lugar pra corta😍"
5. Kelvin · 7 meses atrás · ★★★★★
   "Barbearia muito boa corto cabelo muitos anos lá principalmente o Edinho ele e a família dele sempre me atendeu muito bem"
6. Silvinho G. · um ano atrás · ★★★★★
   "Ambiente top e atendimento de primeira! Sempre que venho à Barbearia Edinho sou muito bem recebido, e o Hiago é simplesmente sensacional no que faz. Profissional atencioso, caprichoso e com um cuidado que faz toda a diferença. Sou cliente fiel! Super recomendo! 💈✂️👏"
7. Joao M. · 4 anos atrás · ★★★★★
   "Atendimento nota 10. Parabéns. Fui muito bem Atendimento ao chegar sem horário mercado, após meu agendamento no Hoffmann ter sido cancelado por causa de 2 minutos de atraso. Voltarei mais vezes."
8. Fernando F. · 2 anos atrás · ★★★★★
   "Pessoal nota mil , profissionais de Ótimo desempenho.  Super recomendo!  Estão de parabéns pelo trabalho."
9. Bruna V. · 2 anos atrás · ★★★★★
   "Levo meu filho desde pequeno e o atendimento é maravilhoso! Lugar limpo, organizado e ainda com profissionais super competentes."
10. Diogo X. · 3 anos atrás · ★★★★★
   "Atendimento e estabelecimento muito bacana. Com uma prestação de serviço de qualidade e prestatividade. No meu caso realizado pelo baber Jones. Recomento.
   Grato pela disposição.🤝🖖"
11. Marlon M. · 3 anos atrás · ★★★★★
   "Com certeza a melhor da região em Biguaçu, com preços justos, qualidade no serviço e no atendimento. São muitos barbeiros, então mesmo quando há fila o tempo de espera não chega a ser absurdo."
12. Leonardo S. · 6 anos atrás · ★★★★★
   "Sempre que venho aqui sou bem atendido e o preço está dentro do esperado. Recomendo!"
13. Israel A. · 2 anos atrás · ★★★★★
   "Pessoal excepcional, nao precisa agendar horário,  ja cortei com varios cabeleireiros lá e todos são muito bons."
14. Jussara S. · Editado 2 meses atrás · ★★★★★
   "Barbearia de uma qualidade extraordinária com profissionais muito bem qualificados, ambiente confortável, atendimento especial
   Com pouco tempo de espera ,pois tem sete barbeiros sem falar da experiência com crianças com  calma para atender e deixar o cliente satisfeito 😁 super indico"
15. Lisandro N. · um ano atrás · ★★★★★
   "Se procura barbeiros preparados e um excelente atendimento, achou o lugar certo.  Eu sempre faço a barba e corto o cabelo com o Gaúcho o cara é bom."
16. Jonh · um ano atrás · ★★★★★
   "Exelente barbearia, profissionais de qualidade, local climatizado. Sempre corto lá, eu e meu filho.
   Recomendo demaiss!!"
17. Willian T. · 8 anos atrás · ★★★★★
   "Ja sou cliente há 8 anos do Edinho, lá vc tem tratamento vip, tem 4 cadeira, 4 barbeiro, o atendimento é rápido no máximo 10 minuto na espera, o espaço é grande, todos os barbeiros são nota 10, mais o melhor continua sendo o Edinho, tem até bar junto."
18. ALEXANDRE S. · 8 anos atrás · ★★★★★
   "Ótimo local, pessoal divertido é muito profissional. Ambiente aconchegante e limpo"
19. Luiz P. · 2 anos atrás · ★★★★★
   "Sou cliente fiel desde do início isso a 18 anos quando iniciou super indico com barbeiros qualificado barbearia do Edinho é
   Top"
20. Vanio C. · Editado 8 anos atrás · ★★★★★
   "Pessoal treinado, bem humorado e com bom preço no corte de barba, cabelo e bigode. A parte física da barbearia é bem aconchegante, tendo ar condicionado, tv, cervejas e café. Aceitam dinheiro e cartões de crédito de débito de diversas bandeiras."
21. Welliton F. · 4 anos atrás · ★★★★★
   "Atende top, pessoal altamente capacitado, eu e meu filho só cortamos o cabelo com o pessoal ali, sucesso"
22. Daiane C. · Editado 8 anos atrás · ★★★★★
   "Cada vez que meu filho vai cortar o cabelo fica super contente!!! Atendimento top ☺"
23. GeGe · 2 anos atrás · ★★★★★
   "Melhor barbearia de Biguaçu, agilidade e qualidade nunca vi igual. estão de parabéns! 👏"
24. Erich J. · 5 anos atrás · ★★★★★
   "Excelentes Profissionais! Alto gabarito na arte da barbearia! Bom atendimento em ambiente moderno e sofisticado!"
25. Hiago C. · 2 anos atrás · ★★★★★
   "Melhor barbearia de Biguaçu. Tempo de espera muito rápido e com profissionais de excelente qualidade"
26. Simone T. · 6 anos atrás · ★★★★★
   "Atendimento de excelência! Equipe fantástica!!! Preço perfeito! Super recomendo!!!!
   Melhor barbearia e salão masculino de Biguaçu!"
27. Lino V. · 6 anos atrás · ★★★★★
   "O que dizer né, pra mim melhor barbearia de Biguaçu, serviço e atendimento são profissionais e de altíssima qualidade."
28. Juliano V. · 6 anos atrás · ★★★★★
   "Barbearia top,a melhor da região, rapaziada super gente boa e excelente atendimento"
