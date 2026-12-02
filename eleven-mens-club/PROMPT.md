# Tarefa: criar o site de 1 página da Eleven Mens Club

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Eleven Mens Club" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 66 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548984093048?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (66) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Eleven+Mens+Club/data=!4m7!3m6!1s0x9527357f04e2750b:0x8b627f856294b44d!8m2!3d-27.6404497!4d-48.6830288!16s%2Fg%2F11zfk5cxp3!19sChIJC3XiBH81J5URTbSUYoV_Yos
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Eleven Mens Club — Barbearia em Pagani</title>, e tags Open Graph:
    og:title = "Eleven Mens Club — Barbearia em Pagani"
    og:description = "5,0 estrelas no Google com 66 avaliações. Pagani, Palhoça."
    og:image = "https://eleven-mens-club.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://eleven-mens-club.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Eleven Mens Club com letreiro", "Corte degradê feito na Eleven Mens Club"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Eleven Mens Club
- Tipo: Barbearia
- Endereço: Av. Atílio Pedro Pagani, 1301 - Sala 03 - Pagani, Palhoça - SC, 88132-149
- Bairro / cidade: Pagani / Palhoça - SC
- Telefone: 048984093048
- Link do WhatsApp (usar nos botões): https://wa.me/5548984093048?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (66 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Eleven+Mens+Club/data=!4m7!3m6!1s0x9527357f04e2750b:0x8b627f856294b44d!8m2!3d-27.6404497!4d-48.6830288!16s%2Fg%2F11zfk5cxp3!19sChIJC3XiBH81J5URTbSUYoV_Yos
- Instagram: https://www.instagram.com/eleven_mens_club?igsi=aTd4a25seW15aTA4
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: 09:00–20:00
- terça-feira: 09:00–20:00
- quarta-feira: 09:00–20:00
- quinta-feira: 09:00–20:00
- sexta-feira: 09:00–20:00
- sábado: 08:00–18:00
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

### AVALIAÇÕES PARA O SITE (20 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Matheus S. · 2 semanas atrás · ★★★★★
   "Ambiente climatizado, serviços de qualidade, profissional Alisson é fera! Parabéns ao proprietário Juliano e sua esposa. Que Deus abençoe grandemente vocês!"
2. Ezequiel A. · 3 semanas atrás · ★★★★★
   "Excelente atendimento,  todos os profissionais educados e prestativos. Ambiente premium! Parabéns."
3. Rodrigo O. · 2 semanas atrás · ★★★★★
   "Excelente lugar! Venho aqui há mais de 7 anos e recomendo o trabalho deles. Atualmente corto com o Alisson, ótimo profissional!"
4. Mara V. · 3 semanas atrás · ★★★★★
   "Ambiente agradável, profissionais qualificados, em especial  Matheus Constante com quem já corto faz um tempo, gente fina, sempre fiel ao que é solicitado, trabalho impecável."
5. Digo O. · 3 semanas atrás · ★★★★★
   "Ótimo atendimento, ambiente tranquilo e agradável. Parabéns em especial Matheus Constante pelo bom serviço prestado..."
6. Emerson L. · 3 semanas atrás · ★★★★★
   "Ambiente top e com excelentes profissionais! Não posso deixar de elogiar o Gabriel, o cara manda muito bem! 👏"
7. Lucas N. · 3 semanas atrás · ★★★★★
   "Excelente atendimento, ambiente moderno e acolhedor, profissionais muito qualificados!"
8. David L. · 3 semanas atrás · ★★★★★
   "Ótima barbearia, ambiente limpo e aconchegante. Fui muito bem atendimento pelos profissionais, principalmente pelo barbeiro Matheus Constante, me explicou muito bem sobre os serviços, planos e o melhor corte para mim. Voltarei outras vezes."
9. Ricardo V. · 3 semanas atrás · ★★★★★
   "Estou com o pessoal desde o início. Atendimento excelente. E o Matheus que faz minha barba é um grande profissional. Sempre atento e prestativo com as necessidades do cliente. Parabéns!!"
10. José J. · 3 semanas atrás · ★★★★★
   "Atendimento espetacular!! Equipe muito bem treinada.
   Serviços com muita qualidade"
11. Lucas V. · 3 semanas atrás · ★★★★★
   "Ótimo atendimento, trabalham muito bem, dão ótimas recordações pra quem não sabe que corte fazer. Tem muitas outras áreas pra beleza masculina que eles trabalham."
12. Misia B. · 3 semanas atrás · ★★★★★
   "O atendimento é excelente, os meninos são super competentes, atendimento de primeira, eu e meu filho amamos.😍😍"
13. Matheus M. · 3 semanas atrás · ★★★★★
   "Uma barbearia muito boa e com os melhores planos para conseguir manter o cabelo no estilo, visagismo e entendimento do rosto.super indico o barbeiro Matheus atencioso e corta muito bem"
14. João A. · 3 semanas atrás · ★★★★★
   "serviço otimo barbeiro atende com qualidade e é atencioso te ajuda a achar o melhor corte pra você serviço nota 10"
15. Nicolas F. · 3 semanas atrás · ★★★★★
   "Experiência incrível, desde a recepção até a atenção nos detalhes, muito bom… Recomendo!!!"
16. Ralf S. · 3 semanas atrás · ★★★★★
   "Sou cliente da barbearia a 10 anos, desde a unidade da ponte do imaruim.
   
   Sempre fui extremamente bem atendido."
17. Luan G. · 3 semanas atrás · ★★★★★
   "Ambiente organizado, climatizado, limpo, atendimento de qualidade dos profissionais."
18. Dominyck S. · 3 semanas atrás · ★★★★★
   "Ambiente muito aconchegante, com barbeiro muito qualificados só elogios a barbearia"
19. Diego R. · 3 semanas atrás · ★★★★★
   "Corto desde inauguração da unidade Pagani, e é um lugar diferente de todos, sempre índigo e confio nos profícuo ais que já cortei"
20. Yuri B. · 3 semanas atrás · ★★★★★
   "Excelente barbearia com clube de assinatura.
   Serviços de qualidade e atendimento personalizado."
