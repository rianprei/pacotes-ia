# Tarefa: criar o site de 1 página da Barbearia La Cruz ( bela vista, palhoça )

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Barbearia La Cruz ( bela vista, palhoça )" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "4,9 no Google · 122 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548988174962?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (122) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Barbearia+La+Cruz+%28+bela+vista,+palho%C3%A7a+%29/data=!4m7!3m6!1s0x95273549022404df:0x41cba1520748ad4c!8m2!3d-27.657753!4d-48.694029!16s%2Fg%2F11nftsjttc!19sChIJ3wQkAkk1J5URTK1IB1Khy0E
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Barbearia La Cruz ( bela vista, palhoça ) — Barbearia em Bela Vista</title>, e tags Open Graph:
    og:title = "Barbearia La Cruz ( bela vista, palhoça ) — Barbearia em Bela Vista"
    og:description = "4,9 estrelas no Google com 122 avaliações. Bela Vista, Palhoça."
    og:image = "https://barbearia-la-cruz-bela-vista-palhoca.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://barbearia-la-cruz-bela-vista-palhoca.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Barbearia La Cruz ( bela vista, palhoça ) com letreiro", "Corte degradê feito na Barbearia La Cruz ( bela vista, palhoça )"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Barbearia La Cruz ( bela vista, palhoça )
- Tipo: Barbearia
- Endereço: Ao lado Magno Bike - R. José Cosme Pamplona, 2543 - Sl 02 - Bela Vista, Palhoça - SC, 88132-700
- Bairro / cidade: Bela Vista / Palhoça - SC
- Telefone: 048988174962
- Link do WhatsApp (usar nos botões): https://wa.me/5548988174962?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 4,9 (122 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Barbearia+La+Cruz+%28+bela+vista,+palho%C3%A7a+%29/data=!4m7!3m6!1s0x95273549022404df:0x41cba1520748ad4c!8m2!3d-27.657753!4d-48.694029!16s%2Fg%2F11nftsjttc!19sChIJ3wQkAkk1J5URTK1IB1Khy0E
- Instagram: não tem (não mostrar)
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: 09:00–20:00
- terça-feira: 09:00–20:00
- quarta-feira: 09:00–20:00
- quinta-feira: 09:00–20:00
- sexta-feira: 09:00–20:00
- sábado: 09:00–17:30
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

### AVALIAÇÕES PARA O SITE (17 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Elizandro C. · 3 semanas atrás · ★★★★★
   "Excelente atendimento da rapaziada, ambiente top de mais, sem palavras, gurizada, tamo junto, continue nesta pegada que. Que o sucesso é garantido..."
2. Janice T. · um mês atrás · ★★★★★
   "Excelente atendimento, ambiente acolhedor e o profissional que nos atendeu foi muito atencioso e dedicado, super recomendo."
3. Ana P. · um mês atrás · ★★★★★
   "Ótimo atendimento e Corte! Recommend meu filho de 12 adorou! Parabéns! Ambiente tranquilo e familiar"
4. Kaeu G. · um mês atrás · ★★★★★
   "Barbearia padrão, ótimo atendimento, régua e muita qualidade sem falar na resenha, barbeiro Israel corta muito 📐"
5. Leonardo V. · Editado um mês atrás · ★★★★★
   "Ótimo atendimento e o corte melhor ainda, Venho a mais de 5 anos e segue sendo a melhor!"
6. Marcos J. · 2 anos atrás · ★★★★★
   "Excelente atendimento e cordialidade. O Lucas, que geralmente me atende, tem um ótimo capricho e sempre bom papo.
   Ambiente amigável e bem eficiente o método de agendamento via App Barber.
   Sem esperas e atendimento sempre no horário.
   Vou sempre ali para meu corte e também para o meu filho de 9 anos.
   Recomendo a todos do bairro (e fora dele também)!!"
7. Ryan L. · 11 meses atrás · ★★★★★
   "Barbeiros todos bem humorados sem contar a organização da equipe e também o ótimo barbeiro ismael que me deixou na régua máxima"
8. Thais M. · um ano atrás · ★★★★★
   "A melhor barbearia, saímos de São José pra cortar o cabelo com eles. O Lucas proprietário sempre muito paciente pra cortar o cabelo do meu filho!"
9. Geovana S. · 2 anos atrás · ★★★★★
   "Lugar maravilhoso e acolhedor. Profissionais muito simpáticos e receptivos. Meu filho sempre corta o cabelo nesse local e adora."
10. DHI-HIGIENIZACAO.COM. B. · 2 anos atrás · ★★★★★
   "Atendimento de primeira,  cordial e atenciosos, o preço justo e o corte ficou perfeito 👌,  indico sem medo 👍"
11. Alex C. · Editado 3 semanas atrás · ★★★★★
   "Excelente atendimento de todos os barbeiros com ótimo corte e lugar muito limpo , organizado e familiar"
12. Argemiro S. · 2 anos atrás · ★★★★★
   "Desde ja agradeço o atendimento pois foi muito bom , barbearia organizada pessoas educadas concerteza voltarei"
13. Vanessa V. · 2 anos atrás · ★★★★★
   "Corte de qualidade, levo meu filho sempre, pois são atenciosos, fazem com cuidado."
14. O G. · 2 anos atrás · ★★★★★
   "Gostei do local. O barbeiro que me atendeu fez um excelente trabalho. Me senti bem no local. Indico uma visita."
15. Luiz P. · 2 anos atrás · ★★★★★
   "Corte muito bonito profissionais experientes e brm capacitados, e tem bolachinha"
16. Flavio R. · 2 anos atrás · ★★★★★
   "As instalações da barbearia são ótimas. O atendimento e os profissionais são excelentes. Recomendo !!"
17. Marcosestevao · 3 anos atrás · ★★★★★
   "Barbearia top de mais .... super reconendo atendimento perfeito e corte melhor ainda"
