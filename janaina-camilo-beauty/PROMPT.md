# Tarefa: criar o site de 1 página da Janaína Camilo beauty

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha salão, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Janaína Camilo beauty" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "4,7 no Google · 168 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548984053649?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (168) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Jana%C3%ADna+Camilo+beauty/data=!4m7!3m6!1s0x95274ba9b936841d:0xefc3bf79143fbd56!8m2!3d-27.5552481!4d-48.6224304!16s%2Fg%2F11t8gr2pwl!19sChIJHYQ2ualLJ5URVr0_FHm_w-8
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Janaína Camilo beauty — Salão de beleza em Areias</title>, e tags Open Graph:
    og:title = "Janaína Camilo beauty — Salão de beleza em Areias"
    og:description = "4,7 estrelas no Google com 168 avaliações. Areias, São José."
    og:image = "https://janaina-camilo-beauty.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://janaina-camilo-beauty.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de salão de beleza: fundo claro (off-white/creme), detalhes em rosé/nude ou dourado suave, tipografia elegante com serifa nos títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Agende seu horário direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Janaína Camilo beauty com letreiro", "Corte degradê feito na Janaína Camilo beauty"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Janaína Camilo beauty
- Tipo: Salão de beleza
- Endereço: R. São Pedro, 706 - Areias, São José - SC, 88113-250
- Bairro / cidade: Areias / São José - SC
- Telefone: 048984053649
- Link do WhatsApp (usar nos botões): https://wa.me/5548984053649?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 4,7 (168 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Jana%C3%ADna+Camilo+beauty/data=!4m7!3m6!1s0x95274ba9b936841d:0xefc3bf79143fbd56!8m2!3d-27.5552481!4d-48.6224304!16s%2Fg%2F11t8gr2pwl!19sChIJHYQ2ualLJ5URVr0_FHm_w-8
- Instagram: https://instagram.com/salaodajanaa?igshid=YmMyMTA2M2Y=
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: 09:00–17:00
- terça-feira: 09:00–19:30
- quarta-feira: 09:00–19:30
- quinta-feira: 09:00–19:30
- sexta-feira: 09:00–19:30
- sábado: 09:30–17:00
- domingo: Fechado

### Fotos enviadas (pasta fotos/) — 6 fotos postadas pelo próprio estabelecimento
- fotos/01.jpg
- fotos/02.jpg
- fotos/03.jpg
- fotos/04.jpg
- fotos/05.jpg
- fotos/06.jpg

### AVALIAÇÕES PARA O SITE (67 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Thaiani S. · 2 semanas atrás · ★★★★★
   "Eu já faço cabelo na Jana a muitos anos , des do primeiro salão dela , não troco por nada , melhor progressiva , melhor semi , a equipe dela é boa em tudo que faz , super recomendo !!!"
2. Tatiana M. · 2 meses atrás · ★★★★★
   "Eu super indico esse espaço incrível, indico o Rô de olhos fechados! Amei, amei, amei o resultado da minha progressiva. Meu cabelo ficou maravilhoso, superliso, leve e com um brilho incrível! O Rô é cuidadoso, caprichoso e fez um trabalho impecável. Estou apaixonada pelo resultado! ❤️ Super recomendo!"
3. Betânia P. · Editado um mês atrás · ★★★★★
   "Fiz pela primeira vez as minhas luzes  no salão  de areias com o profissional  Marcos  e super amei  meu cabelo e cacheados  e ele  foi super atencioso  e dedicado no seu trabalho.
   
   Lugar é  super acolhedor  cafezinho e maravilhoso  super indico."
4. Rafaella F. · um mês atrás · ★★★★★
   "Perfeitos em todos os quisitos!!!
   Atendimento perfeito, lugar impecável, experiência nota 10.
   Impossível sair desse salão sem estar com o cabelo igual um ESPELHO.
   Veronica também arrasa nos cílios, super atenciosa, consegue entender e reproduzir oque pedimos ❤️❤️
   Não troco por nadaaa"
