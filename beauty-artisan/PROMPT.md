# Tarefa: criar o site de 1 página da Beauty Artisan

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha salão, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Beauty Artisan" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "4,9 no Google · 130 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548984336640?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (130) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Beauty+Artisan/data=!4m7!3m6!1s0x952739795905cdfb:0x2c76eb9e4c97c5f4!8m2!3d-27.6006893!4d-48.6110942!16s%2Fg%2F11fm6q478l!19sChIJ-80FWXk5J5UR9MWXTJ7rdiw
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Beauty Artisan — Salão de beleza em Campinas</title>, e tags Open Graph:
    og:title = "Beauty Artisan — Salão de beleza em Campinas"
    og:description = "4,9 estrelas no Google com 130 avaliações. Campinas, São José."
    og:image = "https://beauty-artisan.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://beauty-artisan.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de salão de beleza: fundo claro (off-white/creme), detalhes em rosé/nude ou dourado suave, tipografia elegante com serifa nos títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Agende seu horário direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Beauty Artisan com letreiro", "Corte degradê feito na Beauty Artisan"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Beauty Artisan
- Tipo: Salão de beleza
- Endereço: Av. Presidente Kennedy, 568 - Campinas, São José - SC, 88101-000
- Bairro / cidade: Campinas / São José - SC
- Telefone: 048984336640
- Link do WhatsApp (usar nos botões): https://wa.me/5548984336640?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 4,9 (130 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Beauty+Artisan/data=!4m7!3m6!1s0x952739795905cdfb:0x2c76eb9e4c97c5f4!8m2!3d-27.6006893!4d-48.6110942!16s%2Fg%2F11fm6q478l!19sChIJ-80FWXk5J5UR9MWXTJ7rdiw
- Instagram: não tem (não mostrar)
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: Fechado
- terça-feira: 09:00–19:00
- quarta-feira: 09:00–19:00
- quinta-feira: 09:00–19:00
- sexta-feira: 09:00–19:00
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

### AVALIAÇÕES PARA O SITE (48 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Thays S. · 5 meses atrás · ★★★★★
   "Eu amei, fui muito bem atendida, a limpeza de pele foi sensacional. Voltarei outras vzs com toda certeza e a Pandora ganhou o meu coração. ❤️"
2. Patricia Z. · 10 meses atrás · ★★★★★
   "Uma ótima experiência! O Júlio é um excelente profissional, conheci o local por conta do atendimento com ele, um profissional de excelência que consegue transferir para o visual do cabelo (cor e corte) com harmonia para cada cliente.
   Já faço meu cabelo com ele há um tempo e amooo! Indico para minha amigas sempre!"
3. Carolina C. · 7 meses atrás · ★★★★★
   "Atendimento excepcional!
   Profissionais experientes e simpáticos, totalmente dedicados a te fornecer a melhor experiência!
   Saí me sentindo muito além de contente, me radiante.
   Destaque ao profissional Júlio e a Naty.
   Maquiagem impecável da Joice."
4. Susam K. · 7 meses atrás · ★★★★★
   "Se você procura os melhores profissionais, atendimento e valor justo, encontrou o lugar certo 😍
   Com certeza o melhor salão da grande Florianópolis!
   Super indico o trabalho da Adriana, Paola, Julio, Jessica e  suas equipes."
5. Cissa S. · 11 meses atrás · ★★★★★
   "Sempre que vou ao salão, sou atendida pelo Júlio um profissional excelente, com muita experiência em loiro. O atendimento é impecável: ele explica cada etapa com muito cuidado e sempre encontra o tom perfeito, super harmônico e que combina comigo. Saio sempre muito satisfeita e adorando o resultado do meu cabelo!"
6. Meyreane B. · 7 meses atrás · ★★★★★
   "Excelente atendimento! Os procedimentos são feitos com muito carinho e cuidado, uma mão super leve que torna tudo mais agradável, além de ser uma pessoa super querida e atenciosa! Recomendo!"
