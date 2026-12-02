# Tarefa: criar o site de 1 página da Estilo mix barbearia

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Estilo mix barbearia" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "4,9 no Google · 125 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548988798770?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (125) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Estilo+mix+barbearia/data=!4m7!3m6!1s0x95274bd7dad8485d:0x646c5978ab18bc31!8m2!3d-27.5995883!4d-48.6431367!16s%2Fg%2F11y1qx15h7!19sChIJXUjY2tdLJ5URMbwYq3hZbGQ
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Estilo mix barbearia — Barbearia em Forquilhinhas</title>, e tags Open Graph:
    og:title = "Estilo mix barbearia — Barbearia em Forquilhinhas"
    og:description = "4,9 estrelas no Google com 125 avaliações. Forquilhinhas, São José."
    og:image = "https://estilo-mix-barbearia.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://estilo-mix-barbearia.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Estilo mix barbearia com letreiro", "Corte degradê feito na Estilo mix barbearia"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Estilo mix barbearia
- Tipo: Barbearia
- Endereço: R. Princesa Isabel, 101 - Forquilhinhas, São José - SC, 88106-730
- Bairro / cidade: Forquilhinhas / São José - SC
- Telefone: 048988798770
- Link do WhatsApp (usar nos botões): https://wa.me/5548988798770?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 4,9 (125 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Estilo+mix+barbearia/data=!4m7!3m6!1s0x95274bd7dad8485d:0x646c5978ab18bc31!8m2!3d-27.5995883!4d-48.6431367!16s%2Fg%2F11y1qx15h7!19sChIJXUjY2tdLJ5URMbwYq3hZbGQ
- Instagram: não tem (não mostrar)
- Serviços listados no Google: wa.me

### Horários (segunda a domingo)
- segunda-feira: 09:30–19:30
- terça-feira: 09:30–19:30
- quarta-feira: 09:30–19:30
- quinta-feira: 09:30–19:30
- sexta-feira: 09:30–19:30
- sábado: 09:30–18:00
- domingo: Fechado

### Fotos enviadas (pasta fotos/) — 4 fotos postadas pelo próprio estabelecimento
- fotos/01.jpg
- fotos/02.jpg
- fotos/03.jpg
- fotos/04.jpg

### AVALIAÇÕES PARA O SITE (24 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Nathan V. · 3 meses atrás · ★★★★★
   "Ótimo atendimento , todos os profissionais são qualificados , atenciosos e comprometidos com o cliente .
   Além do preço justo , o atendimento com hora marcada é um diferencial.
   Estão sempre inovando e apresentando as melhores opções para o cliente."
2. William C. · um mês atrás · ★★★★★
   "Excelente, muito bom, Indico com certeza, eles tem uma assinatura que facilita demais pra gente que tem horário corrido, top de verdade."
3. Sara M. · 4 meses atrás · ★★★★★
   "Atendimento excelente, profissionais dominam bem as técnicas, estrutura bem aconchegante e a recepção maravilhosa que essa barbearia oferece a seus clientes !!! Super indico 😍😍😍😍✨✨✨
   É uma satisfação ser cliente de vcs ❤️"
4. Gabriel V. · 3 meses atrás · ★★★★★
   "Atendimento e corte excelentes, nota 10 em todos os quesitos😅🥳
   
   Recomendo muito!"
5. Michael C. · 4 meses atrás · ★★★★★
   "Já sou cliente a mais de um ano o trabalho deles são de muita qualidade e o ambiente bem confortável nota 10/10"
6. Tiago O. · um ano atrás · ★★★★★
   "Já conheço o trabalho do meu barbeiro aqui a quase 4 anos , e super indico pois aqui tem responsabilidade em entregar o  melhor serviço,   quando vier cortar não reclame do tempo, pois você e outros clientes estão comprando o tempo e trabalho desse excelente especialista"
7. Alvaro F. · 4 meses atrás · ★★★★★
   "Sao 3 profissionais excelentes , nível top
   
   O atendimentos e a educação são os melhores ...recomendo demas"
