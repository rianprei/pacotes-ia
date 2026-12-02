# Tarefa: criar o site de 1 página da Barbearia Don Pedro Barbershop

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Barbearia Don Pedro Barbershop" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "4,9 no Google · 268 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548999150822?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (268) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Barbearia+Don+Pedro+Barbershop/data=!4m7!3m6!1s0x952735a01c9a100b:0xbf609d511a1eb4e0!8m2!3d-27.6352553!4d-48.6745135!16s%2Fg%2F11df0n35xj!19sChIJCxCaHKA1J5UR4LQeGlGdYL8
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Barbearia Don Pedro Barbershop — Barbearia em Passa Vinte</title>, e tags Open Graph:
    og:title = "Barbearia Don Pedro Barbershop — Barbearia em Passa Vinte"
    og:description = "4,9 estrelas no Google com 268 avaliações. Passa Vinte, Palhoça."
    og:image = "https://barbearia-don-pedro-barbershop.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://barbearia-don-pedro-barbershop.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Barbearia Don Pedro Barbershop com letreiro", "Corte degradê feito na Barbearia Don Pedro Barbershop"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Barbearia Don Pedro Barbershop
- Tipo: Barbearia
- Endereço: R. Pref. Reinoldo Alves, 1345 - Passa Vinte, Palhoça - SC, 88132-001
- Bairro / cidade: Passa Vinte / Palhoça - SC
- Telefone: 048999150822
- Link do WhatsApp (usar nos botões): https://wa.me/5548999150822?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 4,9 (268 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Barbearia+Don+Pedro+Barbershop/data=!4m7!3m6!1s0x952735a01c9a100b:0xbf609d511a1eb4e0!8m2!3d-27.6352553!4d-48.6745135!16s%2Fg%2F11df0n35xj!19sChIJCxCaHKA1J5UR4LQeGlGdYL8
- Instagram: não tem (não mostrar)
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: 09:00–12:00, 13:30–19:00
- terça-feira: 09:00–12:00, 13:30–19:00
- quarta-feira: 09:00–12:00, 13:30–19:00
- quinta-feira: 09:00–12:00, 13:30–19:00
- sexta-feira: 09:00–12:00, 13:30–19:30
- sábado: 08:00–12:00, 13:00–17:00
- domingo: Fechado

### Fotos enviadas (pasta fotos/) — 7 fotos postadas pelo próprio estabelecimento
- fotos/01.jpg
- fotos/02.jpg
- fotos/03.jpg
- fotos/04.jpg
- fotos/05.jpg
- fotos/06.jpg
- fotos/07.jpg

### AVALIAÇÕES PARA O SITE (38 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Daiana O. · um mês atrás · ★★★★★
   "Lugar aconchegante, ótimo  atendimento  tanto para adultos  como para crianças. Meu filho tem TDH e foi muito  bem acolhido pelos profissionais. Atendimento  super humanizado  perfeito para todo tipo de cliente. Ótimo ambiente. Adorei e ja fiquei cliente. Levo meu filho de 12 anos lá. E sempre bem atendido e o Atendimento  é  rápido  e limpo. perfeito!! Vale apena conferir!"
2. Eduardo J. · 2 meses atrás · ★★★★★
   "Realizei um novo corte de cabelo, fiquei muito satisfeito com o resultado final. Recomendo, Jeferson manja muito"
3. Jorge M. · 3 meses atrás · ★★★★★
   "Excelente corte e preço bom. Melhor opção aqui na região da Pedra Branca e Pagani."
4. Luan S. · 6 meses atrás · ★★★★★
   "Atendimento excelente, corte incrível e ótima interação. Recomendo bastante, local organizado e bem decorado. Parabéns"
5. Rodrigo S. · 5 meses atrás · ★★★★★
   "Foi muito bem recebido .
   Corte muito bom gostei muito.
   Barba perfeita...
   Já sou cliente"
6. Isadora S. · um ano atrás · ★★★★★
   "Ótimo Corte de cabelo infantil Atendimento excelente. Com certeza voltaremos. Parabéns ! Profissional Samuel"
7. Arthur F. · 10 meses atrás · ★★★★★
   "Ambiente agradável, limpo e aconchegante! E os cara mandam muito bem no corte! Parabéns!!! Super indico!"
8. Leonildo G. · 7 anos atrás · ★★★★★
   "Ótimo lugar, excelentes profissionais e um bom atendimento,
   Sou cliente a mais de ano e não vou em outro lugar.
   Super recomendo"
