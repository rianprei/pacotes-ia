# Tarefa: criar o site de 1 página da Silva's Barber Shop

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Silva's Barber Shop" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 46 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548998544131?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Deixe ~90px de espaço no fim da página para o botão flutuante não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela ou estiver muito escura/borrada, NÃO use. Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use até 12 da lista "AVALIAÇÕES PARA O SITE", na ordem dada. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre 5 estrelas, a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Silva%27s+Barber+Shop/data=!4m7!3m6!1s0x95274963c7e3e359:0x8c74eb2e9a55d46!8m2!3d-27.5324982!4d-48.6384162!16s%2Fg%2F11rj542dsk!19sChIJWePjx2NJJ5URRl2l6bJOxwg
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Silva's Barber Shop — Barbearia em Bom Viver</title>, e tags Open Graph:
    og:title = "Silva's Barber Shop — Barbearia em Bom Viver"
    og:description = "5,0 estrelas no Google com 46 avaliações. Bom Viver, Biguaçu."
    og:image = "https://silva-s-barber-shop.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://silva-s-barber-shop.pages.dev/"
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes do sistema ou Google Fonts (no máximo 2). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo nas fotos ("Foto de Silva's Barber Shop"), contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Silva's Barber Shop
- Tipo: Barbearia
- Endereço: R. João Luiz Duarte, 938 - Bom Viver, Biguaçu - SC, 88160-640 - Bom Viver, Biguaçu - SC, 88160-640
- Bairro / cidade: Bom Viver / Biguaçu - SC
- Telefone: 048998544131
- Link do WhatsApp (usar nos botões): https://wa.me/5548998544131?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (46 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Silva%27s+Barber+Shop/data=!4m7!3m6!1s0x95274963c7e3e359:0x8c74eb2e9a55d46!8m2!3d-27.5324982!4d-48.6384162!16s%2Fg%2F11rj542dsk!19sChIJWePjx2NJJ5URRl2l6bJOxwg
- Instagram: https://www.instagram.com/silvas.barber.shopp?igsh=MTBra3RkazRjaG1ldw==
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: Fechado
- terça-feira: 09:00–20:00
- quarta-feira: 09:00–20:00
- quinta-feira: 09:00–20:00
- sexta-feira: 09:00–20:00
- sábado: 09:00–20:00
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

### AVALIAÇÕES PARA O SITE (8 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. José F. · 2 meses atrás · ★★★★★
   "Fui a primeira vez hoje e já vi que é diferente, muito bom o corte, bons equipamentos, bons produtos, top."
2. Kalitha S. · um mês atrás · ★★★★★
   "Ambiente muito aconchegante e climatizado, profissional muito atencioso e muito bom mesmo! Indico pra todos vir conhecer"
3. Pedro A. · 9 meses atrás · ★★★★★
   "Serviço excelente e cortes de cabelo modernos e estilosos. Nota 100 de 100.Fiquei muito satisfeito, venham conferir vocês mesmos."
4. Michel S. · um ano atrás · ★★★★★
   "Ambiente bem planejado e um excelente profissional capaz de entregar o serviço que lhe foi padido . Barbearia bem localizada e com muito atrativo . Super recomendo . Parabéns e sucesso"
5. Wilson P. · um ano atrás · ★★★★★
   "Primeiramente pra mim não tem barbearia melhor do que silvas  Barber shop eo atendimento é sem palavras parabéns pelo seu trabalho"
6. Dom C. · um ano atrás · ★★★★★
   "Barbearia 💈
   Melhor da régiao
   Tratamento especial conforto e qualidade no corte com preço Bom de mais, pode chega que índico.
   
   Tropa do cachorro louco.🐶🐾"
7. Jeferson S. · um ano atrás · ★★★★★
   "É o melhor corte que você vai encontrar na região. Eu atravesso a cidade pra cortar cabelo lá."
8. Caroline F. · um ano atrás · ★★★★★
   "Excelente atendimento, excelente profissional, barbearia com fácil localização e estacionamento."