8. Calebe · 3 meses atrás · ★★★★★
   "Os cara é bão, atendimento é 10 e os barbeiros são top de linha. Nada a reclamar"
9. Izequiel C. · 3 meses atrás · ★★★★★
   "Atendimento é excelente e o plano de fidelidade é uma ótima opção com preço justo!"
10. Augusto M. · um ano atrás · ★★★★★
   "Atendimento impecável na Barbearia Estilo Mix, em São José - SC! Profissionais super qualificados, ambiente limpo, confortável e com ótimo custo-benefício. A barbearia tem estilo, pontualidade e um atendimento diferenciado que realmente se destaca na região. Recomendo para quem busca uma barbearia de confiança em São José com serviços de qualidade. Com certeza virei cliente fiel!"
11. Cris O. · um ano atrás · ★★★★★
   "Higno é um profissional sensacional, está sempre buscando se aprimorar e oferecer um atendimento especializado, único na região. Ele não somente consegue captar o desejo do cliente como executa os cortes, aparas e tratamentos com maestria. Recomendo!"
12. Cl9udio S. · 2 anos atrás · ★★★★★
   "A melhor de todas a barbearias de Forquilinhas. Atendimento Top! Indicado para qualquer tipo de cabelo. Pq os caras são foras curva. Sabem trabalhar com muita eficiência, stilo, e deixa os clientes satisfeitos com a o atendimento.
   Então, não tem outra opção.
   Venha logo deixar seu cabelo na régua na Stilo mix barbearia."
13. Welington G. · um ano atrás · ★★★★★
   "Cara top, atendimento de qualidade e muito profissional. Sempre fui muito bem atendido. Recomendo muito. ✨"
14. Lucimar L. · 2 anos atrás · ★★★★★
   "Primeira vez ,na barbearia  mix,guris um amor de simpatia,educados,corte maravilhoso levei meus dois guris um é  autista eles teve maior carinho recomendo. Parabéns"
15. Fernando L. · 2 anos atrás · ★★★★★
   "Atendimento com muita atenção , muito bom atendimento, indico a todos pra cortar . Obs primeira vez que corto cabelo mais já quero volta novamente."
16. Everton A. · 2 anos atrás · ★★★★★
   "Aki e top vc e bem.recebido e bem cuidado sai im novo homen kkkk top os guri ali muito bom vai sem medo que ali é proficional na parada abração pra eles e o guri da  Estilo Mix Barbearia 🫡😉🤙👍"
17. Marcos B. · 2 anos atrás · ★★★★★
   "Primeira vez na barbearia gostei muito, super bem educados simpáticos e os cortes são muito bons, estão de parabéns 🤝🏻"
18. Allan C. · 2 anos atrás · ★★★★★
   "Ótimo atendimento
   Cordialidade
   Corte maneiro e, durante o mesmo, o cliente é questionado sobre suas preferências."
19. Emanuel L. · 2 anos atrás · ★★★★★
   "Ótima barbearia, sou novo na cidade e me identifiquei muito com os caras, se bobear a melhor barbearia do bairro de forquilhinhas"
20. Calebe S. · 2 anos atrás · ★★★★★
   "Ótima barbearia, corte muito bem feito, o melhor lugar daqui de SC. Corte bonito pro meu evento ❤️"
21. Jeferson M. · 2 anos atrás · ★★★★★
   "Excelente profissional fui bem atendido corta o cabelo muito bem com uma ótima equipe ."
22. Aryel G. · 2 anos atrás · ★★★★★
   "Nota mil. Excelente barbearia com ótimos profissionais 👏👏👏 atendimento de qualidade e ambiente agradável"
23. Leandro S. · 2 anos atrás · ★★★★★
   "Pra mim a melhor de forquilinhas obrigado meus amigos pelo atendimento top sempre Deus abençoe."
24. Breno P. · 2 anos atrás · ★★★★★
   "O melhor da Forquilhinhas! Ótimo atendimento, ambiente agradável e profissionais altamente qualificados."
