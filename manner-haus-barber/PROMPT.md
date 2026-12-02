# Tarefa: criar o site de 1 página da Männer Haus Barber

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Männer Haus Barber" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "4,9 no Google · 51 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548991093868?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (51) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/M%C3%A4nner+Haus+Barber/data=!4m7!3m6!1s0x9527358f3b931d23:0x4b8b41eb2814da1!8m2!3d-27.6551235!4d-48.6815297!16s%2Fg%2F11zhbhm0qz!19sChIJIx2TO481J5URoU2Bsh60uAQ
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Männer Haus Barber — Barbearia em Bela Vista</title>, e tags Open Graph:
    og:title = "Männer Haus Barber — Barbearia em Bela Vista"
    og:description = "4,9 estrelas no Google com 51 avaliações. Bela Vista, Palhoça."
    og:image = "https://manner-haus-barber.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://manner-haus-barber.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Männer Haus Barber com letreiro", "Corte degradê feito na Männer Haus Barber"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Männer Haus Barber
- Tipo: Barbearia
- Endereço: R. José Cosme Pamplona, 1160 - Bela Vista, Palhoça - SC, 88132-700
- Bairro / cidade: Bela Vista / Palhoça - SC
- Telefone: 048991093868
- Link do WhatsApp (usar nos botões): https://wa.me/5548991093868?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 4,9 (51 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/M%C3%A4nner+Haus+Barber/data=!4m7!3m6!1s0x9527358f3b931d23:0x4b8b41eb2814da1!8m2!3d-27.6551235!4d-48.6815297!16s%2Fg%2F11zhbhm0qz!19sChIJIx2TO481J5URoU2Bsh60uAQ
- Instagram: não tem (não mostrar)
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: 09:00–19:00
- terça-feira: 09:00–19:00
- quarta-feira: 09:00–19:00
- quinta-feira: 09:00–19:00
- sexta-feira: 09:00–19:00
- sábado: 08:00–17:00
- domingo: 09:00–15:00

### Fotos enviadas (pasta fotos/) — 0 fotos postadas pelo próprio estabelecimento
- nenhuma (usar topo sem foto)

### AVALIAÇÕES PARA O SITE (11 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Denis · Editado 3 meses atrás · ★★★★★
   "Excelente barbearia! Atendimento top, ambiente moderno e agradável, profissionais muito caprichosos e o corte ficou perfeito. Um diferencial é o amplo estacionamento, que facilita muito na hora de chegar e sair. Com certeza voltarei e recomendo demais! 👏✂️"
2. Enzo G. · um mês atrás · ★★★★★
   "Melhor barbearia da palhoça, o com o melhor barbeiro do bela vista Gabriel Peres"
3. Eduardo M. · 3 meses atrás · ★★★★★
   "Super recomendo, atendimento excelente com um ambiente muito agradável.
   Com certeza vocês tem um cliente fiel agora 🙏🏽"
4. Yuri S. · 3 meses atrás · ★★★★★
   "Uma das melhores barbearias que já fui! Atendimento excelente, ambiente moderno e confortável, além de muito capricho no corte e na barba. Dá para perceber o cuidado em cada detalhe. Recomendo muito e com certeza vou voltar! 🔥✂️"
5. Arthursamuraioss · um mês atrás · ★★★★★
   "Gostei do corte, os barbeiros tem um ótimo atendimento, e sempre estão ouvindo os clientes para deixar o corte de cabelo como preferir"
6. Angela N. · 2 meses atrás · ★★★★★
   "Mútuo bom. Profissional de qualidade. Muitos anos no mercado. Geração De Pai para filhos indico para vcs que querem  um bom profissional"
7. Livrosquefalam · 3 meses atrás · ★★★★★
   "Excelente ambiente e atendimento. Praticidade pra estacionar TB contou muito na decisão."
8. Ramos S. · 3 meses atrás · ★★★★★
   "Lugar maravilhoso, limpo, bem organizado, atendimento excelente! Super recomendo"
9. Guilherme S. · 3 meses atrás · ★★★★★
   "Ambiente climatizado bons profissionais e o melhor é que não precisei esperar muito , recomendo e com certeza indicarei aos meus amigos 👏👏"
10. Diogo P. · 3 meses atrás · ★★★★★
   "O Denis é um excelente profissional. Entendeu perfeitamente o que eu queria e o corte ficou incrível, Ambiente muito profissional e acolhedor."
11. Marco F. · 3 meses atrás · ★★★★★
   "Barbearia com um ambiente agradável e ótimos profissionais, atendimento impecável, recomendo!"
