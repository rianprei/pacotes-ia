# Tarefa: criar o site de 1 página da Barbearia Ponto Chic - Kobrasol - São José

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Barbearia Ponto Chic - Kobrasol - São José" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "4,8 no Google · 283 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548996394325?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (283) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Barbearia+Ponto+Chic+-+Kobrasol+-+S%C3%A3o+Jos%C3%A9/data=!4m7!3m6!1s0x95273623ffd42ab5:0x2293a71e18094ca6!8m2!3d-27.5996527!4d-48.6142523!16s%2Fg%2F1tfts800!19sChIJtSrU_yM2J5URpkwJGB6nkyI
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Barbearia Ponto Chic - Kobrasol - São José — Barbearia em Kobrasol</title>, e tags Open Graph:
    og:title = "Barbearia Ponto Chic - Kobrasol - São José — Barbearia em Kobrasol"
    og:description = "4,8 estrelas no Google com 283 avaliações. Kobrasol, São José."
    og:image = "https://barbearia-ponto-chic-kobrasol-sao-jose.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://barbearia-ponto-chic-kobrasol-sao-jose.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Barbearia Ponto Chic - Kobrasol - São José com letreiro", "Corte degradê feito na Barbearia Ponto Chic - Kobrasol - São José"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Barbearia Ponto Chic - Kobrasol - São José
- Tipo: Barbearia
- Endereço: R. Adhemar da Silva, 235 - Kobrasol, São José - SC, 88101-090
- Bairro / cidade: Kobrasol / São José - SC
- Telefone: 048996394325
- Link do WhatsApp (usar nos botões): https://wa.me/5548996394325?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 4,8 (283 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Barbearia+Ponto+Chic+-+Kobrasol+-+S%C3%A3o+Jos%C3%A9/data=!4m7!3m6!1s0x95273623ffd42ab5:0x2293a71e18094ca6!8m2!3d-27.5996527!4d-48.6142523!16s%2Fg%2F1tfts800!19sChIJtSrU_yM2J5URpkwJGB6nkyI
- Instagram: não tem (não mostrar)
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: 09:00–20:00
- terça-feira: 09:00–20:00
- quarta-feira: 09:00–20:00
- quinta-feira: 09:00–20:00
- sexta-feira: 09:00–20:00
- sábado: 08:30–16:00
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

### AVALIAÇÕES PARA O SITE (35 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Brendha P. · um mês atrás · ★★★★★
   "A barbearia é ótima!! O Mateus é um ótimo profissional, só cortou o cabelo do meu filho ali. Eles tem muita paciência com as crianças e sem contar que a estrutura é ótima! Tem brinquedos pras crianças e a temática faz total diferença. Recomendo de olhos fechados."
2. Gabriela P. · 2 anos atrás · ★★★★★
   "A melhor barbearia infantil que já fomos!! Ambiente totalmente personalizado, preparado para as crianças. Meu filho que sempre ficava inquieto, agora deixa cortar tranquilamente! Ele adorou as capas dos heróis e também o videogame!"
3. Gisele A. · 4 meses atrás · ★★★★★
   "primeiro corte de cabelo do meu bebê, barbeiro Mateus que atendeu. Foi paciente e rápido. Meu bebê Ficou lindo! Recomendo!"
4. Gabriel S. · 8 anos atrás · ★★★★★
   "Excelente profissionais. Ambiente climatizado e atendimento personalizado. Estacionamento particular. Preço justo"
5. Jessica F. · um ano atrás · ★★★★★
   "Meu filho tem 2 anos e resiste muito para cortar o cabelo. Levei nesse salão mesmo não sendo tão perto de casa porque pesquisei na internet e achei as avaliações muito boas.
   
   Valeu a pena, o corte ficou ótimo e tiveram toda paciência.
   Sempre que a gente estiver na Cidade será a minha opção de cortar o cabelo do meu filho.
   
   Muito obrigada mesmo. Vocês são muito profissionais. Nota 10!"
6. Bruno R. · 2 anos atrás · ★★★★★
   "Bom demais, profissionalismo puro, atenciosos e pacientes com crianças!  Sem falar na temática da barbearia Kids, show de bola!"
7. DANIEL V. · 10 meses atrás · ★★★★★
   "Local bacana, ambiente agradável, desde o primeiro dia que estive lá sou atendido pelo Gabriel, o cara é fera."
8. Tais F. · um ano atrás · ★★★★★
   "Ambiente tranquilo e acolhedor para os pequenos. Meu filho se sentiu tão à vontade que só quis chorar na hora de ir embora kkk"
9. Helena C. · um ano atrás · ★★★★★
   "Adorei a experiência! Ambiente acolhedor, equipe super paciente e divertida, ideal para crianças. Meu filho adorou e se sentiu confortável o tempo todo. Recomendo muito!"
