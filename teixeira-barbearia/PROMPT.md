# Tarefa: criar o site de 1 página da Teixeira Barbearia

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Teixeira Barbearia" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 318 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548999505167?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (318) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Teixeira+Barbearia/data=!4m7!3m6!1s0x9527493b8f2afcbf:0x7813d505890355a4!8m2!3d-27.5899866!4d-48.6130011!16s%2Fg%2F11h84j7gg2!19sChIJv_wqjztJJ5URpFUDiQXVE3g
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Teixeira Barbearia — Barbearia em Kobrasol</title>, e tags Open Graph:
    og:title = "Teixeira Barbearia — Barbearia em Kobrasol"
    og:description = "5,0 estrelas no Google com 318 avaliações. Kobrasol, São José."
    og:image = "https://teixeira-barbearia.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://teixeira-barbearia.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Teixeira Barbearia com letreiro", "Corte degradê feito na Teixeira Barbearia"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Teixeira Barbearia
- Tipo: Barbearia
- Endereço: Teixeira barbearia - R. Koesa, N° 430 - Sl 03 - Kobrasol, São José - SC, 88102-310
- Bairro / cidade: Kobrasol / São José - SC
- Telefone: 048999505167
- Link do WhatsApp (usar nos botões): https://wa.me/5548999505167?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (318 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Teixeira+Barbearia/data=!4m7!3m6!1s0x9527493b8f2afcbf:0x7813d505890355a4!8m2!3d-27.5899866!4d-48.6130011!16s%2Fg%2F11h84j7gg2!19sChIJv_wqjztJJ5URpFUDiQXVE3g
- Instagram: não tem (não mostrar)
- Serviços listados no Google: trinks.com

### Horários (segunda a domingo)
- segunda-feira: 09:00–20:00
- terça-feira: 09:00–20:00
- quarta-feira: 09:00–20:00
- quinta-feira: 09:00–20:00
- sexta-feira: 09:00–20:00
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

### AVALIAÇÕES PARA O SITE (85 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Jorge J. · 2 meses atrás · ★★★★★
   "Excelente profissional! Corto o cabelo com o Jean faz muitos anos e o padrão é sempre o mesmo: atendimento top, corte muito preciso e eficiência total. Quem procura um barbeiro de confiança, pode ir sem medo. 5 estrelas!"
2. Charles P. · um mês atrás · ★★★★★
   "Atendimento espetacular, resenha nota 10 além do corte da barba ser muito profissional!
   Parabéns a toda equipe da Teixeira Barenatia e meu barbeio Jeff 🫡"
3. Daniel · um mês atrás · ★★★★★
   "Barbearia nota 10!💈✂️ Atendimento top demais! 👏🔥
   Muito profissionalismo, pontualidade e um ambiente muito organizado e agradável. Recomendo. ⭐⭐⭐⭐⭐"
4. Edson N. · 5 anos atrás · ★★★★★
   "Ótimo ambiente!  Com som de qualidade.Bom atendimento. Profissionais de qualidade. Trabalham com agendamento de horário! Mas tem pronto atendimento também! Enquanto espera, sugerem o café novinho, ou uma cerveja servida a menos de 4,0 graus! Vale a pena conferir! Local de fácil acesso, com estacionamento. Vai deixar passar! Acredito que não! Bora lá!!!"
5. Lineu R. · um mês atrás · ★★★★★
   "SENSACIONAL A EXPERIÊNCIA QUE TENHO ALI. Atendimento, resultado no serviço. Super recomendo"
6. Thiago R. · um mês atrás · ★★★★★
   "O mano manda muito bemm, super atencioso e prestativo, que Deus abençoe sempre 🙏🙏🚀🚀"
7. Altamiro P. · Editado um mês atrás · ★★★★★
   "O atendimento é de excelente qualidade, o serviço é muito bom, uma extensão de sua casa , lugar de respeito e profissionais de alta categoria!!!"
8. Ricardo M. · um mês atrás · ★★★★★
   "Atendimento maravilhoso, profissional qualificado!! Melhor barbearia
   Cerveja geladinha"
9. Victor R. · 3 meses atrás · ★★★★★
   "Meu corte é sempre com o Jean (dono da barbearia) e o cara é fera, possui experiência de anos."
10. Royquener R. · 8 meses atrás · ★★★★★
   "Sou cliente a muitos anos... sempre sou muito bem recebido, o ambiente é tranquilo e o atendimento faz você se sentir à vontade; além disso, a qualidade do serviço é excelente. A Fran me atende com muito capricho e atenção aos detalhes, então pra mim já virou meu lugar fixo e recomendo sem pensar duas vezes."
11. Rodrigo D. · Editado 4 semanas atrás · ★★★★★
   "Atendimento excelente, profissionais atenciosos, educados e ambiente agradável. E o mais importante, o serviço é impecável.
   Recomendo."
12. Arthur C. · 9 meses atrás · ★★★★★
   "Atendimento de qualidade e serviço de excelência. Do agendamento ao resultado final, experiência única! A Fran é demais e trabalha bem demais, expert no que faz e mostra esse resultado nos cortes, além de ser muito gente boa! Não penso duas vezes em indicar a Barbearia Teixeira! Tamo junto! 🤘"
