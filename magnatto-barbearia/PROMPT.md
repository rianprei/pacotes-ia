# Tarefa: criar o site de 1 página da Magnatto Barbearia

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Magnatto Barbearia" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 266 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548996601614?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (266) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Magnatto+Barbearia/data=!4m7!3m6!1s0x952737c2283e4aaf:0x67d8cd34deb75b9c!8m2!3d-27.5915367!4d-48.6130979!16s%2Fg%2F11whplcdz8!19sChIJr0o-KMI3J5URnFu33jTN2Gc
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Magnatto Barbearia — Barbearia em Kobrasol</title>, e tags Open Graph:
    og:title = "Magnatto Barbearia — Barbearia em Kobrasol"
    og:description = "5,0 estrelas no Google com 266 avaliações. Kobrasol, São José."
    og:image = "https://magnatto-barbearia.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://magnatto-barbearia.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Magnatto Barbearia com letreiro", "Corte degradê feito na Magnatto Barbearia"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Magnatto Barbearia
- Tipo: Barbearia
- Endereço: Av. Lédio João Martins, 1087 - Kobrasol, São José - SC, 88102-001
- Bairro / cidade: Kobrasol / São José - SC
- Telefone: 048996601614
- Link do WhatsApp (usar nos botões): https://wa.me/5548996601614?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (266 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Magnatto+Barbearia/data=!4m7!3m6!1s0x952737c2283e4aaf:0x67d8cd34deb75b9c!8m2!3d-27.5915367!4d-48.6130979!16s%2Fg%2F11whplcdz8!19sChIJr0o-KMI3J5URnFu33jTN2Gc
- Instagram: não tem (não mostrar)
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: 13:00–20:00
- terça-feira: 09:00–20:00
- quarta-feira: 09:00–20:00
- quinta-feira: 09:00–20:00
- sexta-feira: 09:00–20:00
- sábado: 09:00–17:00
- domingo: Fechado

### Fotos enviadas (pasta fotos/) — 2 fotos postadas pelo próprio estabelecimento
- fotos/01.jpg
- fotos/02.jpg

### AVALIAÇÕES PARA O SITE (80 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Rawena F. · 2 meses atrás · ★★★★★
   "A barbearia é um luxo desde o primeiro contato até a finalização do serviço, o implante capilar nota 1000 ficou perfeito melhor do que estávamos super natural!
   E a mesa do café MARAVILHOSA
   Atendimento diferenciado, os  profissionais a todo momento perguntavam se estava tudo bem, se era daquele jeito que meu esposo queria.
   Super recomendamos!"
2. Gabriel G. · uma semana atrás · ★★★★★
   "Todos são muito receptivos e simpáticos.
   
   Corto meu cabelo com o Lleonardo que é excelente profissional e agradável durante o corte."
3. Cássio C. · 3 meses atrás · ★★★★★
   "Certamente a melhor barbearia de Santa Catarina.  Após várias experiências em outras barbearias, nada se compara à  Magnatto. Excelente ambiente e atendimento, e o principal : A qualidade do corte. Eles (as) são MUITO acima da média! Desde o primeiro corte virei cliente fiel! Sempre corto com o MÁRIO e o recomendo fortemente! Vá sem medo!"
4. Maikon Á. · 2 meses atrás · ★★★★★
   "Conheci a barbearia recentemente e tive uma ótima experiência! Fui muito bem atendido, o ambiente é agradável e o serviço ficou excelente. Dá pra perceber o cuidado e a atenção com cada detalhe. Com certeza voltarei mais vezes e recomendo! 👏💈"
5. Marcos F. · 3 meses atrás · ★★★★★
   "Profissional Jamili é excelente. Fez o corte como pedi, atentou aos detalhes e saí até com a auto-estima melhor. Fiz cabelo e barba. Recomendo muito!"
6. Rodney F. · 4 meses atrás · ★★★★★
   "Magnatto possui uma equipe diferenciada.  Corto meu cabelo sempre com o João, quando não consigo agenda sou atendido pelo Mário.  Excelente profissional também, super recomendo."
7. Gabrihel M. · 5 meses atrás · ★★★★★
   "Quero deixar meu elogio pelo excelente atendimento do Mário, João e Wellington. Todos foram muito atenciosos, educados e profissionais, deixando o ambiente leve e confortável durante todo o atendimento. A selagem ficou impecável, feita com muito cuidado e atenção aos detalhes. Dá pra perceber o comprometimento e a qualidade no trabalho da equipe. Experiência muito positiva, com certeza voltarei."
8. Jefferson J. · 3 meses atrás · ★★★★★
   "O atendimento excelente, o ambiente é maravilhoso. Ótimos profissionais 👏🏽
   Daniel um ótimo profissional 👏🏽"
9. Rafael B. · 3 semanas atrás · ★★★★★
   "Excelente barbearia! Atendimento de primeira, profissional  atenciosos e caprichosos, ambiente agradável e bem organizado."
10. Gildenilson R. · um mês atrás · ★★★★★
   "Super recomendo a barbearia do dudi excelente qualidade e  um ótimo atendimento tmj mano Dudi!"
