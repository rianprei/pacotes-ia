# Tarefa: criar o site de 1 página da Barbearia Robison Aguiar

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Barbearia Robison Aguiar" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 183 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548998372952?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (183) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Barbearia+Robison+Aguiar/data=!4m7!3m6!1s0x95274ea83d61fce7:0x2e93ecf1f73b5a82!8m2!3d-27.5063345!4d-48.652234!16s%2Fg%2F11f19s614s!19sChIJ5_xhPahOJ5URglo79_Hsky4
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Barbearia Robison Aguiar — Barbearia em Rio Caveiras</title>, e tags Open Graph:
    og:title = "Barbearia Robison Aguiar — Barbearia em Rio Caveiras"
    og:description = "5,0 estrelas no Google com 183 avaliações. Rio Caveiras, Biguaçu."
    og:image = "https://barbearia-robison-aguiar.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://barbearia-robison-aguiar.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Barbearia Robison Aguiar com letreiro", "Corte degradê feito na Barbearia Robison Aguiar"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Barbearia Robison Aguiar
- Tipo: Barbearia
- Endereço: R. Cônego Rodolfo Machado, 1098 - Lj 7 - Rio Caveiras, Biguaçu - SC, 88161-732
- Bairro / cidade: Rio Caveiras / Biguaçu - SC
- Telefone: 048998372952
- Link do WhatsApp (usar nos botões): https://wa.me/5548998372952?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (183 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Barbearia+Robison+Aguiar/data=!4m7!3m6!1s0x95274ea83d61fce7:0x2e93ecf1f73b5a82!8m2!3d-27.5063345!4d-48.652234!16s%2Fg%2F11f19s614s!19sChIJ5_xhPahOJ5URglo79_Hsky4
- Instagram: https://instagram.com/robisonaguiarbarbearia?igshid=YWVjMmZiZjg=
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: 09:00–12:00, 14:30–20:00
- terça-feira: 09:00–12:00, 14:30–20:00
- quarta-feira: 09:00–12:00, 14:30–20:00
- quinta-feira: 09:00–12:00, 14:30–20:00
- sexta-feira: 09:00–12:00, 14:30–20:00
- sábado: Fechado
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

### AVALIAÇÕES PARA O SITE (43 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Italo H. · Editado 4 anos atrás · ★★★★★
   "Uma equipe super carismática e muito competente, tendo um ambiente muito limpo e profissionais altamente preparados. Todos respeitando as diretrizes da pandemia e instruindo a todos em vídeos a seguir desta forma de prevenção.
   Com nova fachada, a equipe segue evoluindo e mantendo um atendimento e serviço do mais alto profissionalismo."
2. Suey M. · 6 meses atrás · ★★★★★
   "Excelente profissional. Um querido. Super bem humorado, tem muito conhecimento na área. Ambiente super limpo e bem decorado, cheiroso."
3. Thiago S. · Editado 3 anos atrás · ★★★★★
   "Já corto com o Robison há mais de 6 anos…
   
   Assinei um plano de R$ 99,90/mês que dá direito há ilimitados cortes ao mês.
   
   Primeira barbearia em Biguaçu a promover esse plano!
   
   Também sou atendido pelo João e Lucas, profissionais exemplares!
   
   Super indico a Robison Aguiar barbearia!"
4. Eduardo S. · 3 anos atrás · ★★★★★
   "Top! Atendentes educados e serviços de excelente qualidade, também possuem algumas facilidades e planos para fidelização do cliente.
   
   Aprovo e recomendo."
5. Jean A. · um ano atrás · ★★★★★
   "Muito profissionais e educados, Robson muito habilidoso no corte e sua esposa Mariane excepcional e rápida no atendimento tanto presencial e no agendamento por WhatsApp, barbearia muito bem equipada, aconchegante e organizada, estão de parabéns, ganharam mais um cliente!"
6. Samuel C. · um ano atrás · ★★★★★
   "Atendimento de excelência, primeira qualidade, ambiente agradável, barbeiro profissional entendendo bem o que o cliente quer e precisa, cuidado com o cliente, recomendo!"
7. David P. · 2 anos atrás · ★★★★★
   "Os barbeiros sãos excelentes - tem o poder de tirar sua feiura e transformá-la em beleza de “Brad Pitt”. O ambiente é super agradável, lhe oferecendo uma experiência única. Se você tem fome, eles servem salgadinho e refrigerante, tudo para agradar você. Vem conferir pq é babado viu!"
8. Natanael A. · 2 anos atrás · ★★★★★
   "Atendimento: muito bem recebido, e com um café muito bom.
   
   Corte: corte muito bem feito e o barbeiro fez exatamente como solicitado.
   
   Papo muito legal e o barbeiro foi atencioso também com algumas dicas de cuidado com o cabelo, lugar muito bom!
   
   Se ainda não tem um lugar pra cortar ou quer conheçer um novo, este é o local!"
9. Rayel R. · 3 anos atrás · ★★★★★
   "A equipe é muito profissional e atenciosa, sempre buscando entender o que o cliente deseja e oferecendo sugestões de acordo com o estilo de cada um. Recomendo a todos que buscam um atendimento diferenciado e de qualidade!"
