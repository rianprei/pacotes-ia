# Tarefa: criar o site de 1 página da D'La Costa Pagani Barber Shop e Tabacaria - Pagani (Anexo ao Bistek)

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "D'La Costa Pagani Barber Shop e Tabacaria - Pagani (Anexo ao Bistek)" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "4,8 no Google · 96 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548988414724?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (96) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/D%27La+Costa+Pagani+Barber+Shop+e+Tabacaria+-+Pagani+%28Anexo+ao+Bistek%29/data=!4m7!3m6!1s0x952735d97a225831:0x8a34219aa36a2eeb!8m2!3d-27.6388082!4d-48.6828024!16s%2Fg%2F11s56spcyw!19sChIJMVgietk1J5UR6y5qo5ohNIo
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>D'La Costa Pagani Barber Shop e Tabacaria - Pagani (Anexo ao Bistek) — Barbearia em Passa Vinte</title>, e tags Open Graph:
    og:title = "D'La Costa Pagani Barber Shop e Tabacaria - Pagani (Anexo ao Bistek) — Barbearia em Passa Vinte"
    og:description = "4,8 estrelas no Google com 96 avaliações. Passa Vinte, Palhoça."
    og:image = "https://d-la-costa-pagani-barber-shop-e-tabacari.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://d-la-costa-pagani-barber-shop-e-tabacari.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da D'La Costa Pagani Barber Shop e Tabacaria - Pagani (Anexo ao Bistek) com letreiro", "Corte degradê feito na D'La Costa Pagani Barber Shop e Tabacaria - Pagani (Anexo ao Bistek)"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: D'La Costa Pagani Barber Shop e Tabacaria - Pagani (Anexo ao Bistek)
- Tipo: Barbearia
- Endereço: Anexo ao Bistek Supermercado - Av. Atílio Pedro Pagani, 1300 - Sl 04 - Passa Vinte, Palhoça - SC, 88132-149
- Bairro / cidade: Passa Vinte / Palhoça - SC
- Telefone: 048988414724
- Link do WhatsApp (usar nos botões): https://wa.me/5548988414724?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 4,8 (96 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/D%27La+Costa+Pagani+Barber+Shop+e+Tabacaria+-+Pagani+%28Anexo+ao+Bistek%29/data=!4m7!3m6!1s0x952735d97a225831:0x8a34219aa36a2eeb!8m2!3d-27.6388082!4d-48.6828024!16s%2Fg%2F11s56spcyw!19sChIJMVgietk1J5UR6y5qo5ohNIo
- Instagram: https://instagram.com/dlacostabarbershop.pagani?igshid=YmMyMTA2M2Y=
- Serviços listados no Google: cashbarber.com.br

### Horários (segunda a domingo)
- segunda-feira: 09:00–21:00
- terça-feira: 09:00–21:00
- quarta-feira: 09:00–21:00
- quinta-feira: 09:00–21:00
- sexta-feira: 09:00–21:00
- sábado: 09:00–21:00
- domingo: 14:00–20:00

### Fotos enviadas (pasta fotos/) — 9 fotos postadas pelo próprio estabelecimento
- fotos/01.jpg
- fotos/02.jpg
- fotos/03.jpg
- fotos/04.jpg
- fotos/05.jpg
- fotos/06.jpg
- fotos/07.jpg
- fotos/08.jpg
- fotos/09.jpg

### AVALIAÇÕES PARA O SITE (31 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Eduardo S. · 3 meses atrás · ★★★★★
   "Atendimento nota 10! Atendimento rápido e o corte ficou perfeito.
   O Cristian é super atencioso, manja demais e respeita o que você pede. Ainda dá dicas de como cuidar do cabelo.
   Corte impecável e preço justo.
   Cheguei meio perdido e saí estiloso kkkk Já virei cliente fiel. Recomendo muito!"
2. Antonio D. · 3 meses atrás · ★★★★★
   "Experiência excelente! Atendimento muito bom, O barbeiro Christian é super profissional, caprichoso e atencioso aos detalhes. O corte ficou exatamente como eu queria. Com certeza voltarei e recomendo para quem procura um barbeiro de confiança!"
3. Pecado U. · 3 meses atrás · ★★★★★
   "Atendimento e barbearia impecáveis! Levei meu filho pra cortar o cabelo e fomos super bem atendidos. O profissional que nos atendeu foi o João, voltaremos mais vezes com toda certeza!"
4. Leandro S. · 3 meses atrás · ★★★★★
   "Corto o cabelo com o Christian e o atendimento dele é ótimo. Entendeu desde o início o estilo de corte que eu queria e desde então só corto com ele. Faz quase 1 ano que assino o Clube D'La Costa e não me arrependo."
5. Cristiano R. · 3 meses atrás · ★★★★★
   "Christian, gostaria de registrar meu elogio pelo excelente atendimento. Você foi muito atencioso, prestativo e profissional durante todo o processo, sempre demonstrando dedicação e disposição para ajudar. Com certeza, seu atendimento fez toda a diferença. Parabéns pelo ótimo trabalho! Recomendo! ⭐⭐⭐⭐⭐"
