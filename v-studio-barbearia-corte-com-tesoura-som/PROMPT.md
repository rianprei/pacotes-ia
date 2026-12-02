# Tarefa: criar o site de 1 página da V. Studio Barbearia - Corte com tesoura - (somente agendamento, via Whatsapp)

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "V. Studio Barbearia - Corte com tesoura - (somente agendamento, via Whatsapp)" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 137 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548996371704?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (137) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/V.+Studio+Barbearia+-+Corte+com+tesoura+-+%28somente+agendamento,+via+Whatsapp%29/data=!4m7!3m6!1s0x95273710eca8bfb3:0xdccfff540e25b156!8m2!3d-27.6004034!4d-48.6199176!16s%2Fg%2F11mcj9kk30!19sChIJs7-o7BA3J5URVrElDlT_z9w
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>V. Studio Barbearia - Corte com tesoura - (somente agendamento, via Whatsapp) — Barbearia em Kobrasol</title>, e tags Open Graph:
    og:title = "V. Studio Barbearia - Corte com tesoura - (somente agendamento, via Whatsapp) — Barbearia em Kobrasol"
    og:description = "5,0 estrelas no Google com 137 avaliações. Kobrasol, São José."
    og:image = "https://v-studio-barbearia-corte-com-tesoura-som.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://v-studio-barbearia-corte-com-tesoura-som.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da V. Studio Barbearia - Corte com tesoura - (somente agendamento, via Whatsapp) com letreiro", "Corte degradê feito na V. Studio Barbearia - Corte com tesoura - (somente agendamento, via Whatsapp)"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: V. Studio Barbearia - Corte com tesoura - (somente agendamento, via Whatsapp)
- Tipo: Barbearia
- Endereço: R. Joaquim Manoel Sarmento, 75 - Kobrasol, São José - SC, 88102-440
- Bairro / cidade: Kobrasol / São José - SC
- Telefone: 048996371704
- Link do WhatsApp (usar nos botões): https://wa.me/5548996371704?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (137 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/V.+Studio+Barbearia+-+Corte+com+tesoura+-+%28somente+agendamento,+via+Whatsapp%29/data=!4m7!3m6!1s0x95273710eca8bfb3:0xdccfff540e25b156!8m2!3d-27.6004034!4d-48.6199176!16s%2Fg%2F11mcj9kk30!19sChIJs7-o7BA3J5URVrElDlT_z9w
- Instagram: não tem (não mostrar)
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: 11:00–19:30
- terça-feira: 09:00–21:30
- quarta-feira: 09:00–21:30
- quinta-feira: 09:00–19:30
- sexta-feira: 09:00–21:30
- sábado: Fechado
- domingo: Fechado

### Fotos enviadas (pasta fotos/) — 7 fotos postadas pelo próprio estabelecimento
- fotos/01.jpg
- fotos/02.jpg
- fotos/03.jpg
- fotos/04.jpg
- fotos/05.jpg
- fotos/06.jpg
- fotos/07.jpg

### AVALIAÇÕES PARA O SITE (47 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Enzo P. · um ano atrás · ★★★★★
   "- Excelente atendimento.
   - Agendamento Flexível.
   - Ambiente confortável e agradável.
   - Preço acessível e competitivo
   
   Particularmente como sou um cliente em busca de cortes na tesoura, o V.Studio entrega um serviço exemplar em serviços de barbearia. Em suma, quem busca um bom corte na tesoura ou até uma barba bem aparada está indo para o local certo!"
2. Tiago K. · 2 meses atrás · ★★★★★
   "Excelente barbeiro, entende exatamente o que o cliente deseja e executa o corte com maestria. Atendimento de qualidade e resultado impecavel. Recomendo muito!"
3. Luccas O. · um ano atrás · ★★★★★
   "Eu e meu filho vamos na barbearia do Victor. O atendimento é sensacional. Super paciente com meu pequeno e sempre atende às expectativas do corte. Indico de olhos fechados."
4. Marcos R. · 4 meses atrás · ★★★★★
   "Ambiente privado, aconchegante, com vinel de profissionalismo incrível.
   Indico muito, cuidado com a higiene, e com o desejo do cliente que vi poucas vezes.
   Muito obrigado"
5. Douglas G. · 10 meses atrás · ★★★★★
   "Profissional excelente, passa confiança, tem muito tempo que não me sinto bonito logo após o corte, sempre tiram demais, ou deixam o cabelo torto totalmente desconexo com o rosto.
   
   Ambiente climatizado e extremamente aconchegante, preço competitivo.
   
   Quem está em dúvida pode ir sem medo!!!"
6. Heverton A. · 9 meses atrás · ★★★★★
   "Há anos corto o cabelo aqui e o resultado é sempre muito satisfatório. O Victor é uma pessoa detalhista, competente e do bem.  Se pudesse daria mais estrelas."
7. Julio K. · um ano atrás · ★★★★★
   "OVictor é um ótimo profissional! Atendimento impecável, muito cuidadoso com cada detalhe e sempre entrega exatamente o que eu peço. Ambiente agradável, conversa boa e resultado excelente. Recomendo de olhos fechados!"
8. Adriene S. · um ano atrás · ★★★★★
   "Ótimo profissional!!!
   Os meus gêmeos cortam os cabelos com o Vitor há 10 anos!!
   Sempre muito atencioso e o trabalho impecável!!"
