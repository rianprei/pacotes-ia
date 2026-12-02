# Tarefa: criar o site de 1 página da Barbearia Estação Barbershop - São José, SC

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Barbearia Estação Barbershop - São José, SC" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "4,9 no Google · 230 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548984339770?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (230) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Barbearia+Esta%C3%A7%C3%A3o+Barbershop+-+S%C3%A3o+Jos%C3%A9,+SC/data=!4m7!3m6!1s0x952749a277863995:0xcbfd590b79b6b3fe!8m2!3d-27.5647092!4d-48.6182252!16s%2Fg%2F11csqq7pj7!19sChIJlTmGd6JJJ5UR_rO2eQtZ_cs
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Barbearia Estação Barbershop - São José, SC — Barbearia em Jardim Cidade de Florianopolis</title>, e tags Open Graph:
    og:title = "Barbearia Estação Barbershop - São José, SC — Barbearia em Jardim Cidade de Florianopolis"
    og:description = "4,9 estrelas no Google com 230 avaliações. Jardim Cidade de Florianopolis, São José."
    og:image = "https://barbearia-estacao-barbershop-sao-jose-sc.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://barbearia-estacao-barbershop-sao-jose-sc.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Barbearia Estação Barbershop - São José, SC com letreiro", "Corte degradê feito na Barbearia Estação Barbershop - São José, SC"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Barbearia Estação Barbershop - São José, SC
- Tipo: Barbearia
- Endereço: R. Ten-Cel. Dionísio Cardoso, 412 - Jardim Cidade de Florianopolis, São José - SC, 88111-315
- Bairro / cidade: Jardim Cidade de Florianopolis / São José - SC
- Telefone: 048984339770
- Link do WhatsApp (usar nos botões): https://wa.me/5548984339770?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 4,9 (230 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Barbearia+Esta%C3%A7%C3%A3o+Barbershop+-+S%C3%A3o+Jos%C3%A9,+SC/data=!4m7!3m6!1s0x952749a277863995:0xcbfd590b79b6b3fe!8m2!3d-27.5647092!4d-48.6182252!16s%2Fg%2F11csqq7pj7!19sChIJlTmGd6JJJ5UR_rO2eQtZ_cs
- Instagram: não tem (não mostrar)
- Serviços listados no Google: linktr.ee

### Horários (segunda a domingo)
- segunda-feira: 09:00–20:00
- terça-feira: 09:00–20:00
- quarta-feira: 09:00–20:00
- quinta-feira: 09:00–20:00
- sexta-feira: 09:00–20:00
- sábado: 09:00–19:00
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

### AVALIAÇÕES PARA O SITE (24 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Mariana M. · 2 anos atrás · ★★★★★
   "Da recepção a finalização do atendimento, a melhor barbearia. A qualidade dos profissionais é excelente, além de oferecer produtos de qualidade e preço acessível."
2. Ismael M. · 2 anos atrás · ★★★★★
   "Recomendo demais! Profissionais atenciosos, ambiente descontraído e qualidade no serviço e produtos utilizados.
   Sempre corto com o Carlos e o agendamento pode ser feito pelo WhatsApp de forma fácil e rápida!"
3. Larissa A. · 6 anos atrás · ★★★★★
   "Atendimento impecável e profissionais excelentes! São pontuais, usam produtos de qualidade, padrão de atendimento e o serviço também, equipe bem treinada! Sem igual!"
4. Robson W. · 8 anos atrás · ★★★★★
   "Atendimento perfeito, funcionários super bem treinados e um serviço impecável. Além do preço ser muito bom."
5. Viviane C. · um ano atrás · ★★★★★
   "Atendimento maravilhoso! Profissionais excelentes!!!! A Cibely foi excepcional!!! Recomendo de olhos fechados!"
6. Wallace M. · 5 anos atrás · ★★★★★
   "Top. Atendimento excelente, profissionais qualificados e muito bem preparados para atender todos os tipos tipos de clientes..."
