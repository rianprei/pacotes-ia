# Tarefa: criar o site de 1 página da Fascínio Studio | Cabelo, Unhas e Cílios em Areias São José

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha salão, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Fascínio Studio | Cabelo, Unhas e Cílios em Areias São José" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 31 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548991684180?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (31) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Fasc%C3%ADnio+Studio+%7C+Cabelo,+Unhas+e+C%C3%ADlios+em+Areias+S%C3%A3o+Jos%C3%A9/data=!4m7!3m6!1s0x952749b1bd080b83:0x9f506735931f5072!8m2!3d-27.5576676!4d-48.6261116!16s%2Fg%2F11s4s23gnb!19sChIJgwsIvbFJJ5URclAfkzVnUJ8
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Fascínio Studio | Cabelo, Unhas e Cílios em Areias São José — Salão de beleza em Areias</title>, e tags Open Graph:
    og:title = "Fascínio Studio | Cabelo, Unhas e Cílios em Areias São José — Salão de beleza em Areias"
    og:description = "5,0 estrelas no Google com 31 avaliações. Areias, São José."
    og:image = "https://fascinio-studio-cabelo-unhas-e-cilios-em.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://fascinio-studio-cabelo-unhas-e-cilios-em.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de salão de beleza: fundo claro (off-white/creme), detalhes em rosé/nude ou dourado suave, tipografia elegante com serifa nos títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Agende seu horário direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Fascínio Studio | Cabelo, Unhas e Cílios em Areias São José com letreiro", "Corte degradê feito na Fascínio Studio | Cabelo, Unhas e Cílios em Areias São José"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Fascínio Studio | Cabelo, Unhas e Cílios em Areias São José
- Tipo: Salão de beleza
- Endereço: R. São Pedro, 1143 - Areias, São José - SC, 88113-250
- Bairro / cidade: Areias / São José - SC
- Telefone: 048991684180
- Link do WhatsApp (usar nos botões): https://wa.me/5548991684180?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (31 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Fasc%C3%ADnio+Studio+%7C+Cabelo,+Unhas+e+C%C3%ADlios+em+Areias+S%C3%A3o+Jos%C3%A9/data=!4m7!3m6!1s0x952749b1bd080b83:0x9f506735931f5072!8m2!3d-27.5576676!4d-48.6261116!16s%2Fg%2F11s4s23gnb!19sChIJgwsIvbFJJ5URclAfkzVnUJ8
- Instagram: https://www.instagram.com/studiofascinio/
- Serviços listados no Google: wa.me

### Horários (segunda a domingo)
- segunda-feira: Fechado
- terça-feira: 08:00–20:00
- quarta-feira: 08:00–20:00
- quinta-feira: 08:00–20:00
- sexta-feira: 08:00–20:00
- sábado: 08:00–13:00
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

### AVALIAÇÕES PARA O SITE (11 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Giselle S. · 4 meses atrás · ★★★★★
   "Melhor unha da cidade todas do studio fazem muito bem e melhor massagem com a Isa , ambiente gostoso me sinto extremamente acolhida por elas!!!!! Super indico🤍"
2. Fernanda H. · 5 meses atrás · ★★★★★
   "Salão maravilhoso! a Kel , nail design é incrível , excelente profissional ! suas unhas ficaram lindas e impecáveis ! recomendo!! ❤️❤️"
3. Lilian S. · 9 meses atrás · ★★★★★
   "O atendimento das meninas é maravilhoso, são muito profissionais e atenciosas em todos os detalhes. O ambiente é organizado, limpo e acolhedor. Adoro a playlist delas hehehe.
   
   O serviço de unhas é executado com excelência, usam produtos de qualidade, com cuidado, capricho e ótimo acabamento.
   
   Super recomendo."
4. Sarah A. · 10 meses atrás · ★★★★★
   "Amo o trabalho das meninas, estou uns 4 anos com elas, faço unhas e cabelos. Profissionais excelentes, respondem rápido as mensagens, sempre pontuais, ambiente agradável. Indico muito ❤️"
5. Cristine B. · 10 meses atrás · ★★★★★
   "Amo o atendimento de todas as profissionais, sou cliente ha anos. A Jana cuida dos meus cabelos com muito carinho e profissionalismo, faço botox, corte, mechas, sempre muito satisfeita!"
6. Taise S. · 10 meses atrás · ★★★★★
   "Atendimento das meninas é maravilhoso e super recomendo. 🤍
   
   E salão completo e atende a todos que procura profissionais boas que faz o seu serviço com amor."
7. Ana C. · 10 meses atrás · ★★★★★
   "Adoro esse espaço da Beleza, sou cliente a 1 ano e só tenho a agradecer pelo carinho e comprometimento de sempre."
8. Loreta M. · 8 meses atrás · ★★★★★
   "São maravilhosas! Unha perfeita! Amo o trabalho da Raquel! Melhor pedicure! Perfeita!!"
9. Gabriela M. · 10 meses atrás · ★★★★★
   "Gosto muito do atendimento, comprometimento e profissionalismo da Isa. As massagens são ótimas, recomendo."
10. Schaiane L. · 4 anos atrás · ★★★★★
   "Estive no Studio para fazer as unhas e colocar cílios e eu simplesmente amei. A Fran e a Jana arrasam.
   A Fran além de muito atenciosa, é super rápida na aplicação e entrega um trabalho impecável.
   Super recomendo."
11. Diana T. · 3 anos atrás · ★★★★★
   "Super recomendo! As meninas são ótimas profissionais, e o serviço de muita qualidade e os preços super acessíveis!"
