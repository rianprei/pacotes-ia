# Tarefa: criar o site de 1 página da Linder's Coiffeur

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha salão, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Linder's Coiffeur" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 72 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548998307180?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (72) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Linder%27s+Coiffeur/data=!4m7!3m6!1s0x9527498429958307:0xdd2500246ede58b3!8m2!3d-27.5776851!4d-48.617287!16s%2Fg%2F11fn2j49gh!19sChIJB4OVKYRJJ5URs1jebiQAJd0
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Linder's Coiffeur — Salão de beleza em Nossa Sra. do Rosario</title>, e tags Open Graph:
    og:title = "Linder's Coiffeur — Salão de beleza em Nossa Sra. do Rosario"
    og:description = "5,0 estrelas no Google com 72 avaliações. Nossa Sra. do Rosario, São José."
    og:image = "https://linder-s-coiffeur.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://linder-s-coiffeur.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de salão de beleza: fundo claro (off-white/creme), detalhes em rosé/nude ou dourado suave, tipografia elegante com serifa nos títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Agende seu horário direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Linder's Coiffeur com letreiro", "Corte degradê feito na Linder's Coiffeur"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Linder's Coiffeur
- Tipo: Salão de beleza
- Endereço: R. Maria Filomena da Silva, 388 - sala 05 - Nossa Sra. do Rosario, São José - SC, 88110-630
- Bairro / cidade: Nossa Sra. do Rosario / São José - SC
- Telefone: 048998307180
- Link do WhatsApp (usar nos botões): https://wa.me/5548998307180?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (72 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Linder%27s+Coiffeur/data=!4m7!3m6!1s0x9527498429958307:0xdd2500246ede58b3!8m2!3d-27.5776851!4d-48.617287!16s%2Fg%2F11fn2j49gh!19sChIJB4OVKYRJJ5URs1jebiQAJd0
- Instagram: https://instagram.com/linderscoiffeur
- Serviços listados no Google: api.whatsapp.com

### Horários (segunda a domingo)
- segunda-feira: Fechado
- terça-feira: 09:30–19:00
- quarta-feira: 09:30–19:00
- quinta-feira: 09:30–19:00
- sexta-feira: 09:30–19:00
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

### AVALIAÇÕES PARA O SITE (32 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Maitele B. · um ano atrás · ★★★★★
   "Atendimento impecável e ótima qualidade dos produtos!! Fiz corte, pintei o cabelo de uma cor que nunca imaginei e fiz inclusive coloração pessoal!
   Super indico!!!!"
2. Sther J. · 2 anos atrás · ★★★★★
   "Melhor atendimento♥️ com profissionais que são referência na área de cabelos e maquiagem, sem contar o acolhimento e exclusividade no atendimento, um lugar que te oferece um ambiente tranquilo e aconchegante para o autocuidado."
3. Dani P. · 2 anos atrás · ★★★★★
   "Sem dúvidas, um dos melhores lugares da região! Extremamente competentes, atenciosas e inteligentes. Estou fazendo tratamento para o cabelo crescer e está sendo maravilhoso, porque elas usam produtos de qualidade e sem agredir o cabelo. Eu sou apaixonada pelo salão e as mulheres de lá!"
4. Michelli N. · 2 anos atrás · ★★★★★
   "Local maravilhoso! Vania e Renata são profissionais incríveis! Há 7 anos chego, sento na cadeira e não o preciso dizer nada pra Vania, ele sempre faz o corte perfeito. Na verdade tudo elas fazem com perfeição,  luzes, maquiagem, tratamentos. Indico muito. E desejo sempre mais sucesso à vocês!"
5. Mayara F. · 2 anos atrás · ★★★★★
   "Ambiente aconchegante, de acolhimento e conversas deliciosas. A Vânia e a Renata, são duas pessoas maravilhosas e excelentes profissionais! Há mais de 10 anos faço make somente com a Rê. Trabalho impecável!"
6. JerusaSchmitt · 2 anos atrás · ★★★★★
   "Minha segunda casa. Vânia e Renata dispensam qualquer comentários, pois são excelentes em tudo o que fazem.
   Sou cliente há anos e é sempre maravilhoso quando estou lá.
   Se você está em São José ou nas proximidades, entregue seus cabelos nas mãos delas com tranquilidade."
7. Roana N. · 2 anos atrás · ★★★★★
   "Todos os serviços do Linder’s são excelentes. Sempre faço reconstrução, corte e mechas e sempre saio extremamente satisfeita com o resultado. A maquiagem da Renata também é impecável. Amo demais!"
8. Andrelize R. · 2 anos atrás · ★★★★★
   "Superou todas as minhas expectativas,  arrumei o cabelo e fiz maquiagem para um casamento e a Renata simplesmente arrasou, mesmo após horas de festa eu ainda continuei com o cabelo e maquiagem perfeitos."
9. Renata B. · 2 anos atrás · ★★★★★
   "Sou muito bem atendida pela Vânia e pela Renata, sempre cuidam muito bem do meu cabelo. Mesmo sendo longe da minha casa faço questão de ir a esse salão!"
10. Vanessa M. · 2 anos atrás · ★★★★★
   "Eu super recomendo esse salão maravilhoso.
   A Re e a Vânia arrasam, trabalho impecável e eu amo estar lá.
   Elas arrasam seja nas mechas, corte, coloração e penteado. Eu Amo 🤍"
