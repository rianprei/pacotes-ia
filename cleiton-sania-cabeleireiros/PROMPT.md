# Tarefa: criar o site de 1 página da Cleiton & Sania CABELEIREIROS

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha salão, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Cleiton & Sania CABELEIREIROS" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 74 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548991225002?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (74) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Cleiton+%26+Sania+CABELEIREIROS/data=!4m7!3m6!1s0x95274994dc2b1b1b:0x6ff712f951f31f9d!8m2!3d-27.5769398!4d-48.6216589!16s%2Fg%2F11vt7gpkjp!19sChIJGxsr3JRJJ5URnR_zUfkS928
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Cleiton & Sania CABELEIREIROS — Salão de beleza em Bela Vista</title>, e tags Open Graph:
    og:title = "Cleiton & Sania CABELEIREIROS — Salão de beleza em Bela Vista"
    og:description = "5,0 estrelas no Google com 74 avaliações. Bela Vista, São José."
    og:image = "https://cleiton-sania-cabeleireiros.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://cleiton-sania-cabeleireiros.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de salão de beleza: fundo claro (off-white/creme), detalhes em rosé/nude ou dourado suave, tipografia elegante com serifa nos títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Agende seu horário direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Cleiton & Sania CABELEIREIROS com letreiro", "Corte degradê feito na Cleiton & Sania CABELEIREIROS"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Cleiton & Sania CABELEIREIROS
- Tipo: Salão de beleza
- Endereço: R. José Antônio Tomás, 128 - Bela Vista, São José - SC, 88110-470
- Bairro / cidade: Bela Vista / São José - SC
- Telefone: 048991225002
- Link do WhatsApp (usar nos botões): https://wa.me/5548991225002?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (74 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Cleiton+%26+Sania+CABELEIREIROS/data=!4m7!3m6!1s0x95274994dc2b1b1b:0x6ff712f951f31f9d!8m2!3d-27.5769398!4d-48.6216589!16s%2Fg%2F11vt7gpkjp!19sChIJGxsr3JRJJ5URnR_zUfkS928
- Instagram: não tem (não mostrar)
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: 09:00–13:00
- terça-feira: 09:00–17:00
- quarta-feira: 09:00–17:00
- quinta-feira: 09:00–17:00
- sexta-feira: 09:00–21:00
- sábado: 09:00–16:00
- domingo: Fechado

### Fotos enviadas (pasta fotos/) — 8 fotos postadas pelo próprio estabelecimento
- fotos/01.jpg
- fotos/02.jpg
- fotos/03.jpg
- fotos/04.jpg
- fotos/05.jpg
- fotos/06.jpg
- fotos/07.jpg
- fotos/08.jpg

### AVALIAÇÕES PARA O SITE (24 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Schirley L. · 8 meses atrás · ★★★★★
   "Os melhores profissionais que poderiam ter encontrado!
   Os melhores amigos que a vida me deu🙌🏻🙌🏻
   No salão você encontra tudo que você precisa naquele momento!
   O trabalho é excelente a qualidade é sempre garantida!
   Quem não conhece ainda não perca mais tempo corre lá
   Sou cliente fiel 🥰🥰🥰🥰"
2. Mariangela V. · 8 meses atrás · ★★★★★
   "Maravilhosa! Sânia é  uma  muito profissional e atenciosa com os clientes. Que Deus sempre abençoe esse salão. 😘"
3. Ederson M. · 8 meses atrás · ★★★★★
   "Profissionais altamente qualificados. Preço justo e atendimento excelente. Recomendo!"
4. Camilla A. · 8 meses atrás · ★★★★★
   "Simplesmente apaixonada pelo resultado!😍
   O famoso 'resultado de salão' que a gente ama! 💖""
5. Paula R. · Editado 8 meses atrás · ★★★★★
   "Confiar os cuidados dos cabelos nas mãos de alguém exige muito critério e é por isso que só confio na Sania e Cleiton. Um casal que tem experiência no assunto e entrega um serviço de excelência! O atendimento é nota 10 e os valores dos procedimentos são justos."
