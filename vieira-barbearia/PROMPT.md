# Tarefa: criar o site de 1 página da VIEIRA BARBEARIA

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "VIEIRA BARBEARIA" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 103 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548984585251?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (103) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/VIEIRA+BARBEARIA/data=!4m7!3m6!1s0x952735dc46f36385:0x1745799918b5ad0!8m2!3d-27.6390613!4d-48.6643185!16s%2Fg%2F11vz69l833!19sChIJhWPzRtw1J5UR0FqLkZlXdAE
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>VIEIRA BARBEARIA — Barbearia em Pte. do Imaruim</title>, e tags Open Graph:
    og:title = "VIEIRA BARBEARIA — Barbearia em Pte. do Imaruim"
    og:description = "5,0 estrelas no Google com 103 avaliações. Pte. do Imaruim, Palhoça."
    og:image = "https://vieira-barbearia.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://vieira-barbearia.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da VIEIRA BARBEARIA com letreiro", "Corte degradê feito na VIEIRA BARBEARIA"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: VIEIRA BARBEARIA
- Tipo: Barbearia
- Endereço: Av. Elza Lucchi, 227 - Pte. do Imaruim, Palhoça - SC, 88130-601
- Bairro / cidade: Pte. do Imaruim / Palhoça - SC
- Telefone: 048984585251
- Link do WhatsApp (usar nos botões): https://wa.me/5548984585251?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (103 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/VIEIRA+BARBEARIA/data=!4m7!3m6!1s0x952735dc46f36385:0x1745799918b5ad0!8m2!3d-27.6390613!4d-48.6643185!16s%2Fg%2F11vz69l833!19sChIJhWPzRtw1J5UR0FqLkZlXdAE
- Instagram: não tem (não mostrar)
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: Fechado
- terça-feira: 09:00–19:30
- quarta-feira: 09:00–19:30
- quinta-feira: 09:00–19:30
- sexta-feira: 09:00–19:30
- sábado: 09:00–13:00
- domingo: Fechado

### Fotos enviadas (pasta fotos/) — 6 fotos postadas pelo próprio estabelecimento
- fotos/01.jpg
- fotos/02.jpg
- fotos/03.jpg
- fotos/04.jpg
- fotos/05.jpg
- fotos/06.jpg

### AVALIAÇÕES PARA O SITE (30 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Denis S. · 10 meses atrás · ★★★★★
   "Excelente atendimento, lugar tranquilo, agradável e com ótimo profissionalismo.
   Bom estacionamento e um café perfeito."
2. André A. · 5 meses atrás · ★★★★★
   "Equipe top demais!!! Ambiente agradável, com excelentes profissionais… recomendo sempre!!!"
3. Deivid M. · um ano atrás · ★★★★★
   "Serviço de extrema qualidade, ambiente limpo e confortável.
   Recomendo fortemente e visito com frequência."
4. Messias R. · um ano atrás · ★★★★★
   "Simplesmente o melhor barbeiro! Atendimento impecável, profissional de verdade, caprichoso em cada detalhe e super atencioso. O corte ficou perfeito, EXATAMENTE como eu queria! Além disso, o ambiente é agradável, limpo e com uma vibe incrível. Dá pra ver que ele faz tudo com paixão e cuidado.
   Sem dúvida, virei cliente fiel. Recomendo de olhos fechados!"
5. César S. · 2 anos atrás · ★★★★★
   "ambiente agradável tranquilo
   espaço amplo bons profissionais
   pela manhã café de cortesia
   frigobar com muitas variedades de bebidas"
6. Mauricio F. · 2 anos atrás · ★★★★★
   "Melhor experiência, sou cliente a pouco mais de cinco anos, não troco por nada, vibe boa, simpatia,  profissionalismo, tudo perfeito.  De quebra tem estacionamento, vc marca a hs sem transtorno e ainda rola cafezinho e água.  Super indico."
7. Darlan M. · 2 anos atrás · ★★★★★
   "Sou cliente do Lucas da Barbearia Vieira há 6 anos e não poderia estar mais satisfeito! A estrutura do lugar é impecável, oferecendo um ambiente confortável e acolhedor. Além dos cortes e serviços de primeira, a resenha sempre é ótima, fazendo cada visita uma experiência agradável. Recomendo a todos que procuram qualidade e bom atendimento."
8. Valdori V. · Editado 2 anos atrás · ★★★★★
   "Sou pai do Lucas e uma de suas qualidades é ser perfeccionista portanto a qualidade do serviço pra ele tem que ser perfeito.e a Camila não fica atrás os dois são ótimos profissionais ."
