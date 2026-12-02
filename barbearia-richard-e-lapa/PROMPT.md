# Tarefa: criar o site de 1 página da Barbearia Richard e Lapa

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Barbearia Richard e Lapa" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 141 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548988551830?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (141) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Barbearia+Richard+e+Lapa/data=!4m7!3m6!1s0x952749d94942d13b:0x91d072f8f1ebd90b!8m2!3d-27.5773702!4d-48.6172982!16s%2Fg%2F11sc730j0l!19sChIJO9FCSdlJJ5URC9nr8fhy0JE
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Barbearia Richard e Lapa — Barbearia em Nossa Sra. do Rosario</title>, e tags Open Graph:
    og:title = "Barbearia Richard e Lapa — Barbearia em Nossa Sra. do Rosario"
    og:description = "5,0 estrelas no Google com 141 avaliações. Nossa Sra. do Rosario, São José."
    og:image = "https://barbearia-richard-e-lapa.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://barbearia-richard-e-lapa.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Barbearia Richard e Lapa com letreiro", "Corte degradê feito na Barbearia Richard e Lapa"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Barbearia Richard e Lapa
- Tipo: Barbearia
- Endereço: R. Ivo Reis Montenegro, 381 - Nossa Sra. do Rosario, São José - SC, 88110-618
- Bairro / cidade: Nossa Sra. do Rosario / São José - SC
- Telefone: 048988551830
- Link do WhatsApp (usar nos botões): https://wa.me/5548988551830?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (141 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Barbearia+Richard+e+Lapa/data=!4m7!3m6!1s0x952749d94942d13b:0x91d072f8f1ebd90b!8m2!3d-27.5773702!4d-48.6172982!16s%2Fg%2F11sc730j0l!19sChIJO9FCSdlJJ5URC9nr8fhy0JE
- Instagram: não tem (não mostrar)
- Serviços listados no Google: sites.appbarber.com.br

### Horários (segunda a domingo)
- segunda-feira: 09:00–20:00
- terça-feira: 09:00–20:00
- quarta-feira: 09:00–20:00
- quinta-feira: 09:00–20:00
- sexta-feira: 09:00–20:00
- sábado: 09:00–18:00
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

### AVALIAÇÕES PARA O SITE (39 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Francisco R. · 2 semanas atrás · ★★★★★
   "Sou cliente do local a 2 anos já e sempre  fui muito bem atendido, o serviço é excelente. Recomendo muito"
2. Manoel R. · um mês atrás · ★★★★★
   "Richard um excelente rapaz, jovem e com pensamentos inteligentes e pra frente, barbearia limpa, cheirosa, lugar agradável de frequentar!
   Fui muito bem atendido, conversamos bastante, com toda certeza sou o mais novo cliente fixo!!"
3. Lucas B. · 2 semanas atrás · ★★★★★
   "Melhor Barbearia da Região disparada. O atendimento é o profissionalismo são nota 1000. Super recomendo."
4. Victor L. · 2 semanas atrás · ★★★★★
   "Barbearia top! Eu sou atendido pela Lapa e meu filho pela Kelly. Duas profissionais de excelência!"
5. Jose B. · 4 semanas atrás · ★★★★★
   "Já era cliente do Richard em outro endereço. Excelente atendimento e ótimo ambiente 👍"
6. Fabiano B. · 3 semanas atrás · ★★★★★
   "Barbearia de excelência, perfeito, ambiente super agradável, atendimento surreal, indico e confio 100%"
7. Vanessa S. · 10 meses atrás · ★★★★★
   "Levo meu filho de 14 anos para cortar o cabelo aqui e a experiência é sempre excelente, muito profissionais, pacientes e sabem lidar super bem com adolescentes, deixando eles à vontade. O corte fica sempre do jeito que ele gosta, o ambiente é agradável e o atendimento é de primeira. Dá pra ver que trabalham com cuidado e respeito. Recomendo muito!"
8. Higor F. · um ano atrás · ★★★★★
   "Rapaziada gente boa de mais.
   Eu e meu filho estamos sempre aí "ficando bonitos", como ele mesmo diz."
9. Jefferson L. · Editado 9 meses atrás · ★★★★★
   "Uma das melhores barbearias que já fui. Ótimo local, climatizado, e focado 100% no corte!! Índico pra geral!!"
10. Clayton F. · 9 meses atrás · ★★★★★
   "Atendimento excelente e ambiente muito organizado. O corte ficou exatamente como eu queria, com atenção aos detalhes e sem pressa. Dá pra ver que o profissional entende do que faz e se preocupa de verdade com o cliente. Com certeza virei cliente fixo e recomendo para todo mundo! THE BEST OF FLORESTA CITY"
