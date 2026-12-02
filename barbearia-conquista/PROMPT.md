# Tarefa: criar o site de 1 página da Barbearia Conquista

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Barbearia Conquista" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "4,9 no Google · 208 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548998292130?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (208) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Barbearia+Conquista/data=!4m7!3m6!1s0x952749c05a2edbcb:0xfc07941e64735d3f!8m2!3d-27.5774372!4d-48.6187948!16s%2Fg%2F11hczxj5db!19sChIJy9suWsBJJ5URP11zZB6UB_w
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Barbearia Conquista — Barbearia em Nossa Sra. do Rosario</title>, e tags Open Graph:
    og:title = "Barbearia Conquista — Barbearia em Nossa Sra. do Rosario"
    og:description = "4,9 estrelas no Google com 208 avaliações. Nossa Sra. do Rosario, São José."
    og:image = "https://barbearia-conquista.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://barbearia-conquista.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Barbearia Conquista com letreiro", "Corte degradê feito na Barbearia Conquista"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Barbearia Conquista
- Tipo: Barbearia
- Endereço: R. Walfrides W Martins, 300 - SALA 04 - Nossa Sra. do Rosario, São José - SC, 88110-615
- Bairro / cidade: Nossa Sra. do Rosario / São José - SC
- Telefone: 048998292130
- Link do WhatsApp (usar nos botões): https://wa.me/5548998292130?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 4,9 (208 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Barbearia+Conquista/data=!4m7!3m6!1s0x952749c05a2edbcb:0xfc07941e64735d3f!8m2!3d-27.5774372!4d-48.6187948!16s%2Fg%2F11hczxj5db!19sChIJy9suWsBJJ5URP11zZB6UB_w
- Instagram: não tem (não mostrar)
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: Fechado
- terça-feira: 09:00–20:00
- quarta-feira: 09:00–20:00
- quinta-feira: 09:00–20:00
- sexta-feira: 09:00–20:00
- sábado: 08:00–17:00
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

### AVALIAÇÕES PARA O SITE (45 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Sérgio J. · uma semana atrás · ★★★★★
   "Recomendo sem dúvidas...local sofisticado, profissionais competentes e muito simpáticos, estacionamento amplo, boa localização e atendimento incrível. Eu e meu filho cortamos la a anos."
2. Victor P. · 4 meses atrás · ★★★★★
   "Sempre fui muito bem atendido nesse estabelecimento. Pessoas cordiais, educadas e todos com enorme capacidade técnica. Já fiz com quase todos eles e sempre gostei demais. Mas quero fazer um elogio específico também pra funcionária Kelly, a qual se tornou minha profissional de predileção. Muito habilidosa e muito atenciosa. Parabéns a equipe e indico a todos esse local."
3. Hámillys C. · 10 meses atrás · ★★★★★
   "Adorei! Um ambiente agradável, funcionários super simpáticos, ambiente climatizado. Um ambiente preparado pra receber todas as idades, das crianças até pessoas de mais idade! Muito bom o trabalho! Ruan o melhor barbeiro, cortem com ele! Um trabalho excelente."
4. Brenda A. · 8 meses atrás · ★★★★★
   "Experiência maravilhosa com a barbeira Lapa!
   Desde quando cheguei na barbearia ela sobe exatamente o que eu queria e o que combinaria comigo. Tanto que mantenho o mesmo corte desde o início com ela.
   Atenciosa, detalhista e competente.
   Se forem fazer com ela, podem ir sem medo.
   
   Nota 1000. 🖤✨"
5. Fábio S. · um ano atrás · ★★★★★
   "“Sou cliente há cerca de 9 anos e posso afirmar com total tranquilidade: não existem profissionais tão qualificados. A equipe é extremamente atenciosa, dedicada, experiente e muito organizada. Sempre saio satisfeito. Nota 1000! Recomendo demais.”"
6. Alequiz L. · 10 meses atrás · ★★★★★
   "Fui atendido pela Kelly. Já tinha tentado outros barbeiros e não tinha ficado satisfeito.
   Kelly é uma excelente profissional! Arrazou muito! 🥰"
7. Anael S. · 10 meses atrás · ★★★★★
   "Cortei com o Bruno, excelente profissional, detalhista e metódico, foi o único em SJ que acertou o meu corte de primeira. O atendimento deles também é ótimo. Recomendo!"
8. Clodoaldo A. · 10 meses atrás · ★★★★★
   "A melhor barbearia, desde que me mudei para a região sou atendido pela barbearia, o atendimento e serviços são de extrema qualidade e atenção. Todos os colaboradores são educados e prestativos. Recomendo a todos."
9. Arthur F. · 10 meses atrás · ★★★★★
   "Lugar muito agradável, acolhedor ! Muito boooom .
   
   A Kelly tem um trabalho incrível, uma profissional incrível, super recomendo!"
