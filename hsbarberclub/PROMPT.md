# Tarefa: criar o site de 1 página da Hsbarberclub

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Hsbarberclub" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 106 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548988341011?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (106) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Hsbarberclub/data=!4m7!3m6!1s0x952735d4ba9872cd:0xf33d6324d22c96e0!8m2!3d-27.6479537!4d-48.7132536!16s%2Fg%2F11zc42nd6v!19sChIJzXKYutQ1J5UR4JYs0iRjPfM
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Hsbarberclub — Barbearia em Bela Vista</title>, e tags Open Graph:
    og:title = "Hsbarberclub — Barbearia em Bela Vista"
    og:description = "5,0 estrelas no Google com 106 avaliações. Bela Vista, Palhoça."
    og:image = "https://hsbarberclub.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://hsbarberclub.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Hsbarberclub com letreiro", "Corte degradê feito na Hsbarberclub"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Hsbarberclub
- Tipo: Barbearia
- Endereço: Av. Paulo Roberto Vidal, 2504 - Vale Verde - Bela Vista, Palhoça - SC, 88132-373
- Bairro / cidade: Bela Vista / Palhoça - SC
- Telefone: 048988341011
- Link do WhatsApp (usar nos botões): https://wa.me/5548988341011?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (106 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Hsbarberclub/data=!4m7!3m6!1s0x952735d4ba9872cd:0xf33d6324d22c96e0!8m2!3d-27.6479537!4d-48.7132536!16s%2Fg%2F11zc42nd6v!19sChIJzXKYutQ1J5UR4JYs0iRjPfM
- Instagram: não tem (não mostrar)
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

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

### AVALIAÇÕES PARA O SITE (14 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Gabriel G. · 3 meses atrás · ★★★★★
   "Local muito arrumado e aconchegante, profissionais capacitados, gente boa, irei retornar mais vezes"
2. Gabriel F. · 3 meses atrás · ★★★★★
   "Melhor barbearia que eu ja frequentei, ambiente agradável, recepção carismática e os barbeiros são gente boa e práticos no corte. Fora que os atendimentos são com horário marcado no aplicativo facilitando muito os agendamentos. Recomendo para todos!"
3. Daniel C. · 3 meses atrás · ★★★★★
   "fantástico, venho aqui direto e já tive várias mudanças aqui dentro, fora que as conversas aqui dentro são top, um lugar pensado para o cliente, muita qualidade o ambiente, recomendo para todos"
4. Christoffer S. · 3 meses atrás · ★★★★★
   "Atendimento de excelência, ambiente leve não dá vontade de sair, qualidade desde a recepção até a hora do corte."
5. Jeferson G. · 3 meses atrás · ★★★★★
   "Atendimento diferenciado, a equipe da HS está de parabéns 👏🏼👏🏼 corte de cabelo e barba exatamente do jeito que eu queria. Super indico a todos!!"
6. Leonardo M. · 3 meses atrás · ★★★★★
   "Atendimento muito bom, preços justos pelo corte e ambiente muito agradável para esperar e conversar."
7. Henrique J. · 3 meses atrás · ★★★★★
   "Experiência excelente! Atendimento de primeira, ambiente muito agradável e, principalmente, um trabalho caprichado. Dá pra perceber o cuidado em cada detalhe e a preocupação em deixar o cliente satisfeito. Com certeza recomendo a barbearia e voltarei mais vezes! 💈🔥"
8. João R. · 3 meses atrás · ★★★★★
   "a melhor barbearia que eu ja cortei o cabelo, atendimento totalmente ótimo, são excepcionais e a qualidade nem se fala, indico pra todo mund. De longe a melhor barbearia que eu conheço e todo o bairro concorda"
9. Eric J. · 3 meses atrás · ★★★★★
   "Atendimento excelente, ambiente confortável e estão sempre inovando. Créditos ao barbeiro gu"
10. Eduardo S. · 3 meses atrás · ★★★★★
   "Ambiente acolhedor e profissionais preparados realmente para mudar sua auto estima, recomento muito!! 🚀"
11. ReCoil P. · 3 meses atrás · ★★★★★
   "É muito bom estar em um ambiente como esse.
   Agradável!
   Organizando!
   E o atendimento impecável."
12. Rudyard A. · 3 meses atrás · ★★★★★
   "A melhor do bairro, sistema de assinatura que facilita nossa vida e o dia dar aquele tapa! Parabéns rapaziada!"
13. Jonathan C. · 3 meses atrás · ★★★★★
   "Ótima barbearia! Atendimento de qualidade, serviço bem feito e ambiente muito agradável."
14. Tonny M. · 3 meses atrás · ★★★★★
   "Todos os barbeiros muito competentes mas o corte do Hassan é insano, o cara sabe fazer o que vc pedir, sempre procuro alguém que saiba cortar cabelo crespo e o cara deixa tudo na régua, fora os tratamentos capilares e o vaporizador para fazer a barba! Melhor barbearia da cidade sem dúvida!"