7. Franciele P. · 11 meses atrás · ★★★★★
   "Salão de alto nível, profissionais incríveis, produtos e resultados impecáveis. Desde a primeira vez sempre muito bem atendida e entendida saio sempre feliz e com os cabelos dos sonhos. Recomendo o profissional Júlio Proença."
8. Viviane C. · um ano atrás · ★★★★★
   "Buscam entender o que o cliente deseja e além de entenderem, observam e analisam o que é possível realizar. Transmitem confiança e segurança em cada procedimento realizado. Excelência desde o primeiro atendimento, quando você solicita o agendamento, até o momento da finalização dos serviços, que são realizados com carinho e cuidado."
9. Emanuelly A. · um ano atrás · ★★★★★
   "Minha experiência no salão foi ótima!! Fiz a transformação para loiro, e o resultado superou minhas expectativas. A equipe é extremamente profissional, e meu cabelo chegou em um tom incrível graças ao trabalho do Sam Flores, que foi super atencioso e cuidadoso em cada etapa. Recomendo demais o salão para quem valoriza qualidade e atenção aos detalhes!"
10. Millena B. · 9 meses atrás · ★★★★★
   "Fui atendida pra profissional Andriele, atenciosa e super experiente.
   A experiência é incrível desde a chegada no salão, ambiente incrível, aconchegante."
11. Tainara L. · um ano atrás · ★★★★★
   "Jéssica Beato maravilhosa, minha filha tem cachos e ela sempre tem o melhor tratamento, corte maravilhoso, super atenciosa e atendimento excelente! Parabéns pelo trabalho!"
12. Raissa H. · 2 anos atrás · ★★★★★
   "Adorei o salão! Meu atendimento foi muito bom, o salão é muito bonito e me fez me sentir muito bem no local. O Diogo realizou o corte no meu cabelo e com certeza voltarei para ser atendida com ele. Ele tem muito conhecimento e me deixou muito segura, sem falar no resultado que ficou incrível."
13. P. B. · 2 anos atrás · ★★★★★
   "Sou fã do trabalho do Sam Flores! Sou cliente já há algum tempo e ele entende exatamente o que peço e ainda aentrega um resultado muito melhor do que imaginava. Já me deu boas dicas de cuidado e sempre sugere o melhor tratamento. Muito profissional, atencioso e alto astral! O ambiente do salao além de lindo é super bem climatizado, bem localizado e seguro. Recomendo de olhos fechados!"
14. Viviane R. · 3 anos atrás · ★★★★★
   "Amo  as mechas feitas pelo Roma. Meu cabelo cresceu muito desde que iniciei com ele e as mechas ficaram incríveis. Além disso, fiquei impressionado com como meu cabelo está mais saudável agora. O cuidado e a habilidade do Roma foram excepcionais. Recomendo totalmente"
15. Ana B. · 2 anos atrás · ★★★★★
   "Fui atendida pelo Sam, trabalho IMPECÁVEL. Realmente um excelente profissional. E todos que me atenderam foram super atenciosos e prestativos.
   Recomendo o salão e com certeza voltarei mais vezes."
16. Pamela S. · 3 anos atrás · ★★★★★
   "Atendimento excelente, não troco de salão por nada na vida. Roma deixou meu cabelo impecável, a cor ficou ótima, me ajudou a mudar a tonalidade do loiro. E me orientou em todo cuidado pós química. Atendimento de primeira qualidade."
17. Monik C. · 2 anos atrás · ★★★★★
   "Atendimento super acolhedor e atencioso do Recepcionista Matheus.
   O local é lindo, amplo e moderno.
   Samuel cuida do meu cabelo e gosto bastante!
   A cadeira do lavatório é muito confortável!
   
   Parabéns equipe Beauty Artisan!"
18. Isadora T. · um ano atrás · ★★★★★
   "fiz meu cabelo com o sam flores, ele arrasa, superou minha expectativas, ficou do jeito q eu imaginava, alem de ser super simpático e bem humorado."