13. Joao M. · 9 meses atrás · ★★★★★
   "Sou cliente da Barbearia Teixeira há mais de 7 anos, e só tenho elogios! Sempre faço minha barba com eles e também levo meu filho Lorenzo, de 10 anos, para cortar o cabelo. Desde o primeiro atendimento, fomos muito bem recebidos por toda a equipe — sempre com atenção, profissionalismo e um clima super acolhedor. É aquele tipo de lugar que a gente confia e indica de olhos fechados. Recomendo muito!"
14. Beto B. · 9 meses atrás · ★★★★★
   "Sou cliente da Barbearia tem aproximadamente dois anos. Sempre fui muito bem atendido, pelo Jeff, pela Fran e em especial ao Jean. Todos excelentes profissionais, trabalham com carisma e atentos aos anseios do cliente para deixar o cabelo e a barba mais próximo do que desejamos."
15. Rodrigo P. · 7 meses atrás · ★★★★★
   "Excelente lugar... Profissionais de qualidade, serviço diferenciado e ambiente confortável. Frequento a Teixeira Barbearia desde que nasci e recomendo 😉👍👊"
16. Antonio T. · 10 meses atrás · ★★★★★
   "Super indico. Essa questão da estética, o visual, a aparência é algo bem pessoal e não é fácil encontrar profissionais adequados aos mais variados perfis individuais. Por isso mesmo fico muito a vontade em indicar a Teixeira Barbearia pois e contarei ali profissionais realmente envolvidos em atender a contento a busca dos clientes.
   Parabéns pela dedicação e profissionalismo!"
17. Eric · 10 meses atrás · ★★★★★
   "Quero deixar meu agradecimento à Teixeira Barbearia pelo excelente atendimento de sempre. Um agradecimento especial ao Jean, que manda muito bem no corte e sempre entrega um trabalho impecável. Profissionalismo, atenção e qualidade que fazem toda a diferença. Recomendo demais!"
18. João Q. · 9 meses atrás · ★★★★★
   "A Fran é sensacional, os melhores cortes que eu já tive foi ela que fez. O ambiente é muito bom, todos os barbeiros dão receptivos e alegres."
19. Consulta S. · 10 meses atrás · ★★★★★
   "O lugar é muito bom, som ambiente!! Realmente são grandes profissionais. O Jeferson corta muito bem. Parabéns. Deus abençoe. Sem contar o louvor de fundo."
20. Ronaldo G. · 11 meses atrás · ★★★★★
   "Atendimento excelente, profissionais atenciosos, ambiente super agradável e transmite uma ótima energia. Serviço de altíssima qualidade. O trabalho da Fran é impecável. Recomendo!"
21. Luiz. · 9 meses atrás · ★★★★★
   "Otimo atendimento, todos os profissionais são educados e otimos cortando, local bonito e bem cuidado, realmente ums otima experiência"
22. Mirian V. · um ano atrás · ★★★★★
   "Amo o atendimento são profissionais maravilhosos, meu filho meu marido são clientes a um tempo desde o início o que me chamou mais atenção tratam todos clientes igualmente e o trabalho top ."
23. George S. · Editado 4 anos atrás · ★★★★★
   "Pensa nuns Brothers gente boa! Excelente profissionais, bem localizado,  cerveja bem gelada e ambiente muito TOP!"
24. Tiago M. · 10 meses atrás · ★★★★★
   "Excelente o local, inclusive com um louvor ambiente que fez toda a diferença. Parabéns a todos os trabalhadores no local em especial ao Jeferson, grande profissional na área. 👏🏼👏🏼"
25. Nicolas A. · 8 meses atrás · ★★★★★
   "Corto desde 2022 no mesmo lugar, Fran além de uma barbeira consegue ser uma amiga. Atendimento vip, muito rápido e deixa o visual lindo. ❤️"
26. Alexandre L. · 8 meses atrás · ★★★★★
   "Melhor barbearia de Florianópolis e São José. Excelente atendimento e profissionais muito experientes! E os melhores equipamentos e produtos do mercado!
   Jean, Você é nota 1.000!"
27. André S. · 8 meses atrás · ★★★★★
   "Melhor lugar que cortei desde que cheguei em SC.
   O Jeferson é um profissional acima da média e muito gente boa. Recomendo demais!!!"
28. Matheus C. · 10 meses atrás · ★★★★★
   "Excelente barbearia! Atendimento impecável, corte de cabelo de altíssima qualidade e ambiente muito acolhedor. Ótimos profissionais Fran, Jean e Jeferson. Recomendo a todos!"
29. Mauricio G. · 8 meses atrás · ★★★★★
   "Serviço excelente. Parabéns a toda a equipe desde organização com horários e capricho na execução e atendimento."
30. Fabiano N. · 10 meses atrás · ★★★★★
   "Barbearia de qualidade, ambiente agradável e de excelente música.
   A Fran é ótima .. pode confiar no corte dela.
   Jean que é o proprietário é muito gente boa.
   Recomendo 100%"
