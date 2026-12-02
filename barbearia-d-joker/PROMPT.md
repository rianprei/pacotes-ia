# Tarefa: criar o site de 1 página da Barbearia D' Joker

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Barbearia D' Joker" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "4,7 no Google · 125 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548991633715?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (125) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Barbearia+D%27+Joker/data=!4m7!3m6!1s0x95274c3e54da8161:0x111801275baa9419!8m2!3d-27.5109978!4d-48.6564047!16s%2Fg%2F11g69g8pdl!19sChIJYYHaVD5MJ5URGZSqWycBGBE
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Barbearia D' Joker — Barbearia em Rio Caveiras</title>, e tags Open Graph:
    og:title = "Barbearia D' Joker — Barbearia em Rio Caveiras"
    og:description = "4,7 estrelas no Google com 125 avaliações. Rio Caveiras, Biguaçu."
    og:image = "https://barbearia-d-joker.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://barbearia-d-joker.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Barbearia D' Joker com letreiro", "Corte degradê feito na Barbearia D' Joker"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Barbearia D' Joker
- Tipo: Barbearia
- Endereço: R. Quintino Bocaiúva, 1553 - Rio Caveiras, Biguaçu - SC, 88160-000
- Bairro / cidade: Rio Caveiras / Biguaçu - SC
- Telefone: 048991633715
- Link do WhatsApp (usar nos botões): https://wa.me/5548991633715?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 4,7 (125 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Barbearia+D%27+Joker/data=!4m7!3m6!1s0x95274c3e54da8161:0x111801275baa9419!8m2!3d-27.5109978!4d-48.6564047!16s%2Fg%2F11g69g8pdl!19sChIJYYHaVD5MJ5URGZSqWycBGBE
- Instagram: https://www.instagram.com/djokerbarbearia/
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: 09:00–20:00
- terça-feira: 09:00–20:00
- quarta-feira: 09:00–20:00
- quinta-feira: 09:00–20:00
- sexta-feira: 09:00–20:00
- sábado: 09:00–17:00
- domingo: Fechado

### Fotos enviadas (pasta fotos/) — 7 fotos postadas pelo próprio estabelecimento
- fotos/01.jpg
- fotos/02.jpg
- fotos/03.jpg
- fotos/04.jpg
- fotos/05.jpg
- fotos/06.jpg
- fotos/07.jpg

### AVALIAÇÕES PARA O SITE (15 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Luiz J. · 4 anos atrás · ★★★★★
   "Top, ambiente totalmente diferente das de mais, atendimento muito bom, pessoal simpático e educado, bons profissionais!
   Recomendo!"
2. N3TT0 · 3 anos atrás · ★★★★★
   "O grande Michel e o Renatinho são feras , o  preço é bom, o local é bacana e tem um PS4 lá pra dar uma brincada enquanto espera.
   Show de bola recomendo!"
3. Gabriel · 3 anos atrás · ★★★★★
   "Ambiente incrível, profissionais qualificados para lhe atender e fazer o corte que você deseja. Não erraram o meu corte e fizeram da forma que eu pedi, adorei demais o local e irei voltar mais vezes, não me arrependo de ter ido cortar!"
4. Suzani M. · 7 anos atrás · ★★★★★
   "#Ótimo atendimento, ambiente muito aconchegante, profissionais qualificados, estacionamento..."
5. Walter P. · 5 anos atrás · ★★★★★
   "Gostei muito do atendimento dos rapazes. Vale apena! Recomendo fazerem uma visita e ver os serviços oferecidos. Materiais de primeira!!"
6. Alexandra A. · 4 anos atrás · ★★★★★
   "Equipe profissionais ao extremo. Super recomendo essa galera, pois eles são tops!!!"
7. Lucas P. · 2 anos atrás · ★★★★★
   "Serviço de qualidade, espaço com mesa de sinuca, Playstation 4, violão pra tocar só pra aproveitar enquanto aguarda a vez"
8. Filype S. · 4 anos atrás · ★★★★★
   "Com certeza,ganharam mais 2 clientes, ambiente super top, atendimento top! Super recomendado! Sucesso sempre!"
9. Dayana E. · 9 anos atrás · ★★★★★
   "Excelente, recomendo ;) lugar top. Excelente ambiente e profissionais competentíssimo ."
10. Tyago A. · 5 anos atrás · ★★★★★
   "Bons profissionais, gentis e acolhedores. Ambiente confortável e conta com game pros clientes"
11. Nelson M. · 9 anos atrás · ★★★★★
   "Ambiente aconchegante e profissionais a disposição para dar aquele trato no seu visual."
12. Douglas H. · 6 anos atrás · ★★★★★
   "Ótimo ambiente e muito completo, barbeiros profissionais que tomam todos os cuidados necessários"
13. Edgard E. · Editado 9 anos atrás · ★★★★★
   "Local Top, pessoal animado, super aconchegante, requintado e ótimos profissionais."
14. Leandro S. · 8 anos atrás · ★★★★★
   "A melhor barbearia da cidade, ótimo atendimento profissionais altamente qualificados, lugar top"
15. Mateus X. · 4 anos atrás · ★★★★★
   "A melhor barbearia de Biguaçu, ambiente muito aconchegante, ótimo atendimento, e o corte melhor ainda"
