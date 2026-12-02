# Tarefa: criar o site de 1 página da BARBEARIA SOUZA LTDA 1997.

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "BARBEARIA SOUZA LTDA 1997." (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "4,8 no Google · 200 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548999977665?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (200) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/BARBEARIA+SOUZA+LTDA+1997./data=!4m7!3m6!1s0x952749a28d7daad9:0xe16be033531365af!8m2!3d-27.5650327!4d-48.6177231!16s%2Fg%2F11bzwmlfm9!19sChIJ2ap9jaJJJ5URr2UTUzPga-E
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>BARBEARIA SOUZA LTDA 1997. — Barbearia em Jardim Cidade de Florianopolis</title>, e tags Open Graph:
    og:title = "BARBEARIA SOUZA LTDA 1997. — Barbearia em Jardim Cidade de Florianopolis"
    og:description = "4,8 estrelas no Google com 200 avaliações. Jardim Cidade de Florianopolis, São José."
    og:image = "https://barbearia-souza-ltda-1997.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://barbearia-souza-ltda-1997.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da BARBEARIA SOUZA LTDA 1997. com letreiro", "Corte degradê feito na BARBEARIA SOUZA LTDA 1997."), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: BARBEARIA SOUZA LTDA 1997.
- Tipo: Barbearia
- Endereço: BARBEARIA SOUZA - R. Padre Justino Cortegens, 395 - Lj 5 - Jardim Cidade de Florianopolis, São José - SC, 88111-150
- Bairro / cidade: Jardim Cidade de Florianopolis / São José - SC
- Telefone: 048999977665
- Link do WhatsApp (usar nos botões): https://wa.me/5548999977665?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 4,8 (200 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/BARBEARIA+SOUZA+LTDA+1997./data=!4m7!3m6!1s0x952749a28d7daad9:0xe16be033531365af!8m2!3d-27.5650327!4d-48.6177231!16s%2Fg%2F11bzwmlfm9!19sChIJ2ap9jaJJJ5URr2UTUzPga-E
- Instagram: não tem (não mostrar)
- Serviços listados no Google: cashbarber.com.br

### Horários (segunda a domingo)
- segunda-feira: 08:15–20:00
- terça-feira: 08:15–20:00
- quarta-feira: 08:15–20:00
- quinta-feira: 08:15–20:00
- sexta-feira: 08:15–20:00
- sábado: 08:15–18:00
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

### AVALIAÇÕES PARA O SITE (32 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Thiago L. · 2 semanas atrás · ★★★★★
   "Serviço excelente, proficionais capacitados, me explicaram sobre modelos de barba, o que combinava com meu rosto e fomras de ir evoluindo o perfil que gostaria.
   Assinei o plano mensal básico, corte e barba de segunda a quarta, fiquei muito satisfeito com o atendimento."
2. Renato · Editado 6 dias atrás · ★★★★★
   "Atendimento,  ambiente, serviços prestados de altíssima qualidade,  tudo isso com valores competitivos, são diferenciados..  Parabéns a toda a equipe !!"
3. Dogao F. · 2 meses atrás · ★★★★★
   "Excelente barbearia! Profissionais extremamente competentes, atenciosos e cuidadosos com cada detalhe. O ambiente é agradável, familiar e, ao mesmo tempo, muito profissional. Dá para perceber o compromisso com a qualidade e o bom atendimento. Recomendo de olhos fechados!"
4. Rubens C. · 3 meses atrás · ★★★★★
   "Excelente profissional eu recomendo. A muito tempo que sou cliente da barbearia Souza. E são uma equipe muito educados e boms profissional. Obrigado pelo carinho. Um bom trabalho a todos.. que Deus abençoe vcs e a nós também"
5. FERNANDO C. · 2 semanas atrás · ★★★★★
   "Excelentes profissionais, equipamentos, salão e clima das conversas sempre agradáveis. Estão de parabéns"
6. João G. · 3 meses atrás · ★★★★★
   "o atendimento de vocês é muito bom e  de muita qualidade. Sem contar os barbeiro que fazem um trabalho exemplar e são muito educados e só tenho agradecer pela atenção só um altista e as vezes falo demais  eles são muito legais e  um ambiente famíliar e agradável recomendo"
7. Isabel L. · 2 meses atrás · ★★★★★
   "Atendimento maravilhoso e serviço impecável! Só levo meu filho lá ♡ atencioso nos mínimos detalhes!"
8. Guilherme S. · 2 meses atrás · ★★★★★
   "Sou cliente a anos da Barberia, todos os profissionais atendem muito bem. Ambiente familiar, cafézinho de qualidade e tem um plano mensal que é a cereja do bolo."
9. Paulo S. · 2 meses atrás · ★★★★★
   "Eu sou um frequentador assíduo da Barbearia Souza que além de ter excelentes profissionais temos ali grandes amigos. É muito bom estar naquele local."
10. Roberto I. · 2 meses atrás · ★★★★★
   "Só corto meu cabelo aqui, excelentes profissionais. É bom fazer agendamento pelo app cashbarber. São pontuais."