6. Mariane A. · 3 meses atrás · ★★★★★
   "Barbearia muito boa, o barbeiro Christian  sempre é o escolhido para cortar o cabelo do meu filho, ele tem muita cossegas, o barbeiro sempre tem paciência e é um otimo profissional."
7. Heloise T. · 3 meses atrás · ★★★★★
   "Já cortava meu cabelo com o profissional João, e quando soube que ele mudou fui atrás para cortar com ele kkk, ótimo profissional e o lugar super agradável❤️"
8. Guilherme C. · 3 meses atrás · ★★★★★
   "Tenho clube e vale muito a pena. Sou atendido pelo Christian, que além de cortar bem, é muito gente boa. O único defeito é que ele é São Paulino."
9. Martin L. · 3 meses atrás · ★★★★★
   "Gostaria de elogiar o atendimento do barbeiro Christian, cara engraçado, corta bem demais, sempre um ótimo atendimento da barbearia toda, melhor barbearia da palhoça."
10. Erika R. · 3 meses atrás · ★★★★★
   "O João é o melhor barbeiro que já conheci! Super atencioso, cuidadoso e detalhista. Trabalho impecável e barbearia linda 👏🏼👏🏼👏🏼"
11. Jailson S. · 3 meses atrás · ★★★★★
   "Lugar top, sempre sou muito bem atendido, o profissional Christian é um barbeiro muito bom, continue assim 👍"
12. South C. · 3 meses atrás · ★★★★★
   "Muito bom o local, barbeiro Christian excelente profissional me atendeu super bem e a recepção foi muito pratica"
13. Cibelle P. · 3 meses atrás · ★★★★★
   "Atendimento perfeito super indico a barbearia em especial o barbeiro João sempre atencioso com seus clientes ótimo trabalho"
14. Daiane S. · 3 meses atrás · ★★★★★
   "Atendimento excelente do barbeiro Christian, levei meu sobrinho pra cortar com ele e sem dúvidas voltarei sempre!"
15. Amanda M. · 3 meses atrás · ★★★★★
   "Fui com meu filho e meu marido atendimento impecável
   E o barbeiro Christian que atendeu super educado e atencioso!"
16. Eduardo A. · 3 meses atrás · ★★★★★
   "Ambiente agradável e ótimos profissionais, o barbeiro Christian é espetacular, desde atenção ao corte. Recomendo."
17. Diego B. · 3 meses atrás · ★★★★★
   "Ótimo ambiente, barbeiro Christian corta meu cabelo desde 2023, profissional excelente."
18. Luiza · 3 meses atrás · ★★★★★
   "Espaço excelente pra família, atendimento top!! Fui atendida pelo profissional João. Já ganhou uma cliente 👊"
19. Lucas O. · 3 meses atrás · ★★★★★
   "Barbearia top de linha! Corto cabelo com o Christian, sempre muito bem atendido!"
20. Jefferson L. · 3 meses atrás · ★★★★★
   "Barbearia boa, o profissional Christian é um excelente barbeiro e o  atendimento é qualificado."
21. João S. · 3 meses atrás · ★★★★★
   "Cortei com o barbeiro Christian, corte sensacional, local muito bom e atendimento diferenciado"
22. Antonio S. · 3 meses atrás · ★★★★★
   "Corto aqui ja fazem dois anos, sempre com o Cristhian, os cortes sempre ficam tops."
23. Rafael C. · 6 meses atrás · ★★★★★
   "ja corto meu cabelo  1 ano com eles todos cabeleireiro profissionais  super indico"
24. Paulo K. · 8 meses atrás · ★★★★★
   "Sou cliente há bastante tempo e sempre fui muito bem atendido. Estão de parabéns pelo excelente serviço!"
25. Gabriel M. · 2 anos atrás · ★★★★★
   "Passando pra agradecer esse rapaz da foto, o qual não pegamos o nome na correria, mas que quem tiver a oportunidade de ir e cortar com ele terá sorte!
   Cortou o cabelo do meu filho com a maior paciência do mundo, dando o tempo dele sem pressa e com bastante carisma! Quero agradecer a esse profissional! De coração ❤️
   O estabelecimento em si é maravilhoso, aconchegante e recepção maravilhosa!!"
26. Digo O. · 8 meses atrás · ★★★★★
   "Recomendo, ambiente descontraído, profissionais de altíssima qualidade e preço justo."
27. Francisco K. · 3 anos atrás · ★★★★★
   "Recomendo a todos conhecer a barbearia, atendimento top , ambiente limpo e organizado,e o barbeiro Bruno ótimo profissional!!!"
28. Roni R. · 4 anos atrás · ★★★★★
   "Profissionais de alta qualidade, lugar incrível! Com certeza todo mundo deve conhecer o trabalho deles!"
29. Rafael M. · 4 anos atrás · ★★★★★
   "Como sempre serviços muito top!! Em especial o profissional JEFERSON ..
   Muito atencioso, profissional qualificado, e cuidadoso!!
   Super recomendo!!!"
30. Vladimir M. · 4 anos atrás · ★★★★★
   "Ambiente agradável, excelente o atendimento e profissionais capacitados e atenciosos."