5. Elen S. · 3 meses atrás · ★★★★★
   "Faz 2 anos que não entrego meu cabelo pra nenhum outro salão e não me arrependo por nada, um cuidado perfeito com as clientes, atendimento individualizado para o seu caso e profissionais excelentes principalmente o Tiago e a Ticiane. Indico de olhos fechados principalmente para quem deseja fazer progressiva, luzes etc."
6. Myleni F. · um mês atrás · ★★★★★
   "Achei no Instagram no ano de 2023 e ainda frequento o estabelecimento e sempre sou muito bem atendida, o pessoal é bem gentil e simpáticos, sempre oferecendo o melhor atendimento para nós clientes, cabeleireiros excelentes e profissionais mesmo viu, e eu não cansaria de indicar para minhas conhecidas, muito bom, Deus abençoe pelo o trabalho incrível que vocês oferecem. Obrigada <3 <3"
7. Chayanne M. · 3 meses atrás · ★★★★★
   "Eu adoro o salão, já fiz mexas no salão de Areias, já fiz no salão do Kobrasol e atendimento nos dois é impecável. Fui bem recebida e mimada pelo Bruno, um querido.
   E meu cabelo ficou nas duas vezes com o loiro que eu amo. Marquinho é maravilhoso cuidou muito bem dos meus cabelos e Thiago com um trabalho impecável, loiro perfeito."
8. Larissa F. · um mês atrás · ★★★★★
   "Atendimento maravilhoso no salão da Jana.
   Equipe super atenciosa, cabeleireiros excelentes e a manicure fez minhas mãos e pés lindamente. Tudo com muito carinho e aquele cafezinho delicioso esperando a gente. Recomendo muito...a energia do lugar não cuida apenas da estética, mas da alma da gente
   Obrigada amores."
9. Andressa M. · 2 semanas atrás · ★★★★★
   "Arrasouuuuuuuuuu  Rô amei ficou lindo meu cabelo 😍😍😍😍😍 além dos valores serem muito acessíveis, ambiente gostoso e agradável 🥳🥳🥳🥳"
10. Pamela F. · um mês atrás · ★★★★★
   "Atendimento impecável! ❤️ Profissionais atenciosos, simpáticos e muito queridos. Amo o atendimento e a experiência que tenho nesse salão. Sempre sou muito bem recebida! Super recomendo! ✨🥰"
11. Julia J. · 3 meses atrás · ★★★★★
   "Esse é aquele salão que eu amo e não troco por nada! ❤️✨ Profissionais maravilhosos, atendimento impecável e um carinho que faz toda diferença. Me sinto super bem e sempre saio de lá apaixonada pelo resultado! E claro, um carinho especial pelo Marquinhos, que eu amo e confio de olhos fechados! 🥰❤️ Super recomendo!"
12. LARA S. · 3 semanas atrás · ★★★★★
   "Excelente salão! Profissionais muito atenciosos, cuidadosos e de confiança. O atendimento é maravilhoso e o resultado sempre fica incrível!"
13. Bianca P. · 7 meses atrás · ★★★★★
   "Eu amo e Não troco por nada, atendimento e procedimentos feitos com excelência! Faço minha progressiva e corte a mais de 6 anos, indico de olhos fechados, meus preferidos são Marquinhos e Ticiane!!"
14. Márcia · 4 meses atrás · ★★★★★
   "Adorei o atendimento no salão da Janaína! O profissional Roh, nuito querido e caprichoso, fez tudo com bastante cuidado e o resultado ficou lindo, do jeitinho que eu queria. 😊
   Saí do salão com o sorriso pedindo licença para as orelhas. 😁
   Me senti muito bem atendida e com certeza vou voltar. Super recomendo!"
15. Jucilei A. · um mês atrás · ★★★★★
   "Um lugar maravilhoso estou fazendo minha progressiva pela quinta vez e recomendo muito,pessoas e profissionais maravilhosos 🥰lugar muito aconchegante."
16. Julia S. · 3 meses atrás · ★★★★★
   "Experiências maravilhosa! Fui fazer o cabelo e fui atendido pelo Bruno, profissional excelente, muito atencioso! Recomendo muito 😊"
17. Mari B. · um mês atrás · ★★★★★
   "Melhor salão da vida, atendimento sempre muito gentil, a progressiva dura horrores. Indico muito!!"