10. Maurino J. · um ano atrás · ★★★★★
   "Sempre muito bem atendido.
   
   Ambiente tranquilo, aconchegante, sem contar no excelente trabalho dos profissionais.
   
   Super recomendo  🙌🏻🙏🏻"
11. Pedro H. · 11 meses atrás · ★★★★★
   "Melhor barbearia que já fui. Ambiente claro, limpo, pessoas legais e animadas. Sou sempre atendido pelo Bruno e o cara é fera de mais!"
12. José K. · 6 anos atrás · ★★★★★
   "Nada como um ambiente bem limpo, profissionais caprichosos e a velha e boa cordialidade dos gaúchos. Recomendo"
13. Alex C. · 10 meses atrás · ★★★★★
   "Atendimento sempre cordial, altamente dedicado e muitoprofissional,  fui atendido pela Kelly."
14. Murilo B. · Editado 2 meses atrás · ★★★★★
   "Sou cliente a um bom tempo deste lugar incrível,  sempre corto meu cabelo com a profissional KELLY, sempre com excelente atendimento e muito conhecimento. Todos os profissionais do estabelecimento são muito bem capacitados e queridos. Indico este lugar de olho fechado."
15. Victor L. · 9 meses atrás · ★★★★★
   "Barbearia top!
   Eu sempre corto com a Lapa e meu filho com Kelly. Cabelo na régua! Barba feita! Marque seu horário!"
16. Bruno A. · 10 meses atrás · ★★★★★
   "Barbearia top.
   Ambiente muito bom, oferece conforto e um café maravilhoso. Todas as barreiras fera demais.
   Principalmente a Bruna."
17. Alessandra T. · 11 meses atrás · ★★★★★
   "Excelente local muito confortável, com profissionais maravilhosos, um serviço impecável."
18. Davi L. · 2 anos atrás · ★★★★★
   "Ótimo atendimento! Formato de agendamento muito bom e são muito atenciosos com horário. Profissionais muito qualificados, minha sugestão para qualquer interessado!"
19. Luiz K. · Editado 4 anos atrás · ★★★★★
   "Excelente  atendimento,  ambiente muito agradável profissionais altamente qualificados. Quero registrar  meu agradecimento  e apreço pela Kelly  que cuida muito bem de mim...
   
   Obrigado  Kelly."
20. Alice B. · Editado 9 meses atrás · ★★★★★
   "Ambiente muito agradável, atendimento de qualidade, preço justo, e nota 10 pra Kelly."
21. Silvano R. · 2 anos atrás · ★★★★★
   "Cheguei a barbearia conquista por indicação, chegando la fui atendido pelo profissional kelley sempre atenciosa e pontual executando seu trabalho com maestria, eu super indico a barbearia e seus profissionais."
22. Pedro G. · 2 anos atrás · ★★★★★
   "Ótima atendimento e qualidade no corte, sou cliente a tempo da profissional Lapa e ela está sempre mantendo um alto nível."
23. Augusto N. · 2 anos atrás · ★★★★★
   "Excelente atendimento da profissional Lapa ! não é a toa que saio de onde estiver para cortar SOMENTE com ela. Dedicação, cuidado e profissionalismo definem."
24. Johnny R. · 2 anos atrás · ★★★★★
   "Se eu gosto desse lugar?
   Posso dizer que não troco.. e olha que do assunto eu entendo, até porque sou do ramo!
   
   SUPER INDICO!!"
25. William G. · 2 anos atrás · ★★★★★
   "Fui hoje pela primeira vez e tive uma experiência muito boa com a profissional Kelly. Com certeza eu vou voltar!"
26. Felipe T. · 2 anos atrás · ★★★★★
   "Excelente atendimento, agendo tudo pelo aplicativo. Cortei o cabelo com o Bruno e com a Kelly e ambos são excelentes profissionais, caprichosos e detalhistas!"
27. Heitor S. · 2 anos atrás · ★★★★★
   "A barbearia é excelente! O ambiente é descontraído e acolhedor, e os barbeiros são verdadeiros profissionais. O atendimento é sempre atencioso e personalizado, e os cortes de cabelo e o barba são feitos com muito cuidado e capricho. Recomendo a todos!"
28. Pâmela M. · 2 anos atrás · ★★★★★
   "Já levo meu filho para cortar o cabelo na barbearia há um bom tempo, não troco por nada. Atendimento excelente e ambiente descontraído 👏🏽👏🏽👏🏽"
29. Carlos J. · 2 anos atrás · ★★★★★
   "Atendimento super especial, ambiente e clima acolhedor e profissionais preparados, cuidadosos e atenciosos."
30. Ruan T. · 11 meses atrás · ★★★★★
   "Ótimo local, barbeiros profissionais da estética, ambiente familiar e agradável!"