7. Alexandre C. · 3 anos atrás · ★★★★★
   "Excelente atendimento. Carlos é um profissional de primeira. O ambiente é limpo, arejado e organizado. Agendamento feito pelo WhatsApp, simples e rápido. Ótimo custo-benefício."
8. Nelius25 · 3 anos atrás · ★★★★★
   "Pessoal atencioso, educado e que entrega o que o cliente espera. Parabéns a equipe. Super recomendo a todos."
9. Tiago B. · 9 anos atrás · ★★★★★
   "Profissionais qualificados, ambiente super bacana e profissional. Recomendo sem duvidas! Preço justo pelo serviço oferecido. Permite agendar online! O que facilita muito."
10. Ronaldo P. · 2 anos atrás · ★★★★★
   "Minha experiência na Barbearia D, Lá Costa de areias sempre maravilhoso la sim tem os melhores profissionais desde da recepção aos Barbeiros,  todos os profissionais de ótima qualidade."
11. Alex C. · 2 anos atrás · ★★★★★
   "Superou minhas expectativas, excelentes profissionais, ambiente maravilhoso, super recomendo!"
12. Leonardo M. · Editado 3 anos atrás · ★★★★★
   "Cliente fidelidade a mais de quatro anos...
   Ambiente descontraido e profissionais em constante aperfeiçoamento....
   Me sinto em casa...recomendo..."
13. Fábio P. · 3 anos atrás · ★★★★★
   "O melhor da cidade... Qualidade, ambiente,pontualidade... Tudo impecável.. Recomendo muito!!"
14. Guilhermo Z. · 4 anos atrás · ★★★★★
   "Atendimento objetivo. Profissionais atenciosos. Excelente relação custo benefício. Estacionamento acessível. Ambiente agradável."
15. Nicolas M. · um ano atrás · ★★★★★
   "Excelente atendimento, recepção e barbeiro muito atenciosos!
   Corte ficou muito bom 👌 pena que o cabelo cresce kkkk"
16. Rodolfo H. · 2 anos atrás · ★★★★★
   "MUITO BOMMM O ATENDIMENTO, com cortes incríveis e de alta qualidade, super recomendo vir esperimentar esse bufet de qualidades"
17. Izabelly G. · 5 anos atrás · ★★★★★
   "Amooo, melhor salão! Atendimento e serviço excelente, sem falar que tem produtos tops e ótimo custo beneficio."
18. Rodrigo M. · 9 anos atrás · ★★★★★
   "Excelentes profissionais. Local top. Recomendo, principalmente para quem quer jogar um fliperama com jogos antigos."
19. Ricardo S. · Editado 3 anos atrás · ★★★★★
   "Simplesmente espetacular!! Ótimo ambiente, com excelentes profissionais e preço justo. Melhor barbearia do planeta!!"
20. Marcelo O. · 8 anos atrás · ★★★★★
   "Show.. Atendimento "10", satisfação "10".. Minha fidelidade ao lugar é a partir de agora, "10" !! 👏👏👏👏"
21. Renan F. · 3 anos atrás · ★★★★★
   "Excelentes profissionais, serviços, localização e atendimento. Frequentei diversas barbearias, mas a Estação é, sem dúvidas, a melhor da região."
22. Anderson B. · 6 anos atrás · ★★★★★
   "Super profissionais! Do atendimento ao corte. Sou cliente assíduo e, recomendo com 5 estrelas a Estação Barbershop!"
23. Luiz O. · 9 anos atrás · ★★★★★
   "Ambiente e atendimento TOP. Barba e cabelo com agendamento pelo celular e bem feitos."
24. Henrique · 2 anos atrás · ★★★★★
   "BARBERSHOP ESTAÇÃO
   Local de primeira linha no quesito beleza masculino uma Barba é  cabelo!"