18. Sandra M. · 3 meses atrás · ★★★★★
   "Vindo aqui ,para agradecer muitíssimo a Janaína,e sua equipe ,pelo ótimo atendimento,e trabalho
   Muito bem atendida,e satisfeita com tudo que me foi explicado ,sobre tratamento capilar e procedimentos.O  trabalho realizado ,foi muito bem realizado,e muitíssima satisfeita.
   
   OBRIGADA 🙏"
19. Alessandra A. · um mês atrás · ★★★★★
   "Ambiente super alto astral amooooo 😍😍atendimento de todos profissionais, produtos maravilhosos e  a entrega do trabalho nem se fala 😍😍 super recomendo ❤️❤️"
20. Gisleine P. · um mês atrás · ★★★★★
   "✅Ambiente aconchegante; ✅Atendimento excelente;
   ✅Profissionais maravilhosos;
   ✅Resultado além do esperado;
   Sou cliente há mais de um ano e super recomendo. 🪻"
21. Marina O. · 4 meses atrás · ★★★★★
   "Frequento o salão da unidade de areias há muitos anos,e sou super bem atendida por todos,ambiente maravilhoso e profissionais de primeira qualidade,super recomendo."
22. Dhully S. · 7 meses atrás · ★★★★★
   "Saí do salão me sentindo renovada, mais bonita, confiante e com a autoestima lá em cima! É aquele tipo de lugar que não cuida só do cabelo, mas também da gente por dentro. Com certeza virei cliente fiel e indico de olhos fechados para qualquer pessoa que busca qualidade, bom atendimento e resultados incríveis."
23. Dhully S. · 7 meses atrás · ★★★★★
   "Quero deixar aqui meu agradecimento e admiração por esse salão incrível! Desde o momento em que cheguei, fui recebida com um atendimento impecável, cheio de atenção, carinho e profissionalismo. O ambiente é super agradável, organizado e transmite uma energia maravilhosa, que faz a gente se sentir confortável e confiante desde o início. Obrigada 🤩❤️"
24. Suellen C. · 7 meses atrás · ★★★★★
   "Simplesmente amei o resultado! Fiz progressiva e meu cabelo ficou lindo, super alinhado, sem frizz e com muito brilho. Atendimento ótimo e o melhor: valor super justo. Com certeza virei cliente! 💖✨"
25. Cristiane S. · um mês atrás · ★★★★★
   "Foi maravilhoso o profissional Ro tem a mão leve e é maravilhoso ❤️ super recomendo"
26. Contabilidade C. · 4 meses atrás · ★★★★★
   "Top dos Tops !!! Sou sempre muito bem atendinda. Marquinhos é o profissional que me atende.  Ele é  Maravilhoso ."
27. Claudia R. · 7 meses atrás · ★★★★★
   "Super indico o cabeleireiro Bruno, ele é simplesmente o máximo na área do cabelo.
   Fiz mechas com ele e cortei o cabelo.
   E amei💚💙❤️ profissional qualificado na sua área.
   Super indico o Bruno!  Bora marcar horário com ele. Bora divar  ficar linda e maravilhosa 💚💙❤️
   Com quem intendente de cabelo
   Bora Divar com as medeichas lindas e maravilhosas feitas pelo stylist Bruno 👏👏👏
   Super indico"
28. Cristina L. · 3 meses atrás · ★★★★★
   "Roh é legítima mãos de fadas, não é Pitanguy mas faz uma transformação. Maravilhoso atendimento de todos lá."
29. Maria G. · 4 meses atrás · ★★★★★
   "Ja fui atendida pelo Douglas Alves, atendimento dele é de excelência, fui super bem atendida e o trabalho dele não troco por nada!! Progressiva dele é perfeita."
30. Wini A. · 7 meses atrás · ★★★★★
   "Bruno :"Você tem o dom de transformar cabelo em autoestima."
   - "Saio daqui me sentindo outra pessoa, sempre. Obrigada pelo talento!"
   - "Suas mãos são mágicas. Cada corte alisamento, mechas tudo seu é uma obra de arte." Muito obrigado"