19. Clarissa P. · 2 anos atrás · ★★★★★
   "Gostaria de ratificar a minha satisfação em relação ao trabalho da Elaine, uma manicure que presta um serviço diferenciado, de uma qualidade acima do que normalmente se vê em outros locais, além de ser alguém agradável e uma boa pessoa. Parabéns por vocês terem uma profissional diferenciada no salão! Gosto muito do atendimento dela 🫶"
20. Maria C. · 3 anos atrás · ★★★★★
   "Tive uma incrível experiência no salão! Todos foram super atenciosos e fui muito bem atendida! O Roma simplesmente arrasa em tudo que faz! Só ele para deixar o meu cabelo saudável e impecável, do jeito que sempre quis! Recomendo de olhos fechados! Parabéns!"
21. Agatha T. · 3 anos atrás · ★★★★★
   "Sempre faço tratamento no salão e AMO!!
   Agora por último fiz mechas com o Roma e meu cabelo está impecável, tá um loiro super hidratado, não ressecou nada. Atendimento excelente como de costume, voltarei sempre!"
22. Maria A. · 2 anos atrás · ★★★★★
   "Foi tudo incrível, desde o atendimento no WhatsApp que foi super ágil ao atendimento na recepção, a estrutura do Beauty Artisan é demais, me encantou em cada detalhe. O Nik foi super atencioso, me ajudou muito na escolha do corte e superou todas as minhas expectativas, com certeza retornarei ao Beauty Artisan."
23. Luiza L. · 3 anos atrás · ★★★★★
   "Salão maravilhoso, desde o atendimento, espaço, profissionais, a todos os serviços. Faço mechas com Roma que arrasa no trabalho que faz, impecável. Profissional super atencioso, sincero, que conversa com a cliente e consegue entender e entregar aquilo que ela deseja!"
24. Caiane P. · Editado 3 anos atrás · ★★★★★
   "Esse lugar é incrível! Sofisticado e super divertido. Amo os profissionais, transformaram minha relação com salão pelo seu atendimento humanizado. As técnicas são incríveis, para corte, mechas, unhas, tratamentos capilares e sobrancelha! Super recomendo"
25. Nicole R. · 2 anos atrás · ★★★★★
   "Busquei o salão pelo Google para fazer luzes pois sou nova na cidade. Encontrei o Sam Flores e fui muito bem atendida por ele, que entendeu bem o meu desejo.
   Super indico o salão e o Sam e a Paloma."
26. Teresagod · 2 anos atrás · ★★★★★
   "Indico de olhos fechados! Todos os profissionais são muito capacitados e corretos. Indicam o que você realmente precisa e contra-indicam procedimentos se eles tem potencial de causar algum prejuízo. São atenciosos, sempre escutam o cliente! E a gente sai maravilhosa do salão! Hahaha"
27. Marielly A. · 3 anos atrás · ★★★★★
   "Ambiente impecável, excelente atendimento. Profissionais super dedicados, o Sam além de simpático traz um trabalho incrível, meu cabelo ficou surreal, ganhou meu coração!"
28. Juliana D. · 3 anos atrás · ★★★★★
   "Além do espaço que ficou simplesmente maravilhoso, o Beauty Artisan concentrou em um mesmo lugar todos os profissionais que confio de olhos fechados! Ah! E ser pet friendly fez o salão ganhar ainda mais o meu coração. Super recomendo!"
29. Ana L. · 3 anos atrás · ★★★★★
   "O ambiente é lindo todos muito simpáticos mais o Sam tem um energia surreal, eu confio no profissional Sam de olhos fechados!! Se eu faria meu cabelo novamente com ele ?? Com toda certeza possível!!"
30. Mariana S. · 10 meses atrás · ★★★★★
   "Adorei tudo, ótimo atendimento, excelente profissional. Serviço de qualidade mesmo."
