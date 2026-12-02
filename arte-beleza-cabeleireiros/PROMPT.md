# Tarefa: criar o site de 1 página da Arte & Beleza Cabeleireiros

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha salão, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Arte & Beleza Cabeleireiros" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "4,7 no Google · 25 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548999651330?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (25) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Arte+%26+Beleza+Cabeleireiros/data=!4m7!3m6!1s0x952749c2620051a3:0x2283186a3c2e9c02!8m2!3d-27.5831684!4d-48.6171807!16s%2Fg%2F1tm8ls1s!19sChIJo1EAYsJJJ5URApwuPGoYgyI
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Arte & Beleza Cabeleireiros — Salão de beleza em Nossa Sra. do Rosario</title>, e tags Open Graph:
    og:title = "Arte & Beleza Cabeleireiros — Salão de beleza em Nossa Sra. do Rosario"
    og:description = "4,7 estrelas no Google com 25 avaliações. Nossa Sra. do Rosario, São José."
    og:image = "https://arte-beleza-cabeleireiros.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://arte-beleza-cabeleireiros.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de salão de beleza: fundo claro (off-white/creme), detalhes em rosé/nude ou dourado suave, tipografia elegante com serifa nos títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Agende seu horário direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Arte & Beleza Cabeleireiros com letreiro", "Corte degradê feito na Arte & Beleza Cabeleireiros"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Arte & Beleza Cabeleireiros
- Tipo: Salão de beleza
- Endereço: R. Paulino Pedro Hermes, 599 - Nossa Sra. do Rosario, São José - SC, 88110-693
- Bairro / cidade: Nossa Sra. do Rosario / São José - SC
- Telefone: 048999651330
- Link do WhatsApp (usar nos botões): https://wa.me/5548999651330?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 4,7 (25 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Arte+%26+Beleza+Cabeleireiros/data=!4m7!3m6!1s0x952749c2620051a3:0x2283186a3c2e9c02!8m2!3d-27.5831684!4d-48.6171807!16s%2Fg%2F1tm8ls1s!19sChIJo1EAYsJJJ5URApwuPGoYgyI
- Instagram: https://instagram.com/artebelezacabeleireiros?utm_medium=copy_link
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: Fechado
- terça-feira: 10:00–19:00
- quarta-feira: 10:00–19:00
- quinta-feira: 10:00–19:00
- sexta-feira: 10:00–19:00
- sábado: 10:00–19:00
- domingo: Fechado

### Fotos enviadas (pasta fotos/) — 0 fotos postadas pelo próprio estabelecimento
- nenhuma (usar topo sem foto)

### AVALIAÇÕES PARA O SITE (4 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Maria P. · 2 anos atrás · ★★★★★
   "Gostaria de compartilhar minha experiencia no salao das meninas: Fui muito bem atendida, desde o atendimento no whatsApp, até presencial, elas sao excelentes profissionais. E amei meu cabelo."
2. Fernanda P. · um ano atrás · ★★★★★
   "Super recomendo, meninas super legais e super profissionais. Tanto no cabelo e nas unhas."
3. Alessandra F. · 8 anos atrás · ★★★★★
   "Essas meninas são nota mil, produtos ótimos atendimento EXCELENTE, eu AMEI e vou voltar com certeza 😁👍"
4. Caca S. · 2 anos atrás · ★★★★★
   "Maravilhoso as meninas são profissionais, que sabem o que fazem… Super recomento 😍🙏🏽"
