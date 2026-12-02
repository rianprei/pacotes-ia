# Tarefa: criar o site de 1 página da COMANDO DO ESTILO BARBERSHOP

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "COMANDO DO ESTILO BARBERSHOP" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 102 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548991778797?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (102) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/COMANDO+DO+ESTILO+BARBERSHOP/data=!4m7!3m6!1s0x952749e737a6a917:0x1ef5af5117fbb118!8m2!3d-27.5582262!4d-48.6225341!16s%2Fg%2F11lt2f0zwf!19sChIJF6mmN-dJJ5URGLH7F1Gv9R4
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>COMANDO DO ESTILO BARBERSHOP — Barbearia em Areias</title>, e tags Open Graph:
    og:title = "COMANDO DO ESTILO BARBERSHOP — Barbearia em Areias"
    og:description = "5,0 estrelas no Google com 102 avaliações. Areias, São José."
    og:image = "https://comando-do-estilo-barbershop.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://comando-do-estilo-barbershop.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da COMANDO DO ESTILO BARBERSHOP com letreiro", "Corte degradê feito na COMANDO DO ESTILO BARBERSHOP"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: COMANDO DO ESTILO BARBERSHOP
- Tipo: Barbearia
- Endereço: R. Santa Clara, 673 - Areias, São José - SC, 88113-200
- Bairro / cidade: Areias / São José - SC
- Telefone: 048991778797
- Link do WhatsApp (usar nos botões): https://wa.me/5548991778797?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (102 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/COMANDO+DO+ESTILO+BARBERSHOP/data=!4m7!3m6!1s0x952749e737a6a917:0x1ef5af5117fbb118!8m2!3d-27.5582262!4d-48.6225341!16s%2Fg%2F11lt2f0zwf!19sChIJF6mmN-dJJ5URGLH7F1Gv9R4
- Instagram: não tem (não mostrar)
- Serviços listados no Google: Outros horários, bit.ly

### Horários (segunda a domingo)
- segunda-feira: sem informação no Google
- terça-feira: sem informação no Google
- quarta-feira: sem informação no Google
- quinta-feira: sem informação no Google
- sexta-feira: sem informação no Google
- sábado: sem informação no Google
- domingo: sem informação no Google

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

### AVALIAÇÕES PARA O SITE (28 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Júlia R. · um ano atrás · ★★★★★
   "Corto meu cabelo a 6 anos com o barbeiro Marquinhos, um profissional excelente e dedicado, como uma mulher lésbica sempre me senti muito respeitada e acolhida no ambiente da barbearia, recomento sem dúvidas a qualquer pessoa LGBTQIAPN+ a Comando do Estilo Barbeshop."
2. Adriano T. · 10 meses atrás · ★★★★★
   "A sete anos sempre com atendimento de primeira já nos tornamos grandes amigos
   Barbearia top !"
3. Fernando N. · 5 anos atrás · ★★★★★
   "Excelente profissional!!!
   
   Já corto o cabelo com o Torres a muitos anos, desde quando ele trabalhava como funcionário em outros estabecimentos.
   
   Agora com ponto próprio e o atendimento de qualidade de sempre, continuo como cliente fixo da barbearia.
   
   Recomendo a todos"
4. Gregory C. · um ano atrás · ★★★★★
   "Barbearia com atendimento excepcional, qualidade top no corte de barba e cabelo. Após o primeiro corte já virei cliente mensalista. Fácil acesso, estacionamento na frente. Recomendo!"
5. KJuliano · um ano atrás · ★★★★★
   "Melhor atendimento que já recebi, bom papo e muito além, tem know how, trabalham muito bem, perfeccionistas, trabalho sério que separa os homens dos meninos. Satisfação total com o resultado!"
6. Diego S. · 4 anos atrás · ★★★★★
   "Marquinhos melhor barbeiro, precisei cortar meu cabelo em casa ele de bom coração  veio e me atendeu  super bem....  O cara é  top. Melhor atendimento recomendo...."