11. Elisa P. · 10 meses atrás · ★★★★★
   "Excelente barbearia! Eles cortam o cabelo do meu filho de 4 anos e o trabalho é impecável. Muita paciência, cuidado e profissionalismo. Deixam a criança confortável e o resultado fica sempre perfeito. Recomendo demais!"
12. João L. · 9 meses atrás · ★★★★★
   "Profissional nota 10, o único que acerta o corte do jeito que eu gosto, e num preço super em conta em comparação às demais pela qualidade do serviço. Recomendo com frequência 🙂‍↕️"
13. Michele M. · 9 meses atrás · ★★★★★
   "Sempre corto o cabelo na Barbearia do Richard's, ele é um querido, o espaço é bem acolhedor e tranquilo. Richards, corta o cabelo com vontade e paciência, sempre ouve o cliente e tenta atender o corto que solicitamos da melhor forma possível. Além do bate-papo que sempre rola durante o corte. Super recomendo a barbearia."
14. Eduardo M. · 9 meses atrás · ★★★★★
   "Olá além de ser na frente da minha casa o que não dá desculpas para enrolar hahah o atendimento é ótimo ! Nota 10 recomendo mto"
15. Rebeca A. · 9 meses atrás · ★★★★★
   "Super paciente com crianças, corta o cabelo do meu filho desde o primeiro ano dele! Espaço confortável e tranquilo. Educação nota máxima para esse barbeiro!"
16. Thércia P. · 8 meses atrás · ★★★★★
   "Meu filho tem 9 anos e é bem exigente com o cabelo. Saímos da barbearia e ele já disse que quer voltar. Parabéns pelo trabalho. 👏"
17. Jacyntho N. · 9 meses atrás · ★★★★★
   "Atendimento, 💯% Personalizado Com Profissionais dá Maís Alta Categoria!!! Sou Cliente Fiel a Maís dê 02 Anos!!! Eu SUPER ÍNDICO;;;;"
18. Maykon W. · 9 meses atrás · ★★★★★
   "Super recomendo, Richard é um excelente profissional, ambiente tranquilo leve, podem ir q não vão se arrepender, o cara é fera"
19. Thiago G. · 9 meses atrás · ★★★★★
   "Atendimento ótimo, ambiente organizado e corte sempre feito com cuidado. Sempre saio satisfeito com o resultado. Recomendo demais."
20. Bruno B. · 8 meses atrás · ★★★★★
   "Ótima experiência. Richard é muito gente boa e o corte ficou exatamente como eu queria! A barbearia é muito confortável e o cliente é muito bem tratado. Voltarei mais vezes."
21. Pedro P. · 10 meses atrás · ★★★★★
   "Dá pra ver quando alguém trabalha com amor pelo que faz. Seu cuidado, atenção e dedicação fazem toda a diferença na barbearia. Parabéns pelo profissional que você é. tmj sempre fortalecendo nos cortes🥷🏽🙅🏽‍♂️"
22. Alexsandro C. · 9 meses atrás · ★★★★★
   "Lugar onde você se sente bem,Richard é ótimo profissional  e com certeza o resultado será além das suas espectativas,cabelo e barba dentro do seu melhor estilo."
23. Carlos A. · 11 meses atrás · ★★★★★
   "Galera gente fina demais e profissionalismo de altíssimo nível...parabéns e sucesso cada vez mais!!"
24. Carlos S. · 10 meses atrás · ★★★★★
   "Richard é muito gente boa e corta absurdamente bem. Fui a primeira vez e me impressionei com o resultado pelo valor"
25. Graziela M. · 10 meses atrás · ★★★★★
   "Atendimento nota 10   o preço é bom e o trabalho deles é perfeito. Recomendo muito."
26. Ana C. · 9 meses atrás · ★★★★★
   "O atendimento é maravilhoso. Confio muito no trabalho e o resultado sempre supera a expectativa."
27. Andresa S. · 9 meses atrás · ★★★★★
   "Profissional maravilho, muito atencioso e simpático, meu filho amou o corte,com certeza já temos nossa barbearia preferida."
28. Isaac P. · 10 meses atrás · ★★★★★
   "Tem meu respeito , um cara trabalhador , sempre me tratou com humildade corte rápido com todos os mínimos detalhes , recomendo , a melhor"
29. Rodolfo A. · 11 meses atrás · ★★★★★
   "Atendimento diferenciado, profissional excepcional em cada detalhe. Parabéns ao Richard, indico de olhos fechados. 👏🏻👏🏻👏🏻"
30. Linda M. · 10 meses atrás · ★★★★★
   "Ótimo profissional!! Ambiente climatizado e muito agradável, atendimento excelente e os profissionais muitos atencioso!!!!"