11. Fernando A. · 7 meses atrás · ★★★★★
   "Fui hoje pela primeira vez e já virei cliente! Atendimento excelente, ambiente aconchegante e muito confortável,  você realmente se sente à vontade.
   O Souza, proprietário, acertou de primeira no corte, extremamente bem feito. Dá pra ver o capricho e a experiência.
   Outro diferencial são as cadeiras com massageador de lombar, que deixam a experiência ainda melhor.
   Super recomendo!"
12. Felipe C. · 3 meses atrás · ★★★★★
   "Excelentes profissionais, muito atenciosos, ambiente climatizado, muito bacana, corte legal."
13. Rodrigo G. · um ano atrás · ★★★★★
   "Excelente ambiente, grandes profissionais uma grande recepção pelos profissionais vc se sente bem à vontade super indico mensalidade no precinho agradável"
14. Elias C. · Editado um mês atrás · ★★★★★
   "Lugar muito bom com ótimo atendimento. Material e esquipamentos de primeira , e ainda tem poltronas com massagem."
15. Marcio G. · 2 anos atrás · ★★★★★
   "Melhor barbearia um grande amigo grandes barbeiros sempre com um cafezinho grátis internet grátis sempre cortamos o cabelo vendo o filme que escolhemos cadeiras qnd ligadas relacha a gente estacionamento essa barbearia e uma familia unida a 27 anos não é 27 dias BARBEARIA SOUZA em frente RESTAURANTE BARRIGA VERDE parabens a vcs galera vcs sao os meus BARBEIROS"
16. MAX N. · 2 anos atrás · ★★★★★
   "Atendimento espetacular, ambiente agradável, bom papo, preço justo, e são excelentes profissionais. Eu recomendo. Parabéns a família"
17. Layon M. · um ano atrás · ★★★★★
   "Atendimento muito bom, cortes bem caprichados, são experientes no assunto, até cadeira de massagem e preço bom demais na assinatura"
18. Marcio A. · Editado 3 anos atrás · ★★★★★
   "OLHA PESSOAS A BARBEARIA SOUZA TEM EM TORNO DE 10 BARBEARIAS AO REDOR MAIS A BARBEARIA SOUZA JA FREQUENTO A MAIS 15 ANOS E CADA VEZ MELHOR E DIGO AINDA TEM AQUELE CAFEZINHO PARA OS CLIENTES QUE E MUITO BOM E AGORA VC CORTA O CABELO COM A MAIS NOVA CADEIRA COM MASSAGENS E MUITO BOM PASSEM LA GALERA PARABENS SOUZA A 25 ANOS EM BARREIROS EM FRENTE O RESTAURANTE BARRIGA VERDE PARABENS"
19. Mauricio C. · 2 anos atrás · ★★★★★
   "A melhor barbearia de barreiros e da cidade. Atendimento especial, tanto o Souza quanto os filhos(Daniel e João) são excelentes profissionais.
   Corto meu cabelo com eles a anos, e sempre fiquei satisfeito. O preço é muito bom também. Estão a muitos anos na estrada e eu assino embaixo. The best!!!
   Parabéns meninos."
20. Kleber B. · 2 anos atrás · ★★★★★
   "Top demais sou cliente desde 2004... E não troco por outro. Atendimento de excelência, ambiente familiar"
21. Jaison F. · Editado 2 anos atrás · ★★★★★
   "Ótimo atendimento, serviço de qualidade, um ambiente familiar.
   Recomendo muito, o Souza e seus filhos são top."
22. Anderson A. · 2 anos atrás · ★★★★★
   "Atendimento top!!! Família Souza especial, parabéns pelo trabalho, super indico. Grande abraço"
23. Wagner L. · 2 anos atrás · ★★★★★
   "Bons profissionais, ambiente familiar de tranquilidade e de paz. Parabéns pelo profissionalismo de vocês. Deus continue abençoando grandemente vocês, em nome de Jesus Cristo."
24. Eduardo E. · um ano atrás · ★★★★★
   "Atendimento excelente! Super recomendo a barbearia, assinem sem medo! Profissionais excelentes."
25. Fabricio A. · 2 anos atrás · ★★★★★
   "Excelentes profissionais, talentosos e atenciosos. Ambiente familiar e preço justo."
26. Manoel F. · Editado 2 anos atrás · ★★★★★
   "Bem localizado. Ambiente descontraído com puro profissionalismo. Atenção total aos clientes. Recomendo."
27. Geovani B. · 3 anos atrás · ★★★★★
   "Exelente Atendimento ambiente familiar! Preço bom! Super indico aos meus amigos!"
28. Junior · Editado 2 anos atrás · ★★★★★
   "Profissional qualificado, correto, ótimo atendimento. Sou cliente a mais de 20 anos."
29. Charles · 2 anos atrás · ★★★★★
   "Souza é o cara!!! Além de cabeleireiro é músico, profissional, parabéns pelos anos de atendimento."
30. Eduardo O. · Editado 2 anos atrás · ★★★★★
   "Atendimento personalizado, barbeiros experientes, atualizados e capacitados.
   Super recomendo"