9. Andre C. · um ano atrás · ★★★★★
   "Excelente atendimento na região, bom preço, boa localização, um ambiente bem descontraído e excelentes profissionais, recomendo."
10. Matheus M. · Editado 2 anos atrás · ★★★★★
   "Já corto meu cabelo a alguns anos na Don Pedro, sem dúvidas é a melhor de Palhoça.
   
   Atendimento de qualidade, que faz você se sentir bem, desde a hora do corte até o resultado final..
   
   Parabéns pelo trabalho, vocês fazem a diferença!!"
11. Everton A. · Editado 3 anos atrás · ★★★★★
   "O cara é bom demais, muito detalhista no que faz, moro no real parque e vou pra palhoça só pra cortar alí, a maioria das vezes corto com o Samuel, mas o pessoal são muito bons tbm.
   Parabéns mesmo!"
12. Jonas C. · 6 anos atrás · ★★★★★
   "Excelente atendimento. Trabalho de qualidade, com um profissionalismo diferenciado.
   Parabéns  pelo atendimento. Nota 10."
13. Guilherme R. · 7 anos atrás · ★★★★★
   "Ambiente alto astral, recepção excelente, profissionais atenciosos e preocupados em fornecer o corte almejado pelo cliente. Ótimo custo benefício, recomendo!!!"
14. Carlos L. · 3 anos atrás · ★★★★★
   "O local encontra-se foi reformado e ficou muito bom. Top também é o atendimento deles."
15. Danilo L. · Editado 3 anos atrás · ★★★★★
   "Os guri são feras!
   Ambiente climatizado, mesa de sinuca, cerveja gelada.
   Atendimento personalizado com horários agendado.
   Recomendo!"
16. SIDNEI A. · 3 anos atrás · ★★★★★
   "Atendimento ótimo,  excelente trabalho. Super recomendo. Parabéns pelo profissionalismo 💪💪💪"
17. Alex L. · 7 anos atrás · ★★★★★
   "Recomendo a todos. Utilizo os serviços já faz tempo, atendimento é diferenciado e o preço é justo. Parabéns a toda a equipe"
18. Olivia M. · 3 anos atrás · ★★★★★
   "Profissionais qualificados e atenciosos! Ambiente super agradável, com atendimento top! O app facilita o agendamento"
19. Leandro A. · 6 anos atrás · ★★★★★
   "Ambiente agradável demais . Atendimento excelente, sem contar o ar condicionado na temperatura ideal ... Show ..nota mil"
20. Ana C. · 8 anos atrás · ★★★★★
   "Ótimo ambiente, profissionais excelentes, sempre levo meu filho e gostamos muito. Tem wi-fi, mesa de sinuca e atendimento personalizado!"
21. Israel F. · 7 anos atrás · ★★★★★
   "Ótimo atendimento, ótimos profissionais, funcionários muito simpáticos e gentis! Super recomendo S2"
22. Izadora S. · 3 anos atrás · ★★★★★
   "Barbearia top!
   Ambiente climatizado...
   Profissionais super atenciosos!
   Além do app, que facilita e agilizar na hora de marcar horário pra ir cortar.
   Super recomendo!"
23. Gustavo S. · 7 anos atrás · ★★★★★
   "Ambiente show de bola, climatizado, , atendimento nota 10, preço mais do que justo e serviço profissional!"
24. Léo F. · Editado 3 anos atrás · ★★★★★
   "Cliente a mais de ano, ótimo ambiente com excelentes profissionais, e ótimo atendimento super recomendo."
25. Adri · um ano atrás · ★★★★★
   "Meu filho sempre corta com o Jefferson, excelente barbeiro, juntamente com os demais."
26. Filipe A. · 7 anos atrás · ★★★★★
   "Lugar muito organizado, profissionais excelentes. Só corto meu cabelo lá. Locação boa, bairro bom."
27. Eduardo R. · 4 anos atrás · ★★★★★
   "Barbearia top demais! Frequento desde 2019, o atendimento é excelente, os preços também e os profissionais então... São nota 10!"
28. Jéssica C. · 3 anos atrás · ★★★★★
   "Meu marido é chato com o cabelo e barba, ele amaa o serviço!! Ja é fidelizado com o barbeiro Douglas e indica pra todos os amigos"
29. Evandro J. · 3 anos atrás · ★★★★★
   "Ambiente temáticomuit top, climatizado, e com pessoal super atencioso!  Recomendo."
30. Alex S. · 7 anos atrás · ★★★★★
   "Frequento a Barbearia Don Pedro já a algum tempo e o atendimento do pessoal é top!! Pode ir sem dúvidas... Valew pessoal!!!!"
