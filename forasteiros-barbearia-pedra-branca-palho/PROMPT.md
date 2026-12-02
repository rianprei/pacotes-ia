# Tarefa: criar o site de 1 página da Forasteiros Barbearia Pedra Branca Palhoça com Visagismo

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Forasteiros Barbearia Pedra Branca Palhoça com Visagismo" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 409 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548988240690?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (409) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Forasteiros+Barbearia+Pedra+Branca+Palho%C3%A7a+com+Visagismo/data=!4m7!3m6!1s0x952735202de9a6c7:0x81f33609ef2b8829!8m2!3d-27.6246388!4d-48.6819735!16s%2Fg%2F11q_n_ylqb!19sChIJx6bpLSA1J5URKYgr7wk284E
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Forasteiros Barbearia Pedra Branca Palhoça com Visagismo — Barbearia em Pedra Branca</title>, e tags Open Graph:
    og:title = "Forasteiros Barbearia Pedra Branca Palhoça com Visagismo — Barbearia em Pedra Branca"
    og:description = "5,0 estrelas no Google com 409 avaliações. Pedra Branca, Palhoça."
    og:image = "https://forasteiros-barbearia-pedra-branca-palho.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://forasteiros-barbearia-pedra-branca-palho.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Forasteiros Barbearia Pedra Branca Palhoça com Visagismo com letreiro", "Corte degradê feito na Forasteiros Barbearia Pedra Branca Palhoça com Visagismo"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Forasteiros Barbearia Pedra Branca Palhoça com Visagismo
- Tipo: Barbearia
- Endereço: Av. Pedra Branca, 25 - Lj 02 - Pedra Branca, Palhoça - SC, 88137-272
- Bairro / cidade: Pedra Branca / Palhoça - SC
- Telefone: 048988240690
- Link do WhatsApp (usar nos botões): https://wa.me/5548988240690?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (409 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Forasteiros+Barbearia+Pedra+Branca+Palho%C3%A7a+com+Visagismo/data=!4m7!3m6!1s0x952735202de9a6c7:0x81f33609ef2b8829!8m2!3d-27.6246388!4d-48.6819735!16s%2Fg%2F11q_n_ylqb!19sChIJx6bpLSA1J5URKYgr7wk284E
- Instagram: não tem (não mostrar)
- Serviços listados no Google: api.whatsapp.com

### Horários (segunda a domingo)
- segunda-feira: 09:00–20:00
- terça-feira: 09:00–20:00
- quarta-feira: 09:00–20:00
- quinta-feira: 09:00–20:00
- sexta-feira: 09:00–20:00
- sábado: 09:00–18:00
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

### AVALIAÇÕES PARA O SITE (78 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Karol S. · um mês atrás · ★★★★★
   "Atendimento Padrão, Serviços de qualidade!
   PROFISSIONAL COM ALTO PADRÃO DE EXCELENTE!!!
   FUI ATENDIDA PELA BARBEIRA TATIELE, NOTA MIL !!! PROFISSIONAL DE ALTO NÍVEL , MUITO DEDICADA, DINÂMICA,DOMÍNIO EM ATENDIMENTO E EXCELÊNCIA!!! PARABÉNS POR ME ATENDER COM MUITA DEDICAÇÃO !!!
   Ambiente MUITO AGRADÁVEL!
   Sempre sou muito bem atendida !!!
   Vale muito a pena viver essa experiência !
   TIME ALTO PADRÃO!!!"
2. Glauciley T. · um mês atrás · ★★★★★
   "A melhor da região!
   Atendimento muito bom, local agradável, limpo!
   Ótimos profissionais!"
3. Alan C. · 4 dias atrás · ★★★★★
   "Sensacional, a melhor barbearia da região.
   Fui atendido pelo Eddie, o cara manda bem de mais.  E o VILA SUBIU 🇦🇹"
4. Joselino A. · uma semana atrás · ★★★★★
   "Venho de forquilhas pra cortar o cabelo com a Tati,atendimento top de primeira,presta atenção nos detalhes,e vê até o que eu não vejo,saio um príncipe."
5. Fabrício A. · um mês atrás · ★★★★★
   "Fui atendido pelo Eddie barber, o cara é fera, cuidadoso, atencioso, excelente profissional!
   
   Gostei tanto do corte que pedi pra ele me enviar a foto, e aqui está o resultado😁👊"
6. Davi C. · um mês atrás · ★★★★★
   "Meu cabelo era horrível até conhecer o melhor barbeiro da palhoça o edi, e além de bom barbeiro ele é muito gente boa, valeu sempre edi"
7. Diogo R. · um mês atrás · ★★★★★
   "Excelente experiência! Cuidado extremo com o cliente, produtos de qualidade e profissional de primeira."
8. Luana P. · um mês atrás · ★★★★★
   "Excelente espaço , ótimos profissionais com preço justo .
   Vídeo game que funciona , cadeira de massagem, cafezinho quentinho …."
9. João J. · um mês atrás · ★★★★★
   "Experiência incrível, uso e super recomendo. Com os melhores profissionais da grande Florianópolis"