11. Jacson H. · 6 meses atrás · ★★★★★
   "Excelente atendimento, pessoal atencioso, e te dão muita sugestões pra que vc tenha o melhor corte de cabelo e barba, os profissionais de  lá são de alto nível! Recomendo muito! Pq não há nada melhor do que vc sair de lá com a aparência renovada!"
12. Mário Z. · um mês atrás · ★★★★★
   "Ambiente muito bom, sempre muito limpo, caprichado, corte com extrema qualidade e preço justo, recomendo!"
13. Juan C. · 2 meses atrás · ★★★★★
   "Mario, um professional exemplar. Corte perfeito e atendimento melhor ainda, nota 10."
14. Lucas S. · 2 meses atrás · ★★★★★
   "Excelente barbearia, local sempre organizado. Sempre corto com o Mário, atendimento diferenciado!"
15. Reginaldo O. · um mês atrás · ★★★★★
   "Muito top ambiente tranquilo excelentes profissionais principalmente a jamili top de mais"
16. Guilherme J. · 5 meses atrás · ★★★★★
   "Excelente atendimento, super atencioso barbearia show de bola, recomendo demais o corte lá no nosso parceiro, cara super gente boa e super recomendo irem lá."
17. Leandro C. · 3 meses atrás · ★★★★★
   "Profissionais de altíssima qualidade e atendimento de primeira, com certeza a melhor barbearia da região!"
18. Leo M. · um ano atrás · ★★★★★
   "Eu sou fã do João! Corto com ele a 3 anos e não troco de barbeiro por nada. Excelente profissional, atendimento impecável, espaço super aconchegante e bonito."
19. Arthur R. · 2 meses atrás · ★★★★★
   "A melhor experiência em barbearia, disparado! Virou minha barbearia favorita em Florianópolis"
20. Inhator N. · 2 anos atrás · ★★★★★
   "João é um excelente profissional. Além do atendimento ser fora de série a barbearia é um local muito linda e agradável. Recomendo muito se quiser tem um experiência diferenciada!"
21. Luiz G. · 5 meses atrás · ★★★★★
   "Ótimo lugar pra um corte de cabelo, bem rápido e caprichado! Eduardo atendeu super bem!"
22. RICARDO P. · 6 meses atrás · ★★★★★
   "Ótimo atendimento,  ambiente muito bem organizado, fiquei muito satisfeito com o resultado do serviço prestado,  super indico."
23. NeonKnight G. · 10 meses atrás · ★★★★★
   "O atendimento foi sensacional por parte do Leonardo assim como da Evelyn recepcionista! Curti demais o corte que ele fez assim como as dicas que me passou para meu caso específico… Já que se tratava de um corte mais tradicional um pouco mais longo que o normal…
   Com certeza voltarei recomendo muito!
   Um grande abraço e até mais obrigado!"
24. Jadilson S. · 10 meses atrás · ★★★★★
   "Excelente atendimento! Profissionais muito educados e qualificados. O corte ficou exatamente como pedi e o ambiente é limpo e agradável. A gerência está de parabéns pela organização e cuidado com os clientes. Com certeza voltarei."
25. Marcio S. · 10 meses atrás · ★★★★★
   "Já sou cliente e visitei o novo endereço, que está de muito bom gosto.
   O atendimento, como sempre, é de padrão VIP. João e sua equipe demonstram excelência profissional, com um trabalho realizado com grande cuidado e dedicação.
   Agradeço pela atenção, João, e desejo muito sucesso neste novo ciclo."
26. Deividy D. · um ano atrás · ★★★★★
   "Atendimento excelente, desde a recepção ao barbeiro. Qualidade no serviço e produtos. A melhor da região."
27. Jonatan S. · um ano atrás · ★★★★★
   "Simplesmente a melhor barbearia de são José. Muito bem atendido desde uma ligação, até a chegada na barbearia muito atenciosos. Parabéns pelo belo trabalho, e com toda certeza ganharam um cliente! Nunca fui tão bem atendido."
28. Eduardo A. · um ano atrás · ★★★★★
   "Excelente desde o agendamento pelo watssap até a recepção ao chegar.  A recepcionista muito simpática e atenciosa. O barbeiro excelente fez o trabalho com mestria e perfeição. Quando retornar a Santa Catarina é a minha barbearia."
29. Dennys R. · um ano atrás · ★★★★★
   "Excelente atendimento, fiquei muito a vontade e o corte ficou top demais ,
   Barbeiro Miguel cara dahora , parabéns mano ótimo trabalho ⭐️⭐️⭐️⭐️⭐️"
30. Edelfoncio F. · um ano atrás · ★★★★★
   "Já sou cliente, fui conhecer novo endereço e achei tudo de muito bom gosto.
   Atendimento como sempre vip, João e sua equipe uns queridos, profissionais de excelência,  tudo feito com muito profissionalismo e carinho…… obrigado pelo carinho João e sucesso nesse novo ciclo 🙌"