10. Douglas M. · 3 anos atrás · ★★★★★
   "Atendimento Top e serviço diferenciado. Possuo o Club que me permite ser atendido na hora marcada, quantas vezes eu quiser, sem esperar. Prático, rápido e eficiente. Super indico!"
11. Rick O. · um ano atrás · ★★★★★
   "Serviço de referência!!! Profissional da melhor qualidade, atendimento super cordial, lugar agradável. Excelente!!!"
12. Roberto R. · 5 anos atrás · ★★★★★
   "Sou uns dos primeiros clientes da barbearia Robison Aguiar sempre fui muito bem tratado pelos profissionais.
   Ambiente limpo e familiar as conversas lá são agradáveis e saudáveis onde trocamos ideias e risos
   Nunca tive problemas com horário e nunca me deixou na mão enfim ótimo profissional"
13. Diego S. · 2 anos atrás · ★★★★★
   "Depois que você conta o cabelo um vez nunca mais para de ir.
   Ambiente limpo, Robson e equipe baita profissionais.
   
   Se fosse permitido eu daria 10 estrelas."
14. Matheus N. · 2 anos atrás · ★★★★★
   "Já fui atendido tanto pelo Robison quanto pelo João e ambos foram muito bons no serviço. Cortam bem e como o cliente quer."
15. Camila S. · 4 anos atrás · ★★★★★
   "Primeira vez que fomos, o barbeiro Igor cortou o cabelo do meu filho de 2 anos. Muito atencioso e gentil. Ambiente agradável, um bom preço. Vale a pena, levarei meu neném mais vezes se necessário :)"
16. Eugenio N. · 2 anos atrás · ★★★★★
   "Melhor barbearia que já frequentei. Excelente atendimento, e serviço impecável. Primeira vez que vou a barbearia para fazer a barba e me surpreendi positivamente. Espero continuar cliente e conquistar uma barba de respeito 🧙‍♂️"
17. Leonardo S. · 3 anos atrás · ★★★★★
   "Atendentes ótimos e ambiente super agradável! Eu e meu pai somos clientes faz muito tempo e não nos vemos trocando de barbearia, tudo excelente!"
18. Jonas B. · 2 anos atrás · ★★★★★
   "Ambiente super higienizado, atendimento espetacular, profissionais muito qualificados. EXCELENTE TRABALHO!!!"
19. Carla M. · um ano atrás · ★★★★★
   "Sempre tivemos uma ótima experiência na barbearia! Atendimento ótimo e serviço de qualidade!"
20. Adanson H. · 2 anos atrás · ★★★★★
   "Ambiente top, atendimento nota 1000 e questão de profissionalismo muito top.
   Estão de parabéns Robson,João e Mariane."
21. Neto · 5 anos atrás · ★★★★★
   "Ótimo atendimento, serviço, valor. Vale muito a pena ser atendido pelo Robison, e seu colaborador. Uma referência em barbearia pra toda região da grande Florianópolis."
22. Sonia N. · 2 anos atrás · ★★★★★
   "Meu filho veio lindo pra casa , ótimo trabalho excelente. Estão de parabéns com certeza seremos clientes fixos"
23. Jhonsons B. · 2 anos atrás · ★★★★★
   "otimo atendimento, lugar bem apresentado e de fácil acesso, corte de cabelo de qualidade, recomendo!"
24. Gustavo P. · 3 anos atrás · ★★★★★
   "Barbearia top de mais, profissionais capacitados,para melhor atendimento, corte rápido sem enrolação, mais com uma qualidade sem igual,eu ando 15 km só para cortar com os feras,vale apena eu indico sem dúvida."
25. Daniel S. · 5 anos atrás · ★★★★★
   "Barbearia excelente, ótimos profissionais. Sempre tive muito pé atrás com barbeiros inexperientes, e nessa barbearia me senti muito a vontade e gostei muito do corte feito pelo Robison. Recomendo a todos, ótima localização, fácil acesso e estacionamento."
26. Umberto G. · 4 anos atrás · ★★★★★
   "Excelente atendimento.  Ótimos profissionais.  O Igor é extremamente atencioso e educado. Vale cada centavo."
27. J C. · 2 anos atrás · ★★★★★
   "O robson foi muito bacana, foi o unico que me explicou sobre o corte, e como deveria ser feito, gostei de mais recomendo."
28. Bash · 4 anos atrás · ★★★★★
   "A barbearia é muito boa, o dono Robison e os outros que trabalham la te atendem super bem, foi um dos melhores lugares que já cortei o cabelo, recomendo!👌"
29. Abimael Q. · Editado 2 anos atrás · ★★★★★
   "Melhor barbearia da grande Florianópolis.
   Atendimento top, show de bola.
   Profissionais excelentes.
   Super indico."
30. Jorge P. · 8 anos atrás · ★★★★★
   "Trabalho profissional! Ambiente limpo e organizado além de oferecer ótimos preços nos serviços oferece também bebidas geladas."
