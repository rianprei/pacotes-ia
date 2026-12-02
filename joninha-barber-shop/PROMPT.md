# Tarefa: criar o site de 1 página da Joninha Barber Shop

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Joninha Barber Shop" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 37 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548991353938?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (37) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Joninha+Barber+Shop/data=!4m7!3m6!1s0x95274b7b26d779cd:0xd17aa9544cffcc0a!8m2!3d-27.582267!4d-48.6401977!16s%2Fg%2F11vzg4w0_0!19sChIJzXnXJntLJ5URCsz_TFSpetE
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Joninha Barber Shop — Barbearia em Potecas</title>, e tags Open Graph:
    og:title = "Joninha Barber Shop — Barbearia em Potecas"
    og:description = "5,0 estrelas no Google com 37 avaliações. Potecas, São José."
    og:image = "https://joninha-barber-shop.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://joninha-barber-shop.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Joninha Barber Shop com letreiro", "Corte degradê feito na Joninha Barber Shop"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Joninha Barber Shop
- Tipo: Barbearia
- Endereço: R. José Amaro da Cunha - Potecas, São José - SC, 88119-122
- Bairro / cidade: Potecas / São José - SC
- Telefone: 048991353938
- Link do WhatsApp (usar nos botões): https://wa.me/5548991353938?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (37 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Joninha+Barber+Shop/data=!4m7!3m6!1s0x95274b7b26d779cd:0xd17aa9544cffcc0a!8m2!3d-27.582267!4d-48.6401977!16s%2Fg%2F11vzg4w0_0!19sChIJzXnXJntLJ5URCsz_TFSpetE
- Instagram: não tem (não mostrar)
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: 09:00–20:00
- terça-feira: 09:00–20:00
- quarta-feira: 09:00–20:00
- quinta-feira: 09:00–20:00
- sexta-feira: 09:00–20:00
- sábado: 09:00–15:30
- domingo: Fechado

### Fotos enviadas (pasta fotos/) — 2 fotos postadas pelo próprio estabelecimento
- fotos/01.jpg
- fotos/02.jpg

### AVALIAÇÕES PARA O SITE (12 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Maicon S. · 2 anos atrás · ★★★★★
   "Já sou cliente a dois anos
   O corte de cabelo é perfeito sempre efetuando da forma como pedimos
   Mas tenho que ressaltar é o excelente atendimento
   Nunca faltou 1 horário comigo e tem o melhor preço da região.
   
   Ótimo profissional e um grande amigo"
2. Daniel C. · 2 anos atrás · ★★★★★
   "Barbeiro extremamente Profissional ! Ambiente muito top , sem Dúvidas um dos melhores que já cortei, pode entregar teu cabelo na mão deste profissional que não tem erro ! Recomendo."
3. Kvc10 · 2 anos atrás · ★★★★★
   "Atendimento de alta qualidade, deixando o cliente a vontade sempre, corte sempre de alto nível, não troco nunca mais de barbearia."
4. Leonardo D. · 2 anos atrás · ★★★★★
   "Melhor barbearia de São José.
   Eu saio toda semana do Kobrasol, para cortar o cabelo e fazer a barba em Potecas.
   O Jony é fera."
5. Zé M. · 2 anos atrás · ★★★★★
   "Atendimento excelente. Conseguiu me ajudar a identificar o estilo de corte que melhor se encaixava no meu perfil. Recomendo"
6. Lucas D. · 2 anos atrás · ★★★★★
   "Joninha baita profissional, atendimento sem palavras, fora as resenhas na barbearia, além de você cortar o cabelo ganha um baita amigo !!!"
7. Isaque C. · 2 anos atrás · ★★★★★
   "A melhor Barbearia de São José. Moro muito distante da Barbearia mas vou pq sei que o cara é bom. Esse merece 10 estrela 🌟."
8. Rodrigo G. · 2 anos atrás · ★★★★★
   "Melhor barbeiro da região, cortes muito top e ainda tem umas geladas pra pegar depois do corte!!"
9. Christian B. · 2 anos atrás · ★★★★★
   "Excelente atendimento, preço acessível, barbeiro muito atencioso e profissional.
   Recomendo muito!!"
10. Luã M. · 2 anos atrás · ★★★★★
   "Qualidade no atendimento, excelente profissional, espaço muito aconchegante e se tiver passando futebol coloca pro cliente assistir , melhor que em casa 😂😂🙏🏻❤️"
11. Gabriel · 2 anos atrás · ★★★★★
   "O mano corta muito! Virei cliente sem duvidas! Atendimento top e sempre satisfeito, tmj irmão!"
12. Karina · 2 anos atrás · ★★★★★
   "Levei meu filho e gostei muito do preço, atendimento e da qualidade do serviço. Está de parabéns 👏🏽🥰"
