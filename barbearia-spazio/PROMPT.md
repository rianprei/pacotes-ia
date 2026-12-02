# Tarefa: criar o site de 1 página da Barbearia Spazio

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Barbearia Spazio" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "4,9 no Google · 335 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548991469518?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (335) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Barbearia+Spazio/data=!4m7!3m6!1s0x952735f1211b5bfd:0x92dffb5f07efb579!8m2!3d-27.6260696!4d-48.6759245!16s%2Fg%2F11pkdtg634!19sChIJ_VsbIfE1J5URebXvB1_735I
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Barbearia Spazio — Barbearia em Pedra Branca</title>, e tags Open Graph:
    og:title = "Barbearia Spazio — Barbearia em Pedra Branca"
    og:description = "4,9 estrelas no Google com 335 avaliações. Pedra Branca, Palhoça."
    og:image = "https://barbearia-spazio.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://barbearia-spazio.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Barbearia Spazio com letreiro", "Corte degradê feito na Barbearia Spazio"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Barbearia Spazio
- Tipo: Barbearia
- Endereço: Av. Pedra Branca, 303 - Sl 03 - Pedra Branca, Palhoça - SC, 88137-270
- Bairro / cidade: Pedra Branca / Palhoça - SC
- Telefone: 048991469518
- Link do WhatsApp (usar nos botões): https://wa.me/5548991469518?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 4,9 (335 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Barbearia+Spazio/data=!4m7!3m6!1s0x952735f1211b5bfd:0x92dffb5f07efb579!8m2!3d-27.6260696!4d-48.6759245!16s%2Fg%2F11pkdtg634!19sChIJ_VsbIfE1J5URebXvB1_735I
- Instagram: https://www.instagram.com/barbeariaspazio/
- Serviços listados no Google: instagram.com

### Horários (segunda a domingo)
- segunda-feira: 09:00–20:00
- terça-feira: 09:00–20:00
- quarta-feira: 09:00–20:00
- quinta-feira: 09:00–20:00
- sexta-feira: 09:00–21:00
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

### AVALIAÇÕES PARA O SITE (83 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Caio · um mês atrás · ★★★★★
   "Atendimento de qualidade, ambiente limpo e organizado, profissionais atenciosos e corte impecável."
2. Eduardo K. · um mês atrás · ★★★★★
   "Tive uma ótima experiência com o barbeiro Yago! Atendimento excelente, muito caprichoso e profissional. Gostei bastante do resultado e com certeza vou voltar. Recomendo muito!"
3. 1709Natula · um mês atrás · ★★★★★
   "Fui muito bem recepcionada Pela Ana Cecília  e o atendimento com o barbeiro , foi incrível a experiência.
   Levarei meu filho mais vezes😉"
4. Alex M. · um mês atrás · ★★★★★
   "Barbearia de primeiro mundo, muito top atendimento e o melhor,  melhores profissionais do Ramo.
   Já sou cliente a mais de 2 anos e recomendo todos que puderem conhecer."
5. Mattyas D. · 3 meses atrás · ★★★★★
   "Atendimento excelente e excepcional, fui atendido pelo profissional Matheus que superou minhas expectativas. Recomendo muito!"
6. Luca S. · um mês atrás · ★★★★★
   "Barbearia ótima! Espaço extremamente aconchegante, bem organizado e limpo! Atendentes super qualificados, uma menção honrosa para o meu barbeiro Iago, o cara é fera!!"
7. Henrique L. · um mês atrás · ★★★★★
   "Barbearia referência na cidade, sou cliente a muitos anos e não troco tá cedo, atendimento do Jonathan e do Vinicius sensacional!"
8. Vitor S. · 3 meses atrás · ★★★★★
   "Conheci a Spazio através da indicação de um amigo e foi uma ótima experiência do agendamento ao atendimento, ambiente agradável e com profissionais extremamente competentes, principalmente o barbeiro Marco."
9. Marcelo B. · um mês atrás · ★★★★★
   "Ambiente super agradável, corte e atendimento muito bons, recomendo a experiência."
10. Everton T. · Editado 4 meses atrás · ★★★★★
   "Desde o primeiro momento que vim morar em Palhoça, tive a indicação da Spazio. Foi ali que consegui finalmente um lugar que acertasse o corte do meu cabelo. Ambiente aconchegante, atendimento top, e profissionais de mão cheia, completando assim uma experiência satisfatória. Indico de olhos fechados esta Barbearia a todos."
11. Junior B. · 4 meses atrás · ★★★★★
   "Local limpo e organizado.
   Atendimento do começo ao fim, nota 10!
   Parabéns a toda equipe Spazio."
12. Marcio S. · 4 meses atrás · ★★★★★
   "Cliente há mais de ano, posso dizer que a equipe é muito talentosa, detalhista e competente. Recomendo muito."
