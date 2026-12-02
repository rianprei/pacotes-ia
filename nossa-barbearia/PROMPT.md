# Tarefa: criar o site de 1 página da NOSSA!BARBEARIA

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "NOSSA!BARBEARIA" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 114 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548991452613?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (114) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/NOSSA!BARBEARIA/data=!4m7!3m6!1s0x952749bfcd2372db:0xb7940993b0910375!8m2!3d-27.5640099!4d-48.624063!16s%2Fg%2F11nxg69r2g!19sChIJ23Ijzb9JJ5URdQORsJMJlLc
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>NOSSA!BARBEARIA — Barbearia em Ipiranga</title>, e tags Open Graph:
    og:title = "NOSSA!BARBEARIA — Barbearia em Ipiranga"
    og:description = "5,0 estrelas no Google com 114 avaliações. Ipiranga, São José."
    og:image = "https://nossa-barbearia.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://nossa-barbearia.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da NOSSA!BARBEARIA com letreiro", "Corte degradê feito na NOSSA!BARBEARIA"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: NOSSA!BARBEARIA
- Tipo: Barbearia
- Endereço: R. Otto Júlio Malina - Ipiranga, São José - SC, 88111-500
- Bairro / cidade: Ipiranga / São José - SC
- Telefone: 048991452613
- Link do WhatsApp (usar nos botões): https://wa.me/5548991452613?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (114 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/NOSSA!BARBEARIA/data=!4m7!3m6!1s0x952749bfcd2372db:0xb7940993b0910375!8m2!3d-27.5640099!4d-48.624063!16s%2Fg%2F11nxg69r2g!19sChIJ23Ijzb9JJ5URdQORsJMJlLc
- Instagram: não tem (não mostrar)
- Serviços listados no Google: linkr.bio

### Horários (segunda a domingo)
- segunda-feira: Fechado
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

### AVALIAÇÕES PARA O SITE (21 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Amarildo M. · um mês atrás · ★★★★★
   "Sou cliente frequente da barbearia, e só tenho elogios! Atendimento de qualidade, profissional caprichoso e sempre buscando deixar o cliente satisfeito. É muito bom encontrar um lugar onde você confia no trabalho e sabe que vai sair satisfeito toda vez. Recomendo demais! 👏💈"
2. Gabriel B. · 3 semanas atrás · ★★★★★
   "Atendimento de qualidade, local extremamente confortante e organizado. Com os agendamentos, o atendimento fica super agilizado"
3. Anderson G. · Editado um mês atrás · ★★★★★
   "Muito satisfeito!! Lugar, atendimento e qualidade do serviço.
   Minha indicação total."
4. Vinicius C. · um ano atrás · ★★★★★
   "Depois que eu conheci a Nossa Barbearia nunca mais fui em outra. O atendimento e profissionalismo fizeram e fazem a diferença recomendo muito."
5. Bruno M. · um ano atrás · ★★★★★
   "Alessandro é um excelente profissional! Tem capricho e cuidado em atender bem! Recomendo 100%!!"
6. André M. · um ano atrás · ★★★★★
   "Excelente atendimento,  ambiente limpo,  organizado e climatizado.
   Possui opções de  bebidas geladas para venda."
7. Hossana D. · um ano atrás · ★★★★★
   "Profissional muito atencioso com crianças, meu filho só corta com ele . alem de uma barbearia muito bonita"
8. Victor G. · Editado 9 meses atrás · ★★★★★
   "O cara corta bem, não deixa falhas no cabelo e consegue cortar qualquer tipo de cabelo."
9. Rodrigo S. · Editado um ano atrás · ★★★★★
   "Alex gente boa de mais além de um excelente Profissional de primeira qualidade, atende nao so a mim quantos meus filhos tambem!"
10. Lucas M. · 2 anos atrás · ★★★★★
   "Serviço muito bom, profissional atencioso e bem prestativo, atento ao que o cliente quer, recomendo!"
11. Deyvid C. · 4 anos atrás · ★★★★★
   "Sempre muito bem atendido, percebe-se em cada detalhe o capricho e cuidado!
   
   Excelente profissional!"
12. Jolsimar S. · Editado um ano atrás · ★★★★★
   "Lugar limpo, organizado e o profissional é muito bom, um tratamento muito satisfatório"
13. Ricardo S. · 5 anos atrás · ★★★★★
   "Ótimo atendimento e trabalho!
   Ambiente bacana e limpo, serviço especializado!Meus parabéns!!"
14. Fabio C. · 4 anos atrás · ★★★★★
   "Adorei o serviço e o ambiente!
   Parabéns e continue assim, nota 10 .
   Recomendo e voltarei sempre"
15. Thiago G. · 4 anos atrás · ★★★★★
   "Ótimo serviço, trabalho com excelência
   30 anos cortava com um barbeiro em outro cidade... Agora encontrei um substituto a altura, ficou top"
16. Maycon M. · Editado um ano atrás · ★★★★★
   "Excelente atendimento, local climatizado e com estacionamento,  recomendo para todos! Que querem estar com cabelo e barba alinhado. Show!!"
17. João V. · 2 anos atrás · ★★★★★
   "Recepção de primeira,  qualidade e excelência no serviço e ambiente climatizado. Sou cliente fiel !!!!!"
18. André P. · 5 anos atrás · ★★★★★
   "Corte e barba impecável! Sempre sou muito bem atendido. Local aconchegante, fácil de chegar e com estacionamento grátis na frente. Recomendo!"
19. Felipe S. · 2 anos atrás · ★★★★★
   "Parabéns pelo profissionalismo e dedicação.  Instalações, estacionamento e serviço ótimos. 😊"
20. Ricardo B. · 4 anos atrás · ★★★★★
   "Atendimento de primeira. Ambiente agradável com bebidas disponíveis para compra. Possuí ainda produtos a venda para cabelo e barba. Tudo de qualidade."
21. Aron R. · 4 anos atrás · ★★★★★
   "Boa noite Galera .... Atendimento sensacional... Alexsandro bem atencioso ... corte de cabelo e barba perfeitos ... super recomendo ."
