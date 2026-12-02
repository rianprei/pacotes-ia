# Tarefa: criar o site de 1 página da Barbearia Nino

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Barbearia Nino" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "4,7 no Google · 18 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548996032877?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Deixe ~90px de espaço no fim da página para o botão flutuante não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela ou estiver muito escura/borrada, NÃO use. Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use até 12 da lista "AVALIAÇÕES PARA O SITE", na ordem dada. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre 5 estrelas, a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Barbearia+Nino/data=!4m7!3m6!1s0x95274db98a31292d:0x12d8aec60374d7b8!8m2!3d-27.4956187!4d-48.6542856!16s%2Fg%2F11q2yh_pbj!19sChIJLSkxirlNJ5URuNd0A8au2BI
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Barbearia Nino — Barbearia em Centro</title>, e tags Open Graph:
    og:title = "Barbearia Nino — Barbearia em Centro"
    og:description = "4,7 estrelas no Google com 18 avaliações. Centro, Biguaçu."
    og:image = "https://barbearia-nino.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://barbearia-nino.pages.dev/"
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes do sistema ou Google Fonts (no máximo 2). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo nas fotos ("Foto de Barbearia Nino"), contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Barbearia Nino
- Tipo: Barbearia
- Endereço: R. Avanir Maria Freiberger, 123 - Centro, Biguaçu - SC, 88160-000
- Bairro / cidade: Centro / Biguaçu - SC
- Telefone: 048996032877
- Link do WhatsApp (usar nos botões): https://wa.me/5548996032877?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 4,7 (18 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Barbearia+Nino/data=!4m7!3m6!1s0x95274db98a31292d:0x12d8aec60374d7b8!8m2!3d-27.4956187!4d-48.6542856!16s%2Fg%2F11q2yh_pbj!19sChIJLSkxirlNJ5URuNd0A8au2BI
- Instagram: não tem (não mostrar)
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: 07:30–11:30, 13:00–18:30
- terça-feira: 07:30–11:30, 13:00–18:30
- quarta-feira: 07:30–11:30, 13:00–18:30
- quinta-feira: 07:30–11:30, 13:00–18:30
- sexta-feira: 07:30–11:30, 13:00–18:30
- sábado: 07:00–11:30
- domingo: Fechado

### Fotos enviadas (pasta fotos/) — 0 fotos postadas pelo próprio estabelecimento
- nenhuma (usar topo sem foto)

### AVALIAÇÕES PARA O SITE (4 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. William S. · um ano atrás · ★★★★★
   "Muito top, profissionais experientes e excelentes, preço justo e indico e recomendo a todos"
2. Reginaldo C. · um ano atrás · ★★★★★
   "Profissionais excelentes e competentes. Sempre acertam no que o cliente quer, além do preço justo! Indico de olhos fechados!"
3. Sergio S. · um ano atrás · ★★★★★
   "Primeiramente, ótimos profissionais. não deixaram para onde foram, descobri no Google porém faltou o contato."
4. Thiago G. · um ano atrás · ★★★★★
   "Com certeza a melhor de Biguaçu. Ótimo atendimento, ótima localização e profissionais com maestria no trabalho. Super indico."
