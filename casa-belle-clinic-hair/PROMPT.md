# Tarefa: criar o site de 1 página da Casa Belle Clinic&Hair

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha salão, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Casa Belle Clinic&Hair" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 30 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548996908640?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (30) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Casa+Belle+Clinic%26Hair/data=!4m7!3m6!1s0x952749c78f8d2811:0x9904f9d44af5d427!8m2!3d-27.560253!4d-48.6297249!16s%2Fg%2F11x_5h2k74!19sChIJESiNj8dJJ5URJ9T1StT5BJk
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Casa Belle Clinic&Hair — Salão de beleza em Areias</title>, e tags Open Graph:
    og:title = "Casa Belle Clinic&Hair — Salão de beleza em Areias"
    og:description = "5,0 estrelas no Google com 30 avaliações. Areias, São José."
    og:image = "https://casa-belle-clinic-hair.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://casa-belle-clinic-hair.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de salão de beleza: fundo claro (off-white/creme), detalhes em rosé/nude ou dourado suave, tipografia elegante com serifa nos títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Agende seu horário direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Casa Belle Clinic&Hair com letreiro", "Corte degradê feito na Casa Belle Clinic&Hair"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Casa Belle Clinic&Hair
- Tipo: Salão de beleza
- Endereço: R. Fagundes Varela, 1315 - Areias, São José - SC, 88113-800
- Bairro / cidade: Areias / São José - SC
- Telefone: 048996908640
- Link do WhatsApp (usar nos botões): https://wa.me/5548996908640?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (30 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Casa+Belle+Clinic%26Hair/data=!4m7!3m6!1s0x952749c78f8d2811:0x9904f9d44af5d427!8m2!3d-27.560253!4d-48.6297249!16s%2Fg%2F11x_5h2k74!19sChIJESiNj8dJJ5URJ9T1StT5BJk
- Instagram: não tem (não mostrar)
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: 09:00–19:00
- terça-feira: 09:00–19:00
- quarta-feira: 09:00–19:00
- quinta-feira: 09:00–19:00
- sexta-feira: 09:00–19:00
- sábado: 09:00–16:00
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

### AVALIAÇÕES PARA O SITE (15 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Alzira M. · 5 meses atrás · ★★★★★
   "Nota mil,amei o corte  a unha ,a recepção, nao tem como nao voltar .Bianca fez minha unha uma perfeição, a Rosangela muito especial passou muita segurança e profissionalismo  parabéns  muito top ..
   
   Agradecida aumentou minha auto estima"
2. Milena A. · 5 meses atrás · ★★★★★
   "Atendimento espetacular. Fiz mão e pé tradicional e ficaram simplesmente lindas🤩"
3. Luanda K. · 5 meses atrás · ★★★★★
   "Excelente atendimento, equipe competente e atenciosas 😍 fui uma vez e amei..super indico"
4. Marlene F. · 10 meses atrás · ★★★★★
   ""Adoro demais o atendimento, a equipe é super simpática e talentosa. Meu cabelo, unhas e sombrancelha ficam lindos e a experiência é  muito relaxante. Com certeza voltarei e indicarei para todas as minhas amigas! 💇‍♀️💁‍♀️👏""
5. Maíra P. · 7 meses atrás · ★★★★★
   "Fiz a maquiagem com a Jana e adorei, ficou ótima. Meu marido comentou: até que enfim encontrou uma profissional que valorizou seu rosto! Com esse feedback, Jana está de parabéns!
   Muito obrigada"
6. Elisangela E. · 9 meses atrás · ★★★★★
   "Lugar maravilhoso, com atendimento excelente, todas as meninas são super queridas. Super indico 😉"
7. Denise K. · 9 meses atrás · ★★★★★
   "Gostei muito do atendimento e do espaço. Especialmente a Janaína que faz a minha sobrancelha que é maravilhosa!"
8. Elisabeth P. · 7 meses atrás · ★★★★★
   "Adoro o ambiente, o atendimento, sempre muito cordiais e atenciosas.E o café??? Nunca falta 😋🥰"
9. Jane A. · 8 meses atrás · ★★★★★
   "Espaço maravilhoso, amplo e aconchegante.
   Ótimos profissionais.
   Atendimento maravilhoso.
   Adorei o corte e as mechas que fiz com a Rosângela."
10. Ana C. · 8 meses atrás · ★★★★★
   "Ambiente extremamente agradável, e as funcionárias são incríveis e atenciosas🥰 super recomendo!"
11. Isabel P. · 9 meses atrás · ★★★★★
   "Atendimento excelente, ambiente tranquilo, meninas maravilhosas, sem contar a recepcionista"
12. Rita S. · um ano atrás · ★★★★★
   "Lugar maravilhoso ,super recomendo atendimento ótimo como sempre 👏👏
   Estão de parabéns meninas sucesso e mais sucesso ."
13. Magda B. · 10 meses atrás · ★★★★★
   "Um excelente atendimento, pontual. Salão muito bem organizado. Otima experiência!"
14. Fr•liza. J. · um ano atrás · ★★★★★
   "Boa tarde !!
   Casa belle é um lugar onde você se sente confortável, um ambiente maravilhoso , recepção atendimento top ..
   sem contar que tudo lá é lindo aconchegante, e as Profissionais, são excelentes, é incrível..
   não deixe de visita A Casa Belle você lá vai senti algo que nunca sentiu , onde você chega com os cabelos e unhas feios kkkkkkk e sai de lá lindaaaaaaa perfeita ♥️🙏🏻"
15. Amanda O. · um ano atrás · ★★★★★
   "O novo espaço está maravilhoso! Aconchegante e com atendimento excelente, impecável! As meninas arrasam, como sempre!"