9. Andre M. · 2 anos atrás · ★★★★★
   "Ambiente muito limpo, organizado e atendimento de qualidade sempre!
   Sempre corto cabelo e barba com a Camila, mas já cortei com Lucas e ele tbm manda muito bem,      recomendo a dupla! 🤘✂️🤝"
10. Patrick G. · 2 anos atrás · ★★★★★
   "Profissionais incríveis, ambiente super aconchegante, fazia tempo que eu não acertava meu corte, encontrei o lugar perfeito!! Super indico!!"
11. Murilo F. · 2 anos atrás · ★★★★★
   "Atendimento de excelência e habilidade que dispensa qualquer comentário, sou cliente há anos, extremamente satisfeito com a parceria com equipe Vieira Barbearia!"
12. Deywson S. · 2 anos atrás · ★★★★★
   "Profissionais excelentes, cuidam da nossa aparência, elevando a auto estima , ambiente confortável, agradável, música ambiente , serviço de café e bar simplesmente a melhor barbearia de Palhoça"
13. Lecian S. · 2 anos atrás · ★★★★★
   "Ambiente aconchegante e receptivo, atendimento do Lucas e da Camila nota 1000. Recomendo muito para quem busca uma barbearia com serviços e produtos de qualidade. Aqui me sinto em casa."
14. Willyan M. · 2 anos atrás · ★★★★★
   "Corto meu cabelo com Lucas a mais de três anos, profissional sério, perfeccionista que prima pela satisfação do cliente.
   Indico a barbearia de olhos fechados."
15. Kemerom B. · 2 anos atrás · ★★★★★
   "Serviço de qualidade, espaço extremamente aconchegante e atendimento de primeira, parabéns para Vieira Barbearia eu recomendo pra todos."
16. Felipe J. · 2 anos atrás · ★★★★★
   "Barbearia Vieira é nota 10, equipe 100%, atendimento excepcional, serviço de qualidade, recomendo a todos, pode comparecer que não tem erro, satisfação garantida 👏🏻👏🏻👏🏻"
17. Giovane N. · Editado 2 anos atrás · ★★★★★
   "Estacionamento é excelente e bem localizado.e profissional são excelentes e bem qualificado.Um local que você se sente bem. serviço são de alta qualidade e produtos bom ."
18. Luiz S. · Editado 2 anos atrás · ★★★★★
   "Excelente qualidade no serviço e atendimento. Normalmente faço cabelo e barba juntos, muito bom, recomendo."
19. RICARDO A. · 2 anos atrás · ★★★★★
   "Lucas é  um profissional competente e sabe atender de forma muito profissional seus clientes.  Além de ter sempre uma boa conversa."
20. Negócios S. · 2 anos atrás · ★★★★★
   "Com toda certeza a melhor barbearia de palhoça, excelente atendimento, trabalho bem feito , nunca erra no meu corte de barba e cabelo !!!!!"
21. Vitor L. · 2 anos atrás · ★★★★★
   "Corto meu cabelo com o Lucas a mais de 7 anos, foi o único que acertou meu redemoinho além de ser uma pessoas extensão carismática e engraçada"
22. Juliano E. · 2 anos atrás · ★★★★★
   "Barbearia com excelência no atendimento. Capricho e atenção aos detalhes. Lukinha e Camila são feras demais. Recomendo de olhos fechados."
23. Árion I. · 2 anos atrás · ★★★★★
   "Confiança total no Lucas e na empresa, trabalho impecável e super responsável com os horários agendados,  vamos juntos meu irmão 👊🏻🚀"
24. Lucimere V. · 2 anos atrás · ★★★★★
   "Um lugar aconchegante, confortável profissionais extremamente atencioso e simpáticos. Foi uma agradável experiência"
25. Tiago R. · Editado 2 anos atrás · ★★★★★
   "Muito boa !! Ambiente muito limpo e organizado, som ambiente de qualidade e profissionais excelentes"
26. Ruann R. · 2 anos atrás · ★★★★★
   "Barbearia muito aconchegante, bem equipada e com muita qualidade nos atendimentos.
   Corto com Lucas a anos e não troco"
27. Fernando C. · 2 anos atrás · ★★★★★
   "Lugar de fácil acesso, profissionais qualificados, ambiente aconchegante. Recomendo."
28. André T. · Editado 2 anos atrás · ★★★★★
   "Lugar super agradável, e tem o adicional de ter a melhor barbeira da grande Florianópolis que é a Camila 🌟"
29. Augusto B. · 2 anos atrás · ★★★★★
   "Melhor atendimento de palhoça, ambiente agradável e com muito respeito pelos clientes!"
30. Davi J. · 2 anos atrás · ★★★★★
   "Barbeiro espetacular, além de cortar muito bem, o tratamento é excelente com várias risadas"