10. Rasul A. · 5 meses atrás · ★★★★★
   "Primeira vez cortando o cabelo com o Ivan. Gostei muito do atendimento e do corte. Ele tem a mão leve, é caprichoso e muito profissional. Com certeza voltarei!"
11. Glauco H. · um ano atrás · ★★★★★
   "Ambiente muito confortável, recepção de respeito. Queria mudar meu corte e acertei em cheio na escolha. Nada de cortes só de máquina, a tesoura utilizada com muita técnica. Depois um bom creme (o qual pode ser adquirido no local) . Estacionamento amplo, fácil acesso. Virei cliente."
12. Rodrigo W. · 4 anos atrás · ★★★★★
   "Atende muito bem bairro o pedra branca, preço justo e corte de qualidade,excelentes profissionais."
13. Fabrício A. · 8 meses atrás · ★★★★★
   "Fui com cabelo de argentino e sai de lá bonitão, o Ivan é TOP, recomendo demais!"
14. Thalia O. · 4 anos atrás · ★★★★★
   "Atendimento nota 10. Levamos nosso filho de 3 anos para corte de cabelo, ele é super sensível na cabecinha e o corte foi muito tranquilo, foi tudo feito com cuidado e respeito. Pela primeira vez deu de usar maquininha nele 😅 fomos atendidos pelo Ivan, e somos muitos gratos pelo cuidado no atendimento."
15. Brenda B. · 2 anos atrás · ★★★★★
   "Excelente atendimento, ambiente incrível e os melhores profissionais, recomendo!"
16. Tayson A. · 11 meses atrás · ★★★★★
   "Minha primeira vez no Eco park e posso dizer que está sendo uma experiência incrível e única"
17. José C. · 11 meses atrás · ★★★★★
   "Atendimento excelente! A Jamili é super profissional e a Barbearia Forasteiros tem um ambiente top. Recomendo!"
18. Diego R. · 3 anos atrás · ★★★★★
   "Bom preço e ótimo atendimento. Satisfeito com o serviço e atendimento rápido, até sem agendamento. É só chegar que não vão ficar de braços cruzados sem te atender, Sabem tratar o cliente como VIP de verdade."
19. Altair T. · 4 anos atrás · ★★★★★
   "Lugar muito bom, ambiente limpo, arejado. Um atendimento sem igual com ótimos profissionais. Já sou cliente a mais de 3 anos e recomendo de olhos fechados."
20. ANDRÉ V. · 5 anos atrás · ★★★★★
   "Ambiente fantástico, atendimento personalizado! Profissionais de alto nível. Simplesmente o melhor da região. Não só indico mais também super recomendo e indico!"
21. Herisson F. · 4 anos atrás · ★★★★★
   "Perfeito desde o atendimento até o corte. Foram super solícitos e cortaram com toda paciência e perfeição tudo no tempo do meu filho, que possui autismo.
   Estamos muito satisfeitos e meu filho adorou, e quer voltar pra fazer os próximos cortes. Super recomendo!"
22. Fabrício T. · 11 meses atrás · ★★★★★
   "A Barbearia que eu sempre procurei! Atendimento e acolhimento fora do normal! Barbeiros confiantes e ótimos produtos para cabelo e barba!"
23. Arthur F. · 4 anos atrás · ★★★★★
   "Desde a primeira vez que fui, nunca mais deixei de ir. Serviço de qualidade e preço justo! Todos da equipe são muito gente boa e profissionais… Recomendo muito!"
24. Odilon J. · 4 anos atrás · ★★★★★
   "Excelente atendimento, ambiente agradável, preços suaves e serviços de ótima qualidade."
25. Bruno M. · 2 anos atrás · ★★★★★
   "Gostei de mas nota 10 Eddie uma cara que sabe oque faz muito bom atendimento  gostei de mas rapaz educado ótimo"
26. Leonardo O. · 4 anos atrás · ★★★★★
   "Melhor atendimento da região!! Ambiente agradável e limpo. Profissionais  extremamente qualificados. Recomendo demais!!"
27. Gustavo L. · 2 anos atrás · ★★★★★
   "Todos os barbeiros são ótimos no cabelo e na barba, produtos de qualidades disponíveis pra compra. Sempre atenciosos no pedido do corte e dispostos para opinar sobre o corte mas sempre respeitando a decisão do cliente"
28. Jonas R. · 4 anos atrás · ★★★★★
   "Ótimo atendimento, muito atenciosos e cuidadosos. Qualidade indispensável nos cortes, estão de parabéns!"
29. Ricardo H. · 2 anos atrás · ★★★★★
   "Excelente atendimento, com uma ótima qualidade no corte do meu cabelo! Gostei bastante da experiência e recomendo muito à todos da região! Ambiente limpo e confortável!"
30. Anderson A. · 4 anos atrás · ★★★★★
   "Sempre muito bom, aliás, excelente atendimento, além do que o Ivan já pegou o corte de primeira, fica sempre do jeito que eu gosto."
