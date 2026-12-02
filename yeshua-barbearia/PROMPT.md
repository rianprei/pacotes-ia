# Tarefa: criar o site de 1 página da YESHUA BARBEARIA

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "YESHUA BARBEARIA" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "4,9 no Google · 112 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548996175261?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (112) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/YESHUA+BARBEARIA/data=!4m7!3m6!1s0x95274deaa02be201:0xf25d58bb40aa9539!8m2!3d-27.5204589!4d-48.6510245!16s%2Fg%2F11jg627llh!19sChIJAeIroOpNJ5UROZWqQLtYXfI
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>YESHUA BARBEARIA — Barbearia em Fundos</title>, e tags Open Graph:
    og:title = "YESHUA BARBEARIA — Barbearia em Fundos"
    og:description = "4,9 estrelas no Google com 112 avaliações. Fundos, Biguaçu."
    og:image = "https://yeshua-barbearia.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://yeshua-barbearia.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da YESHUA BARBEARIA com letreiro", "Corte degradê feito na YESHUA BARBEARIA"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: YESHUA BARBEARIA
- Tipo: Barbearia
- Endereço: R. Maria Luiza de Simas, 80 - Fundos, Biguaçu - SC, 88161-530
- Bairro / cidade: Fundos / Biguaçu - SC
- Telefone: 048996175261
- Link do WhatsApp (usar nos botões): https://wa.me/5548996175261?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 4,9 (112 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/YESHUA+BARBEARIA/data=!4m7!3m6!1s0x95274deaa02be201:0xf25d58bb40aa9539!8m2!3d-27.5204589!4d-48.6510245!16s%2Fg%2F11jg627llh!19sChIJAeIroOpNJ5UROZWqQLtYXfI
- Instagram: https://instagram.com/yeshuabarbersc?igshid=91j0oh6gbnaa
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: 08:30–20:00
- terça-feira: 08:00–19:30
- quarta-feira: 08:00–19:30
- quinta-feira: 08:00–19:30
- sexta-feira: 08:00–19:30
- sábado: 08:00–17:00
- domingo: Fechado

### Fotos enviadas (pasta fotos/) — 0 fotos postadas pelo próprio estabelecimento
- nenhuma (usar topo sem foto)

### AVALIAÇÕES PARA O SITE (11 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Michel P. · 8 meses atrás · ★★★★★
   "Jaison é top, sem falar que atende com excelência crianças e ate mesmo autistas.
   Um dos melhores barbeiros da região!"
2. Matheus · 9 meses atrás · ★★★★★
   "Barbeiro muito atencioso,o corte ficou do jeito que eu queria, excelente ambiente, nada a reclamar, perfeito"
3. Jayne M. · 3 anos atrás · ★★★★★
   "Muito bom! Procurei muitos lugares para fazer minha sobrancelha e cortar meu cabelo, ele super atencioso fez isso pra mim. (Mesmo eu sendo mulher) recomendo a todos 👆🏻"
4. Samara L. · 2 anos atrás · ★★★★★
   "Atendimento excelente , foi único que acertou corte do meu filho , super atencioso e profissional com preço muito bom🤌🏼"
5. Juan V. · 3 anos atrás · ★★★★★
   "Trabalho perfeito rápido e eficiente excelente barbearia para fazer desenhos no cabelo e td tipo de coisa atualmente meu barbeiro oficial 🤌🏻"
6. Bruno S. · Editado 2 anos atrás · ★★★★★
   "Um dos melhores barbeiros da região. Cara show, nota dez para o profissionalismo e capricho"
7. Tainara L. · 6 anos atrás · ★★★★★
   "Ótimo trabalho, um excelente profissional, gosto bastante, sem contar os valores que são super em conta, corre lá pra conferir, não vai se arrepender!"
8. Joabe C. · 3 anos atrás · ★★★★★
   "Atendimento especializado e bem atencioso, tanto com crianças quanto adultos , ambiente climatizado e bem receptivo."
9. Keyla A. · 5 anos atrás · ★★★★★
   "Excelente atendimento, ambiente limpo e organizado e o principal cortes de cabelo de primeira qualidade!!"
10. Jhef B. · 4 anos atrás · ★★★★★
   "Otimo lugar
   Onde fui mto bem recebido
   E onde senti a presença de Deus
   Gratidão 🙏🙏🙏"
11. Vitor A. · 5 anos atrás · ★★★★★
   "Serviço de qualidade, barbeiro profissional
   e extremamente detalhista, recomendo!"