7. A. F. · 4 anos atrás · ★★★★★
   "Atendimento de primeira com serviço de qualidade. Não é a toa que somente o Marquinhos corta meu cabelo a muito tempo. Ele é fera!Recomendo! 💇‍♂️💈"
8. Emerson H. · 2 anos atrás · ★★★★★
   "Excelente atendimento, profissionais atenciosos, educados e competentes no que fazem. Saio sempre com cabelo e barba impecáveis."
9. Eduardo T. · 3 anos atrás · ★★★★★
   "O Marquinhos é um cara excelente, muito família e que atende super bem! Tem uma habilidade fera no corte, degradê fica show de bola! Recomendo muito!"
10. Theo P. · um ano atrás · ★★★★★
   "Atendimento sensacional, preocupação em acertar o corte e fazer do jeito que o cliente precisa e preço acessível."
11. Diego N. · 3 anos atrás · ★★★★★
   "Experiência incrível, estava meio em dúvida onde iria cortar o meu cabelo, e o Marquinhos me atendeu super de bem...."
12. Marcio J. · 3 anos atrás · ★★★★★
   "Marquinho é um excelente profissional! Ótimo atendimento e muita experiência no corte de cabelo. Com certeza é um dos melhores da região."
13. Viver V. · 4 anos atrás · ★★★★★
   "Corto o cabelo aí sempre, e sempre fui bem atendido e o resultado é sempre o melhor a cada atendimento. Exelentes profissionais!!!"
14. Fabio V. · 3 anos atrás · ★★★★★
   "Melhor barbeiro da região muito capricho, cortes excelentes, sem contar com a recepção show de bola vlw Marquinhos o melhor."
15. Verenice Z. · 4 anos atrás · ★★★★★
   "Ótimo atendimento, preço dentro do esperado
   Corte masculino perfeito e o Marcos super atencioso prestativo e comunicativo ⭐⭐⭐⭐⭐👏👏"
16. Emerson F. · 3 anos atrás · ★★★★★
   "Top demais, entrei feio e sair curado da feiura kkkkk muito boa a  barbearia e os serviços de qualidade"
17. Diego N. · 4 anos atrás · ★★★★★
   "Um excelente profissional e um lugar que você relaxa enquanto os serviços são feitos. Indico a todos"
18. Vinicius L. · 3 anos atrás · ★★★★★
   "Excelente atendimento, com certeza irei retornar mais vezes e convidar meus conhecidos também."
19. Caio E. · 5 anos atrás · ★★★★★
   "Corto com eles desde sempre, ótimo profissional e cara muito gente boa, recomendo!"
20. Kainan S. · 4 anos atrás · ★★★★★
   "Atendimento diferenciado e de confiança, sempre saio satisfeito, super recomendo a barbearia!"
21. Marcio A. · 2 anos atrás · ★★★★★
   "Muito top o atendimento, jogar conversa fora,  tomar um café top de mais o ambiente é bem agradável"
22. Jefferson M. · 2 anos atrás · ★★★★★
   "Melhor atendimento de São José/SC, profissionalismo em todos os sentidos, educação e preço justo."
23. Patricia A. · 4 anos atrás · ★★★★★
   "O melhor barbeiro que conheço, sempre inovando com excelência em trabalho e atendimento"
24. CESAR S. · 3 anos atrás · ★★★★★
   "Profissional competente e experiente. Preço justo para um serviço qualificado. Recomendo."
25. Brunno G. · 4 anos atrás · ★★★★★
   "Excelente barbearia. Atendimento sempre impecável do Marquinhos.  Recomendo a todos!!!!"
26. Norton J. · 3 anos atrás · ★★★★★
   "Barbearia aconchegante,  atendimento e profissional nota 10,Tanto no corte quanto na barba."
27. Santy C. · 3 anos atrás · ★★★★★
   "Pico top, o Marcos é um ótimo profissional, ótimo atendimento e bem rápido no serviço."
28. Rafael S. · 4 anos atrás · ★★★★★
   "Corte de cabelo feito na régua, profissional completo e talentoso, recomendo a todos!"