6. Silvia R. · 8 meses atrás · ★★★★★
   "Amo esse salão. Atendimento maravilhoso...são muitos atenciosos,simpáticos,sem contar os produtos muito bons que eles oferecem no salão. Produtos de boa qualidade.🥰"
7. Eladia B. · 7 meses atrás · ★★★★★
   "A melhor design de sobrancelha e cabeleira, sou cliente há anos, não troco por nada, e o atendendo nem se fala, maravilhoso 😍"
8. Yordania M. · 8 meses atrás · ★★★★★
   "As pessoas adoram! Se você procura um lugar para cuidar da sua beleza e da sua família, este é o lugar certo. Recomendo cem por cento. Você sairá de lá linda e sem estresse."
9. Alessandra · 11 meses atrás · ★★★★★
   "Excelente trabalho e atendimento,progressiva dão um show e cortes e a variedades de serviços e fora que dou boas risadas cm eles...🫶👏🥰"
10. Eliandra C. · Editado um ano atrás · ★★★★★
   "Excelentes profissionais, produtos ótimos e resultados fantásticos.
   Atendimento maravilhoso 🥰
   Venha conhecer e se tornar mais um cliente feliz... 😍"
11. Jucara R. · 8 meses atrás · ★★★★★
   "Local acolhedor, sou cliente desde o salão abriu.
   só venham e se surpreendam com o resultado"
12. Emilly C. · um ano atrás · ★★★★★
   "Melhor lugar pra cuidar da nossa beleza,
   Amooo sou bem atendida e sempre saiu mais que satisfeita 😍super indico ❤️❤️"
13. Eunice A. · um ano atrás · ★★★★★
   "Maravilhosa, excelente atendimento, pessoas de corações bons, um caráter excepcional, me sinto muito bem neste lugar, amo vcs um abraço"
14. GISLÄINE F. · um ano atrás · ★★★★★
   "Um lugar que cuida de nossa auto estima onde nos sentimos acolhidas . Atendimento com profissionais altamente qualificados e a manicure excelente. Super indico ."
15. Josilene V. · um ano atrás · ★★★★★
   "Minha experiência foi perfeita, atendimento e tratamento com excelência. Fiz uma progressiva e um corte que ficou perfeito. Parabéns aos cabeleireiros"
16. Nete C. · Editado 8 meses atrás · ★★★★★
   "Ótimos profissionais,atenciosos receptivos e muito competentes no que se propõe a fazer!!"
17. Jessica C. · um ano atrás · ★★★★★
   "Os melhores cabeleireiros da cidade, já sou cliente há anos, não troco por nada !"
18. Marlea L. · um ano atrás · ★★★★★
   "Salão Maravilhoso, atendimento perfeito, recomendo o estabelecimento,pois você sairá sempre satisfeito."
19. Cris M. · um ano atrás · ★★★★★
   "O atendimento é excepcional da Sania e o Cleyton, são profissionais que com toda certeza entregam um trabalho com excelência"
20. Kadyne K. · um ano atrás · ★★★★★
   "Me surpreendeu profissionais maravilhosos deixaram meu cabelo lindo super recomendo 👌"
21. Maria H. · um ano atrás · ★★★★★
   "Melhor salão de São José, atendimento e procedimentos perfeitos pelos proficionais Cleitos e Sania"
22. Veridiana R. · um ano atrás · ★★★★★
   "Um dos melhores atendimentos da região.
   Pessoal super animado com atendimento de primeira"
23. Rosy S. · um ano atrás · ★★★★★
   "Eles são tops, trabalho de excelência, os melhores de são Serviço, pintura e escova."
24. Greicy A. · um ano atrás · ★★★★★
   "Um atendimento diferenciado.
   Pessoas com astral  elevado,todos procedimentos feitos com excelência."
