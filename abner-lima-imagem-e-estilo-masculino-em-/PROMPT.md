# Tarefa: criar o site de 1 página da Abner Lima - Imagem e Estilo Masculino em Palhoça, Pedra Branca

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Abner Lima - Imagem e Estilo Masculino em Palhoça, Pedra Branca" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 66 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548984022044?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (66) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Abner+Lima+-+Imagem+e+Estilo+Masculino+em+Palho%C3%A7a,+Pedra+Branca/data=!4m7!3m6!1s0x952735801a54c6c3:0x8be667e5043d0564!8m2!3d-27.6223218!4d-48.676926!16s%2Fg%2F11ymjj0dnd!19sChIJw8ZUGoA1J5URZAU9BOVn5os
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Abner Lima - Imagem e Estilo Masculino em Palhoça, Pedra Branca — Barbearia em Pedra Branca</title>, e tags Open Graph:
    og:title = "Abner Lima - Imagem e Estilo Masculino em Palhoça, Pedra Branca — Barbearia em Pedra Branca"
    og:description = "5,0 estrelas no Google com 66 avaliações. Pedra Branca, Palhoça."
    og:image = "https://abner-lima-imagem-e-estilo-masculino-em-.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://abner-lima-imagem-e-estilo-masculino-em-.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Abner Lima - Imagem e Estilo Masculino em Palhoça, Pedra Branca com letreiro", "Corte degradê feito na Abner Lima - Imagem e Estilo Masculino em Palhoça, Pedra Branca"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Abner Lima - Imagem e Estilo Masculino em Palhoça, Pedra Branca
- Tipo: Barbearia
- Endereço: Edifício Atrium Office - R. Jair Hamms, 38 - Sl 309B - Pedra Branca, Palhoça - SC, 88137-084
- Bairro / cidade: Pedra Branca / Palhoça - SC
- Telefone: 048984022044
- Link do WhatsApp (usar nos botões): https://wa.me/5548984022044?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (66 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Abner+Lima+-+Imagem+e+Estilo+Masculino+em+Palho%C3%A7a,+Pedra+Branca/data=!4m7!3m6!1s0x952735801a54c6c3:0x8be667e5043d0564!8m2!3d-27.6223218!4d-48.676926!16s%2Fg%2F11ymjj0dnd!19sChIJw8ZUGoA1J5URZAU9BOVn5os
- Instagram: não tem (não mostrar)
- Serviços listados no Google: wa.me

### Horários (segunda a domingo)
- segunda-feira: 09:00–19:00
- terça-feira: 09:00–19:00
- quarta-feira: 09:00–19:00
- quinta-feira: 09:00–19:00
- sexta-feira: 09:00–19:00
- sábado: 08:00–13:00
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

### AVALIAÇÕES PARA O SITE (25 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Wheslyane C. · uma semana atrás · ★★★★★
   "​"Mais do que um corte de cabelo ou barba, aqui existe cuidado de verdade com a identidade de cada cliente. Tenho um carinho imenso pelo seu trabalho e pela sua dedicação. Se você ainda não viveu essa experiência de visagismo, vá e sinta a diferença."
2. Adilson G. · 3 meses atrás · ★★★★★
   "Excelente atendimento ! Serviço de muita qualidade, capricho em cada detalhe e um resultado impecável. Dá para perceber o profissionalismo e a atenção que ele coloca no trabalho. Com certeza recomendo e voltarei mais vezes!"
3. Marcelo E. · 3 meses atrás · ★★★★★
   "Sou cliente há 4 anos do Abner. O atendimento é sempre impecável, o Resutlado sempre acima da média.
   
   E o espaço é muito aconchegante e de bom gosto.
   
   Recomendo"
4. DOM T. · 2 meses atrás · ★★★★★
   "Atendimento é excelente, o Abner tem todo cuidado personalizado para deixar o visual como a gente quer, sou cliente a mais de um ano e indico para quem busca um resultado diferenciado."
5. Vanderlei P. · 2 meses atrás · ★★★★★
   "Excelente profissional! Trabalho impecável, muito caprichoso e atento aos detalhes. Resultado incrível! 👏🏻✂️"
6. Franthescolly M. · 2 meses atrás · ★★★★★
   "Corto com o Abner há mais de 3 anos e a qualidade é sempre a mesma: excelente! Profissional muito competente, caprichoso e mantém um padrão incrível em todos os cortes. Recomendo muito!"