11. Kelly A. · 6 anos atrás · ★★★★★
   "Eu adoro estar nesse local, o ambiente é agradável, tranquilo, lindo, a gente vai pra fazer um serviço e sai muito mais feliz, não só pelo resultado, mas pela atenção e profissionalismo da Vânia e da Renata. Eu sou chata com corte de cabelo e a Vânia sempre fez o que eu pedi, me deixando do jeito que eu imaginava. Recomendo sempre que posso. Elas são ótimas."
12. Karolina B. · 6 anos atrás · ★★★★★
   "O Linder’s é um salão incrível, não só pela qualidade dos produtos mas também pelo cuidado que a Vânia e a Re tem com o meu cabelo. Posso confiar de olhos fechados pra que elas cuidem dos meus fios e tenho a certeza que o resultado vai ser incrível!
   
   Além disso o espaço é super acolhedor e confortável, diria que ir ao salão é quase uma tarde de terapia! ☺️"
13. Caroline R. · 7 anos atrás · ★★★★★
   "Local onde você pode confiar para qualquer serviço, corte, penteados, coloração. Sem falar nas makes maravilhosas!
   Renata e Vânia, excelentes profissionais. sempre preocupadas com a satisfação da cliente e utilizam produtos de alta qualidade.
   Super recomendo."
14. Rebeca A. · 7 anos atrás · ★★★★★
   "Excelente profissionais, trabalham com os melhores produtos, espaço perfeito, amplo e aconchegante. Vânia e Renata sempre tratam as clientes como se fossem únicas, super gentis. Sempre a melhor opção em coloração, maquiagens e penteados. Eu super recomendo! ❤️❤️❤️"
15. Dalila N. · 6 anos atrás · ★★★★★
   "Renata e Vânia são ótimas profissionais. O atendimento é sempre muito bom e os produtos são de ótima qualidade tanto nos cabelos quanto nas maquiagens. Local sempre impecável e clima divertido. Recomendo!!!"
16. Georgia H. · 7 anos atrás · ★★★★★
   "Melhor salão de beleza da grande Florianópolis com as melhores profissionais do mercado, Renata e Vania são super atensiosas. Recomendo e indico. Agendamento pontual, os melhores produtos e excelente recepção. Café expresso, frigobar, etc..."
17. Lisiane F. · 4 anos atrás · ★★★★★
   "Ameiii!!! Você arrasou Rê ❤️ Tudo que é feito com amor existe um diferencial. Parabéns pelo seu talento, dedicação e por esse  olhar diferenciado nos pequenos detalhes que fazem de você uma profissional super competente. Me senti linda e elegante ☺. Desejo que vc brilhe cada vez +++++ 💫💫💫💫💫💫 #make-upandhair"
18. Renata V. · 2 anos atrás · ★★★★★
   "Ótimo espaço, bonito, tranquilo, agradável. Vania e Renata são ótimas profissionais. Gosto do jeito que atendem, explicando os procedimentos e produtos."
19. Viviane P. · 2 anos atrás · ★★★★★
   "Simplesmente o melhor! Sou cliente da Vânia e da Rê há mais ou menos 16 anos... sempre com ótimo atendimento, excelência e dedicação no que fazem, além de muitas risadas e o melhor cafezinho ☕🤎💫"
20. Thaís S. · 6 anos atrás · ★★★★★
   "Excelente! As meninas tratam meus cabelos como nenhuma outra profissional tratou! E os produtos que elas indicam são realmente bons! Valem a pena!"
21. Eveline W. · 5 anos atrás · ★★★★★
   "Muito bem atendida, adorei a coloração do meu cabelo, os produtos utilizados no meu cabelo são de  ótima qualidade! Com certeza voltarei. Indico!"
22. Amanda N. · 6 anos atrás · ★★★★★
   "São as melhores!! Tenho confiança em todos os serviços, atendimento excelente, profissionais capacitados que se preocupam com a saúde dos cabelos."
23. Leriane F. · Editado 2 anos atrás · ★★★★★
   "O salão é lindo, a Rê e Vânia são super atenciosas. Fora os produtos que são utilizados, que são maravilhosos. Meu cabelo é outro. 🔝🥰"
24. Catia M. · 6 anos atrás · ★★★★★
   "Profissionais excelentes!! Atendimento mais que personalizado!! E sempre recebemos informações importantes para home care dos cabelos!! Adorooo!!"
25. Gabriela J. · 2 anos atrás · ★★★★★
   "Confio e admiro muito o trabalho de vocês, são impecáveis! Há 3 anos fazendo mudanças no visual sem desespero, graças à vocês! Não troco por nada! ❤️"
26. Vanessa G. · 5 anos atrás · ★★★★★
   "Atendimento impecável que inicia já no contato via WhattsApp para agendamento de horário. Conheci o Linder's através de indicação e desde então saio extremamente satisfeita."
27. Daysi H. · 4 anos atrás · ★★★★★
   "Foi tudo excelente. Amei a maquiagem e o penteado. Atendimento agradável e atencioso. Super recomendo esse espaço."
28. Victória B. · 6 anos atrás · ★★★★★
   "A Re e a Vânia são maravilhosas! Sou cliente a muitos anos e não troco por nada! São atualizadas e competentes, arrasam!"
29. Karoline W. · 2 anos atrás · ★★★★★
   "Atendimento incrível e ambiente acolhedor . E o trabalho impecável . Amei tudo !"
30. Paola S. · 2 anos atrás · ★★★★★
   "Ótimo atendimento, ambiente lindo e agradável e os produtos são simplesmente maravilhosos."
