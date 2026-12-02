# Tarefa: criar o site de 1 página da Mozelle Beleza e Estética

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha salão, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Mozelle Beleza e Estética" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "4,9 no Google · 67 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548996129710?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (67) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Mozelle+Beleza+e+Est%C3%A9tica/data=!4m7!3m6!1s0x952749904b4ba2df:0x8bfa864e7122c490!8m2!3d-27.593357!4d-48.6127606!16s%2Fg%2F11g4kpn9zt!19sChIJ36JLS5BJJ5URkMQicU6G-os
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Mozelle Beleza e Estética — Salão de beleza em Kobrasol</title>, e tags Open Graph:
    og:title = "Mozelle Beleza e Estética — Salão de beleza em Kobrasol"
    og:description = "4,9 estrelas no Google com 67 avaliações. Kobrasol, São José."
    og:image = "https://mozelle-beleza-e-estetica.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://mozelle-beleza-e-estetica.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de salão de beleza: fundo claro (off-white/creme), detalhes em rosé/nude ou dourado suave, tipografia elegante com serifa nos títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Agende seu horário direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Mozelle Beleza e Estética com letreiro", "Corte degradê feito na Mozelle Beleza e Estética"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Mozelle Beleza e Estética
- Tipo: Salão de beleza
- Endereço: R. Adhemar da Silva, 917 - Kobrasol, São José - SC, 88101-091
- Bairro / cidade: Kobrasol / São José - SC
- Telefone: 048996129710
- Link do WhatsApp (usar nos botões): https://wa.me/5548996129710?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 4,9 (67 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Mozelle+Beleza+e+Est%C3%A9tica/data=!4m7!3m6!1s0x952749904b4ba2df:0x8bfa864e7122c490!8m2!3d-27.593357!4d-48.6127606!16s%2Fg%2F11g4kpn9zt!19sChIJ36JLS5BJJ5URkMQicU6G-os
- Instagram: https://www.instagram.com/mozelle.belezaeestetica
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: Fechado
- terça-feira: 09:00–19:00
- quarta-feira: 09:00–19:00
- quinta-feira: 09:00–20:00
- sexta-feira: 09:00–19:00
- sábado: 08:00–16:00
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

### AVALIAÇÕES PARA O SITE (18 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Mikaella S. · 2 meses atrás · ★★★★★
   "Sempre uma experiência incrível ser atendida no Mozelle. A Adri arrasa nos cortes de cabelo e sou sempre recebida com muito carinho, café e bolinho. Sou cliente fiel e recomendo a todos!"
2. Leticia B. · 2 anos atrás · ★★★★★
   "Sem dúvida, é um local de confiança que eleva sua autoestima. A Paola me atendeu com toda a atenção e superou minhas expectativas, entregando exatamente o que eu desejava, e até melhor! Com certeza, ganhou uma cliente fiel. Recomendo muito!"
3. Sissa F. · 4 anos atrás · ★★★★★
   "Profissionais competentes, ambiente super acolhedor e organizado. Eu adoro este lugar!! Indico "de olhos fechados"!!"
4. Claudete O. · um ano atrás · ★★★★★
   "Não é só um salão, é uma terapia! Profissionais que cuidam com carinho e deixam a gente linda. Recomendo muito ❤️👌"
5. Josie L. · 2 anos atrás · ★★★★★
   "Sempre é maravilhoso, ambiente agradabilíssimo, as meninas são ótimas profissionais, me sinto muito bem!
   
   Super indico!!"
6. Wanessa S. · 3 anos atrás · ★★★★★
   "Atendimento impecável com profissionais incríveis!
   Além de um trabalho perfeito o ambiente é lindo e as pessoas são incríveis!
   Recomendo de olhos fechados!"
7. Nathália K. · 2 anos atrás · ★★★★★
   "Salão impecável! Atendimento de qualidade do início ao fim. Não faço minhas mechas com mais ninguém a não ser com a Adri! Maravilhosa!!!"
8. Sanni C. · 7 anos atrás · ★★★★★
   "Ambiente lindo, moderno... Ótimo atendimento... Não tem apenas estética corporal, mas também facial, colocação de cílios fio a fio, botox, foto depilação, Cabeleireiro, Manicure, maquiadora, Spar... Equipamentos novos e modernos, excelentes profissionais e ótimos valores!"
9. Priscila F. · 4 anos atrás · ★★★★★
   "Ambiente maravilhoso e completo, com vários serviços em um mesmo lugar e todas as profissionais competentíssimas e atenciosas.
   Super recomendo."
10. Viviana B. · 6 anos atrás · ★★★★★
   "Sem duvida o melhor. Atendimento cheio de carinho e amor, e as meninas são um arraso, tratando todos os clientes sempre com muita dedicação e respeito."
11. Rose R. · 4 anos atrás · ★★★★★
   "Atendimento muito bom, serviços de manicure top. Recomendo!
   Há outros serviços no salão como maquiagem, penteados, cuidados com a pele etc."
12. Amabia B. · 3 anos atrás · ★★★★★
   "Atendimento excelente. Cabelos, unhas e cílios. Sempre faço e recomendo sempre o atendimento dessas maravilhosas. 😍😍"
13. Bruna R. · 4 anos atrás · ★★★★★
   "Espaço maravilhoso e com as melhores profissionais. Super indicio os serviços da Luani, resultados incríveis. Atendimento personalizado."
14. Rebecca S. · Editado 7 anos atrás · ★★★★★
   "Amo esse espaço, me sinto bem e super recomendo o trabalho de todas as profissionais!"
15. Maguiana F. · 6 anos atrás · ★★★★★
   "Lugar maravilhoso! Ambiente limpo e lindo. Adorei o atendimento e as profissionais que me atenderam. Super recomendo!"
16. Mirian D. · 4 anos atrás · ★★★★★
   "Inaya é uma profissional sensacional! É cuidadosa, tem muito conhecimento do que faz! Tenho total confiança no trabalho dela!"
17. Flávia S. · 8 anos atrás · ★★★★★
   "Muito bom! Ótimo atendimento e serviço! As meninas são mto simpáticas e competentes"
18. Camila S. · 2 anos atrás · ★★★★★
   "Profissionais excelentes, produtos de qualidade e muito cuidado com as clientes! 10/10!"
