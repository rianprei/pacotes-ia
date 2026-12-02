# Tarefa: criar o site de 1 página da Barbearia Dom Camillo

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Barbearia Dom Camillo" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 125 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548996390522?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (125) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Barbearia+Dom+Camillo/data=!4m7!3m6!1s0x952737d4e61041e3:0xd6b444e29a9b24e0!8m2!3d-27.6064238!4d-48.6377182!16s%2Fg%2F11rcrhyjns!19sChIJ40EQ5tQ3J5UR4CSbmuJEtNY
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Barbearia Dom Camillo — Barbearia em Picadas do Sul</title>, e tags Open Graph:
    og:title = "Barbearia Dom Camillo — Barbearia em Picadas do Sul"
    og:description = "5,0 estrelas no Google com 125 avaliações. Picadas do Sul, São José."
    og:image = "https://barbearia-dom-camillo.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://barbearia-dom-camillo.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Barbearia Dom Camillo com letreiro", "Corte degradê feito na Barbearia Dom Camillo"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Barbearia Dom Camillo
- Tipo: Barbearia
- Endereço: Rua Luiz Fagundes, 1213 - Picadas do Sul, São José - SC, 88106-000
- Bairro / cidade: Picadas do Sul / São José - SC
- Telefone: 048996390522
- Link do WhatsApp (usar nos botões): https://wa.me/5548996390522?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (125 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Barbearia+Dom+Camillo/data=!4m7!3m6!1s0x952737d4e61041e3:0xd6b444e29a9b24e0!8m2!3d-27.6064238!4d-48.6377182!16s%2Fg%2F11rcrhyjns!19sChIJ40EQ5tQ3J5UR4CSbmuJEtNY
- Instagram: não tem (não mostrar)
- Serviços listados no Google: sites.appbarber.com.br

### Horários (segunda a domingo)
- segunda-feira: 09:00–20:00
- terça-feira: 09:00–20:00
- quarta-feira: 09:00–20:00
- quinta-feira: 09:00–20:00
- sexta-feira: 09:00–20:00
- sábado: 08:00–17:00
- domingo: Fechado

### Fotos enviadas (pasta fotos/) — 4 fotos postadas pelo próprio estabelecimento
- fotos/01.jpg
- fotos/02.jpg
- fotos/03.jpg
- fotos/04.jpg

### AVALIAÇÕES PARA O SITE (17 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. André V. · um ano atrás · ★★★★★
   "Excelente! Capricho absurdo na barba. Eu que tenho pele sensível sempre saio com alguns cortezinhos no pescoço,  dessa vez saí impecável.  Parabéns pelo profissionalismo e capricho. Super recomendo!"
2. Acelere D. · 3 anos atrás · ★★★★★
   "A melhor da região! Se tá em dúvida de onde cortar o cabelo, pode confiar na Barbearia Coelho. Melhores profissionais, atendimento de qualidade e ambiente top! Recomendo."
3. Alexandre S. · 4 anos atrás · ★★★★★
   "Sem dúvida a melhor barbearia da região, corto meu cabelo a 3 anos lá, atendimento excelente!! Sou cliente fiel."
4. Renata S. · 3 anos atrás · ★★★★★
   "Moramos próximo, porém foi a primeira vez que usamos os serviços deles. Gostamos bastante do ambiente, do atendimento e do profissional que nos atendeu. Indico esse local."
5. Maicon S. · 4 anos atrás · ★★★★★
   "Excelente barbearia, atendimento top e profissionais qualificados, sem contar com a cerveja sempre trincando, estão de parabéns."
6. Eduarda N. · 4 anos atrás · ★★★★★
   "maravilhoso, única barbearia que corta meu cabelo como gosto, Luis é um ótimo barbeiro!!! Local extremamente limpo, voa fml"
7. Filipe M. · 4 anos atrás · ★★★★★
   "Ótimo atendimento, local super agradável, mandam muito bem no corte e tem preços ótimos. Recomendadíssimo"
8. Dutra_08 · 2 anos atrás · ★★★★★
   "Ramon sem dúvida o melhor barbeiro, nunca errou uma régua, atendimento é excelente"
9. Vinicius F. · 4 anos atrás · ★★★★★
   "Sou cliente há 4 anos, então não há muito o que dizer. Serviço de extrema qualidade, preço justo. Melhor de São José."
10. Denis S. · 4 anos atrás · ★★★★★
   "Os caras são muitos bons. Atendimento excelente. Ainda tem aquela gelada pra quem fica aguardando o atendimento, 👏🏼🐰"
11. Alecsander S. · 4 anos atrás · ★★★★★
   "Experiência sensacional. Horário agendado e atendido de acordo, bebida gelada e excelente resenha. Passa jogos de futebol na TV"
12. Raquel S. · 4 anos atrás · ★★★★★
   "Excelente, um atendimento e profissionais sem igual, ambiente muito agradável... Super recomendo 😍😍"
13. Allec M. · 2 anos atrás · ★★★★★
   "Barbeiro ramom representa mto no corte, to muito satisfeito, ganhou um cliente fiel!!!"
14. Mateus P. · 4 anos atrás · ★★★★★
   "Corte top e atendimento diferenciado. Agendamento pelo app tbm, muito fácil em agendar os horários."
15. Guilherme S. · 4 anos atrás · ★★★★★
   "Atendimento diferenciado, super atencioso, preço justo, melhor da região em cortes com degrade."
16. Wagner B. · 2 anos atrás · ★★★★★
   "Cabeleireiro Juliano corta super bem, um dos melhores que conheço. Super indico
   Barbearia Coelho"
17. Alison F. · 4 anos atrás · ★★★★★
   "Atendimento top e produtos de extrema Qualidade.
   Parabéns pelo belo atendimento."