7. Guilherme M. · 3 meses atrás · ★★★★★
   "Atendimento excepcional, o Abner é um excelente profissional. Conheci através de indicação e me surpreendi com o resultado, recomendo muito"
8. Felippe H. · 3 meses atrás · ★★★★★
   "Sempre impecável o atendimento e a bela execução do trabalho do Abner! Manda muito bem!!! Não troco por nada."
9. André D. · 3 meses atrás · ★★★★★
   "Abner é um excelente profissional, atualizado e muito atencioso, gente boa demais. Indico de olhos fechados !"
10. Rafael O. · 3 meses atrás · ★★★★★
   "O Abner é altamente qualificado e oferece um serviço de alto padrão, além do atendimento excepcional."
11. Everson O. · 3 meses atrás · ★★★★★
   "Trabalho extraordinário, o Abner e sua esposa são de uma simpatia maravilhosa…Sem dúvida a melhor escolha dentre os profissionais do ramo"
12. Filipe L. · 2 meses atrás · ★★★★★
   "Abner é sem dúvidas um dos melhores barbeiros da grande Floripa. O serviço é de altíssimo nível, com sala reservada, sem atrasos, com dedicação aos detalhes. Recomendo."
13. Guilherme H. · 2 meses atrás · ★★★★★
   "O Abner é meu barbeiro há mais de três anos. Sempre alto astral, caprichoso e perfeccionista, atento a cada detalhe... e o resultado é sempre excepcional.
   Além de um excelente profissional, é uma pessoa incrível, daquelas que viram amigo de verdade. Inclusive, foi ele quem me arrumou no dia do meu casamento, um dos momentos mais importantes da minha vida."
14. Maiki C. · 6 meses atrás · ★★★★★
   "Simplesmente O MELHOR PROFISSIONAL DA REGIÃO! Atendimento incomparável e serviço impecável!"
15. Felipe V. · um ano atrás · ★★★★★
   "Excelente atendimento!
   Ótimo ambiente!
   Abner extremamente profissional, voltarei mais vezes"
16. Gabriel S. · 6 meses atrás · ★★★★★
   "Experiência exclusiva! Além do atendimento de ponta, o ambiente é algo único. O espaço é moderno, elegante e de extremo bom gosto. Serviço de ponta!"
17. LipeReproduções · 11 meses atrás · ★★★★★
   "Experiência excelente! A barbearia tem um ambiente  moderno e confortável. O atendimento foi nota 10 desde a chegada. O corte ficou exatamente como eu queria, com um acabamento impecável. Com certeza virou meu lugar de confiança. Recomendo demais!"
18. Christian A. · 11 meses atrás · ★★★★★
   "Profissional muito habilidoso e cordial, sempre um corte perfeito e da maneira que gosto, assim como a barba. O ambiente também é bem preparado e agradável."
19. GVBIT · 10 meses atrás · ★★★★★
   "Atendimento de excelência, desde a recepção até a consulta. Profissional de amplo conhecimento."
20. Victor P. · 11 meses atrás · ★★★★★
   "Sou fã do Abner! É meu visagista há bastante tempo e não abro mão. Atencioso e extremamente técnico. Recomendo!"
21. The C. · um ano atrás · ★★★★★
   "O melhor, sem comparação!!!
   Pode ir de olhos fechados que o mestre Abner não decepciona NUNCA!!"
22. Kleison V. · um ano atrás · ★★★★★
   "Um excelente espaço para o homem que procura cuidar da sua imagem com um profissional de alto nível"
23. Vitor E. · 11 meses atrás · ★★★★★
   "O Abner além ser ser um ser humano espetacular sabe muito bem entender a imagem que vc quer passar para seu público !!! O melhor da Palhoça e Pedra Branca"
24. Henrique S. · 10 meses atrás · ★★★★★
   "Surpreendente é a melhor palavra para descrever o atendimento e o profissionalismo. Em cada etapa do processo só tenho elogios a tecer. Obrigado Abner e Kedma pelo acolhimento. Desejo muita prosperidade a vocês! Voltarei!"
25. Felipe H. · um ano atrás · ★★★★★
   "Foi incrível! O trabalho do Abner é diferenciado e o novo espaço é muito bonito e acolhedor."