10. Fabio S. · um ano atrás · ★★★★★
   "Já sou cliente há mais de 2 anos, ótimo atendimento, principalmente com a eficiência e a simpatia do Luiz, excelente profissional!"
11. Elvis C. · 8 anos atrás · ★★★★★
   "Levei meu bebê com 7 meses pra cortar o cabelo, foram bem atenciosos e foi tudo excelente."
12. Cantor O. · 3 anos atrás · ★★★★★
   "A melhor barbearia da cidade de São José SC.
   O atendimento é perfeito.
   O corte é perfeito.
   Totalmente climatizador o ambiente,e sem falar do café, chá,e bebidas.
   Eu e minha família só cortamos no ponto chique."
13. Marcos M. · 4 anos atrás · ★★★★★
   "Local perfeito e agradável para quem quer atendimento rápido e de qualidade.
   A empresa trabalha com vários profissionais, permitindo que o cliente faça a opção por um barbeiro de sua preferência, ou no caso de não ter preferência por um barbeiro, o atendimento seja realizado sem espera prolongada.
   Parabéns pelo empreendimento."
14. Bruno H. · 7 anos atrás · ★★★★★
   "Atendimento muito bom e sem hora marcada. O tempo tanto de espera quanto de corte é normal, nada além do que existe em outros lugares. O preço está de acordo com a região e qualidade dos profissionais. Recomendo!"
15. Maryna L. · 2 anos atrás · ★★★★★
   "Lugar super preparado, acolhedor e divertido. Profissionais pacientes e caprichosos, recomendo muito essa experiência."
16. Klaus T. · 2 anos atrás · ★★★★★
   "Excelente atendimento e rapidez. Recomendo!
   Atendimento acontece por ondem de chegada ou por horário marcado."
17. Wagner J. · 2 anos atrás · ★★★★★
   "Excelente profissional o Lucas. Meu 1° corte no Ponto Chic Barbearia e com o Lucas. Nota 10 !! Superou minha expectativa. Parabéns ao Lucas e ao Ponto Chic Barbearia."
18. Andrei S. · 4 anos atrás · ★★★★★
   "Excelente barbearia. Há vários profissionais atendendo o que torna o tempo de espera curto. Não é necessário agendamento. Já cortei o cabelo/ fiz a barba com vários profissionais e o trabalho/atendimento de todos foi muito bom! Recomendo!"
19. Luiz A. · 4 anos atrás · ★★★★★
   "Atendimento excelente e preço justo. Sempre corto com o Marroquino, mas todos são gente boa. Vale a pena!"
20. Thalia O. · 5 anos atrás · ★★★★★
   "Serviço muito bom. Levo meu filho de 2 anos pra cortar o cabelo com eles. São gentis e rápidos no serviço, além de entenderem que criança chora na hora."
21. Mandrake M. · 2 anos atrás · ★★★★★
   "Excelente ambiente,ótimos profissionais, também muito atenciosos com as crianças
   
   ,recomendo!"
22. Fernando H. · Editado 6 anos atrás · ★★★★★
   "Ótima barbearia, sou cliente a um bom tempo e sempre corto com o mesmo barbeiro. Ambiente climatizado e muito confortável, não é grande mas possui espaço kids, atendimento diferenciado e preços bons. Recomendo para quem procura qualidade, profissionalismos e bons preços."
23. Lorenzo H. · 2 anos atrás · ★★★★★
   "Ótima deram atenção para meu filho q e autista recomendo muito bem atencioso educados"
24. Rafael E. · 8 anos atrás · ★★★★★
   "Preço justo, bom atendimento... Fazem corte em crianças pequenas (2 anos), muito pacientes e atenciosos. Possuem carrinhos para entreter as crianças enquanto cortam o cabelo."
25. Annelise M. · 2 anos atrás · ★★★★★
   "Ambiente lúdico e acolhedor para as crianças, além de profissionais especializados em corte infantil. Amamos!!!"
26. Estefani S. · 2 anos atrás · ★★★★★
   "Ambiente maravilhoso, profissionais competentes e super pacientes, recomendo muito!"
27. Guinchos M. · 7 anos atrás · ★★★★★
   "Atendimento excelente, meu pequeno tem 1 ano e 8 meses e o pessoal foi bem atencioso"
28. Leandro M. · Editado 8 meses atrás · ★★★★★
   "Sempre sou muito bem atendido, os barbeiros são rápidos e eficientes! Nunca precisei aguardar muito para ser atendido. Recomendo demais! ⭐️⭐️⭐️⭐️⭐️"
29. Maryana C. · 2 anos atrás · ★★★★★
   "Lugar lindo, acolhedor e super divertido para as nossas crianças! Amei a experiência! 😍👏🏻"
30. Junior G. · 9 anos atrás · ★★★★★
   "Atendimento  de imediato  e atencioso logo na porta do recinto.  Ambiente  agradável.  Pude conhecer  o ambiente  pelo Google  Maps,  visualizando  fotos internas no ambiente  em 360°."