9. André R. · um ano atrás · ★★★★★
   "Profissional sensacional.
   Preza pelo atendimento cordial, pontualidade e sempre entrega um ótimo trabalho. Sou cliente há 5 anos e não troco!"
10. Roberto N. · um ano atrás · ★★★★★
   "Victor é excelente! Ninguém acertava o corte de cabelo do meu filho até conhecer o trabalho do Victor. Agora somos freguês! Recomendo a todos!"
11. Kelvin L. · um ano atrás · ★★★★★
   "O Victor é meu barbeiro há mais de 5 anos. Excelente como profissional e como pessoa. Sempre minucioso e detalhista em seu trabalho. 5 estrelas ainda é pouco para esse fera!"
12. Diego R. · um ano atrás · ★★★★★
   "O Victor manda muito bem! Corte sempre perfeito, atendimento top e vibe tranquila. Barbeiro de confiança - recomendo demais!"
13. ALLYSON M. · um ano atrás · ★★★★★
   "Recomendo muito!!! Corto com o Victor desde 2016, ele é um profissional sensacional, extremamente cuidadoso, diria até meticuloso. O atendimento é excelente, organizado, a conversa é boa. A barbearia é completa e o atendimento é exclusivo, extremamente regrado com horários, sem atrasos."
14. Lucas P. · um ano atrás · ★★★★★
   "Corto o cabelo/barba com o Victor a pouco tempo, mas já virei cliente, pessoa sensacional e serviço impecável !"
15. Fábio H. · um ano atrás · ★★★★★
   "Super recomendo…
   Victor é meu personal hair a mais de 10 anos, profissional de altíssimo gabarito, ser humano acima da média, ambiente exclusivo e confortável feito para melhor me atender no meu momento!
   Sucesso 🚀"
16. Luiz N. · um ano atrás · ★★★★★
   "Ótimo ambiente, agradável, você se sente em casa
   O atendimento é excelente e o profissional é muito atencioso
   O resultado ficou exatamente como eu pedi e ainda te dá dicas do que ficaria melhor de acordo com seu estilo."
17. Ivacir M. · 10 meses atrás · ★★★★★
   "Mais de 10 anos cortando meu cabelo e barba. Sempre com excelência. Indico sem dúvida alguma."
18. Josue P. · Editado um ano atrás · ★★★★★
   "Sensacional o trabalho do Victor, me atende há mais de 2 anos, sempre com muito capricho e atendimento é impecável! Super recomendo, além de fácil estacionamento e contato direto com ele para marcar horário!"
19. Lucas L. · um ano atrás · ★★★★★
   "Conheço vários cabeleireiros em Floripa, mas o Victor acertou no meu cabelo, o cara é bom demais, o atendimento é ótimo, o lugar é confortável e muito aconchegante.
   Nota 10"
20. Carla B. · um ano atrás · ★★★★★
   "Victor tem um atendimento diferenciado, entende do tipo de cabelo, modelos de corte e até o formato da cabeça. Um profissional que entende o que o cliente quer fazer e se será possível tal corte.  🤗"
21. Lucas S. · um ano atrás · ★★★★★
   "Sou cliente a mais de 8 anos do Victor, excelente profissional, detalhista, tem ótimos produtos na barbearia também.
   Recomendo tanto que já indiquei para amigos que hoje são clientes também."
22. Rafael F. · um ano atrás · ★★★★★
   "Corto com o Victor tem mais de 8 anos já! Só ele mexe no meu cabelo, confio de olhos fechados. Sempre um bom papo, pontual, limpo e organizado!"
23. Lopes · um ano atrás · ★★★★★
   "E com muita satisfação que venho aqui de forma espontânea avaliar o Victor Cerutti, um profissional que sempre nos atendeu com muita elegância e sabedoria! Super indico, eu e meu filho somos eternamente gratos! Sucesso Vitaoooo pra cima!"
24. Israel A. · um ano atrás · ★★★★★
   "Além de um excelente profissional, o atendimento é de primeira! Dá gosto ser cliente. Voltarei sempre!"
25. Samuel F. · um ano atrás · ★★★★★
   "Corto cabelo com o Victor desde 2017. Um profissional incrível. Atende com atenção, respeito, profissionalismo e muito conhecimento. Recomendo pra todo mundo que conheço."
26. Manoel S. · um ano atrás · ★★★★★
   "O local é maravilhoso, pontual no horário 100% , atendimento especial,  gostei muito do corte de cabelo e da barba."
27. João B. · um ano atrás · ★★★★★
   "Excelente profissional, tudo no capricho.. Além de ter o dom do corte, o local está sempre muito limpo e organizado."
28. Tiago S. · um ano atrás · ★★★★★
   "Qualidade do início ao acabamento do corte, ambiente agradável e climatizado.
   Não troco de profissional a quase 10 anos e indico o Victor de olhos fechados. Pode confiar!"
29. Mayra T. · um ano atrás · ★★★★★
   "Meu filho corta com Victor desde os 10 meses, agora ele está com 3anos. Não trocamos por nada. E meu filho ama!"
30. Clayton L. · um ano atrás · ★★★★★
   "Atendimento diferenciado, ambiente aconchegante tudo acompanhado de um profissional muito competente.
   Sou cliente a mais de 5 anos e recomendo ."
