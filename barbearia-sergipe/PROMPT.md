# Tarefa: criar o site de 1 página da Barbearia Sergipe

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Barbearia Sergipe" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "4,9 no Google · 95 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548991265619?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (95) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Barbearia+Sergipe/data=!4m7!3m6!1s0x95274d1f419be81d:0x17a7dc677ab280d2!8m2!3d-27.5083899!4d-48.6516349!16s%2Fg%2F11j2kcnn4x!19sChIJHeibQR9NJ5UR0oCyemfcpxc
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Barbearia Sergipe — Barbearia em Rio Caveiras</title>, e tags Open Graph:
    og:title = "Barbearia Sergipe — Barbearia em Rio Caveiras"
    og:description = "4,9 estrelas no Google com 95 avaliações. Rio Caveiras, Biguaçu."
    og:image = "https://barbearia-sergipe.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://barbearia-sergipe.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Barbearia Sergipe com letreiro", "Corte degradê feito na Barbearia Sergipe"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Barbearia Sergipe
- Tipo: Barbearia
- Endereço: R. Gov. Pedro Ivo Campos, 262 - Rio Caveiras, Biguaçu - SC, 88161-708
- Bairro / cidade: Rio Caveiras / Biguaçu - SC
- Telefone: 048991265619
- Link do WhatsApp (usar nos botões): https://wa.me/5548991265619?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 4,9 (95 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Barbearia+Sergipe/data=!4m7!3m6!1s0x95274d1f419be81d:0x17a7dc677ab280d2!8m2!3d-27.5083899!4d-48.6516349!16s%2Fg%2F11j2kcnn4x!19sChIJHeibQR9NJ5UR0oCyemfcpxc
- Instagram: não tem (não mostrar)
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: 14:00–19:00
- terça-feira: Fechado
- quarta-feira: 09:00–19:00
- quinta-feira: 09:00–19:00
- sexta-feira: 08:00–19:00
- sábado: 08:00–14:00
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

### AVALIAÇÕES PARA O SITE (9 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. GG M. · um mês atrás · ★★★★★
   "Muito ótimo, barbeiro muito legal gente boa generoso humildade total , barbearia top corto aqui a 5 anos e não traio ele por nada"
2. D'Mello I. · 2 anos atrás · ★★★★★
   "Local familiar com excelentes profissionais, temos uma parceria de mais de 5 anos, a Imobiliária D'Mello tem orgulho em tê-los como nossos clientes e amigos."
3. Renata B. · 3 anos atrás · ★★★★★
   "Maravilhosamente Incrível, Atendimento personalizado, Profissional educado, capacitado, inteligente e cuidadoso, ambiente aconchegante, discreto, caprichado, limpo, organizado, estrutura condizente com as sua estrutura exuberante, qualidade no corte com profissional capacitado e experiente em realizar o pedido do cliente. Indicação estupenda super indico."
4. Juliano B. · 4 anos atrás · ★★★★★
   "Lugar muito bem organizado, atendimento de qualidade !!
   Ainda não cortei meu cabelo com ele, mas apenas pelo atendimento que tive, vou retornar com certeza !! ✌🏼"
5. Juliana A. · 2 anos atrás · ★★★★★
   "Pessoas maravilhosas, atendimento impecável e local aconchegante. Super recomendo o homem sai mais bonito de lá"
6. Carlos P. · 6 anos atrás · ★★★★★
   "Atendimento nota 1000 , profissional excelente e muito exigente com os mínimos detalhes."
7. Jorge J. · 6 anos atrás · ★★★★★
   "Sergipe, uma pessoa maravilhosa. Profissional sem igual.
   Logo estarei de volta e recomendo seu trabalho."
8. Wellida A. · 2 anos atrás · ★★★★★
   "Atendimento exemplar. Muito profissionalismo, agilidade e comprometimento com o trabalho"
9. Jeison P. · 4 anos atrás · ★★★★★
   "A melhor barbearia de Biguaçu , atendimento diferenciado , ambiente show , ótimo preço !!"