13. Daner V. · 4 meses atrás · ★★★★★
   "Ótimo atendimento. Excelente ambiente o Cabeleireiro Matheus é muito profissional e ótimo no que faz."
14. Dionardo V. · 4 meses atrás · ★★★★★
   "Excelente barbearia, um espaço aconchegante, profissionais qualificados, em especial o Vinicius o qual confio meu corte.
   Parabéns"
15. Nicolas Z. · 4 meses atrás · ★★★★★
   "Ótimo ambiente, atendimento e serviço de qualidade. Vinicius é um otimo barbeiro"
16. Thiago Z. · Editado um mês atrás · ★★★★★
   "​Um dos espaços de barbearia mais incríveis que já frequentei! Do acolhimento inicial à execução dos serviços, passando pela atmosfera e pela assistência ao cliente, tudo é impecável. Os profissionais são altamente capacitados e ainda compartilham orientações e ensinamentos para aprimorar a aparência. O local perfeito para quem busca uma atenção diferenciada!"
17. Patrick M. · 4 anos atrás · ★★★★★
   "A melhor Barbearia da Pedra Branca, e uma das melhores de Palhoça. Ambiente bem organizado e limpo, com ótimos profissionais e um ótimo atendimento, recomendo."
18. Mateus R. · 4 meses atrás · ★★★★★
   "Corto semanalmente com o barbeiro Vinicius, atendimento excelente, profissional e de qualidade, recomendo."
19. Bruna R. · Editado um mês atrás · ★★★★★
   "matehus  machado o melhor profissional
   a recepcionista uma querida e muito educada"
20. Sílvio R. · Editado 2 meses atrás · ★★★★★
   "Atendimento Marco espetacular, baita profissional, e faz o corte tanto barba quanto cabelo, muito bem!"
21. Rodrigo F. · um ano atrás · ★★★★★
   "Eu já corto o meu cabelo na Spazio há uns dois anos ou mais. Sempre bem recebido, os profissionais são muito amigáveis.
   
   Já cortei com três profissionais diferentes durante esse período e a qualidade se mantém."
22. Rafael F. · um ano atrás · ★★★★★
   "Muito bom o atendimento é espetacular, na oportunidade fui atendido e estou sendo acompanhado pelo Marco um profissional excelente. Recomendo. Muito obrigado"
23. Wesron S. · 7 meses atrás · ★★★★★
   "Local aconchegante profissionais muito bem qualificados atendimento humanizado  vale a pena o investimento não é sobre barbearia e sobre a experiência maravilhosa recomendo."
24. Thales C. · um ano atrás · ★★★★★
   "Uma das melhores barbearias que já frequentei. Desde a recepção na entrada, atendimento, ambiente, musica e os serviços são excelentes, a equipe totalmente qualificada, e passam uma experiência e conhecimento sobre as melhores premissas para cuidar do visual. Local ideal para quem procura ter um cuidado especial com o seu visual. Recomendo."
25. Bruno P. · 2 anos atrás · ★★★★★
   "Uma Barbearia incrível,.atendimento impecável,toda equipe sempre preocupada em atender da melhor forma possível seus clientes,,lugar agradável,.aconchegante!! Super indico a todos!! Quem ainda não teve a oportunidade de conhecer,.nao perca mais tempo,irá se surpreender!!! Fica meu agradecimento ao Diretor Jonathan e a toda equipe de colaboradores!!! Parabéns!!!👏🏻👏🏻👏🏻👏🏻"
26. Luis O. · 2 anos atrás · ★★★★★
   "São extremamente profissionais no que fazem, entendem vejo que não tive um corte mas sim uma experiência, e o valor investido, no início achei mais alto do que costumo paga, mas o serviço que prestam poderiam estar cobrando até mais 👏🏻👏🏻"
27. DOM T. · 2 anos atrás · ★★★★★
   "Que ambiente agradável, um padrão de atendimento incrível, cortei meu cabelo por mais de 8 anos em outro lugar, mas vindo morar perto da barbearia e pretendo ficar aqui por muito tempo. Parabéns!"
28. Daniel R. · um ano atrás · ★★★★★
   "Corto com o Eliel e o atendimento dele é simplesmente impecável! Cortava há 10 anos em outro lugar, mas depois que conheci a spazio mudei imediatamente. Equipe nota 10."
29. Marcos C. · um ano atrás · ★★★★★
   "Aqui os barbeiros e atendentes são muito simpáticos e bom de papo. A música ambiente é relaxante e colabora com o espaço que é harmônico e confortável. Os profissionais são diferenciados e muito bem preparado para atender o público."
30. Marcos P. · 2 anos atrás · ★★★★★
   "Sou cliente desde que cheguei em palhoça a uns 2 anos atrás, o atendimento da barbearia Spazio que recebo toda vez que vou cortar meu cabelo e barba é sensacional. Para quem gosta de atendimento bom e de profissionais eficientes e capacitados eu super indico a spazio!"
