# Tarefa: criar o site de 1 página da Barbearia Pires

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Barbearia Pires" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 96 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548999250253?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (96) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Barbearia+Pires/data=!4m7!3m6!1s0x95274919088f7fcf:0xffa31c4ccd632d06!8m2!3d-27.5666799!4d-48.6169801!16s%2Fg%2F11lyj50ldk!19sChIJz3-PCBlJJ5URBi1jzUwco_8
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Barbearia Pires — Barbearia em Jardim Cidade de Florianopolis</title>, e tags Open Graph:
    og:title = "Barbearia Pires — Barbearia em Jardim Cidade de Florianopolis"
    og:description = "5,0 estrelas no Google com 96 avaliações. Jardim Cidade de Florianopolis, São José."
    og:image = "https://barbearia-pires.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://barbearia-pires.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Barbearia Pires com letreiro", "Corte degradê feito na Barbearia Pires"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Barbearia Pires
- Tipo: Barbearia
- Endereço: R. Pedro Bunn, 593 - Sala 03 - Jardim Cidade de Florianopolis, São José - SC, 88111-120
- Bairro / cidade: Jardim Cidade de Florianopolis / São José - SC
- Telefone: 048999250253
- Link do WhatsApp (usar nos botões): https://wa.me/5548999250253?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (96 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Barbearia+Pires/data=!4m7!3m6!1s0x95274919088f7fcf:0xffa31c4ccd632d06!8m2!3d-27.5666799!4d-48.6169801!16s%2Fg%2F11lyj50ldk!19sChIJz3-PCBlJJ5URBi1jzUwco_8
- Instagram: não tem (não mostrar)
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: 09:30–20:00
- terça-feira: 09:30–20:00
- quarta-feira: 09:30–20:00
- quinta-feira: 09:30–20:00
- sexta-feira: 09:30–20:00
- sábado: 09:00–15:00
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

### AVALIAÇÕES PARA O SITE (29 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Thiago B. · 2 semanas atrás · ★★★★★
   "Excelentes execução no corte, ambiente limpo e cuidado.
   Acima de tudo ótima explicação sobre o corte e o cuidado que deve ter no dia a dia após o corte."
2. Cesar A. · 11 meses atrás · ★★★★★
   "Corto cabelo no Pires a 8 anos, é o melhor ambiente para cortar o cabelo, realmente o melhor barbeiro você conhece entrando aqui
   
   Qualidade no corte, ambiente familiar e um psicólogo amigo hehe"
3. Alexsandro S. · um ano atrás · ★★★★★
   "Minha experiência sempre foi ótima, o Mauricio "Pires" sempre está pronto para te escutar, ter uma boa conversa, além ser ser um excelente amigo."
4. Breno G. · um ano atrás · ★★★★★
   "recomendo demais, pessoal super gente boa, e ótimos barbeiros!
   corto o cabelo ali a 4 anos e não vou mudar tão cedo!"
5. Jean C. · 6 meses atrás · ★★★★★
   "Sou cliente antigo, ótimo atendimento, bom lugar pra esquecer os problemas em um bom papo.."
6. Rafael S. · um ano atrás · ★★★★★
   "Quero agradecer imensamente ao Pires , pelo excelente trabalho! Desde a recepção até o corte final, a experiência foi incrível. Ambiente acolhedor, profissionalismo de sobra e, claro, um corte impecável! Sem dúvida, o melhor lugar para cuidar do visual. Super recomendo e certamente voltarei sempre. Parabéns pelo ótimo atendimento e dedicação!"
7. Jaderson S. · um ano atrás · ★★★★★
   "Meu barbeiro a muito tempo,  sempre alegre, boas conversas, atendimento rápido e com qualidade.  Não troco por nenhum outro."
8. Christian C. · um ano atrás · ★★★★★
   "Recomendo, além de cortar muito bem e um ótimo atendimento,  com o tempo acabamos virando amigos. Meus filhos contam com ele e por um longo tempo iremos cortar vlw Pires vc é o melhor de são José 🫡"
9. Gabriela T. · um ano atrás · ★★★★★
   "Excelente barbearia!
   Ambiente e trabalho perfeito, meu filho e marido só cortam cabelo aqui.
   Recomendo!!"
10. Ricardo A. · um ano atrás · ★★★★★
   "Excelente atendimento ,profissionais super preparados sempre sou muito bem atendido! Ambiente aconchegante
   Super recomendo  sou cliente a quatro anos
   Não vou em outro aqui eu confio"
11. Vitor S. · 11 meses atrás · ★★★★★
   "Muito boa e acolhedora. Recomendo!!
   Barbeiros competentes, cerveja gelada e resenha."
12. Ewerton C. · um ano atrás · ★★★★★
   "Atendimento excepcional, serviço de qualidade e ambiente aconchegante. Já sou cliente há muitos anos e indico fortemente a Barbearia Pires!!"
13. Luciane S. · um ano atrás · ★★★★★
   "Sou cliente assíduo a 04 anos da barbearia e posso garantir que sempre sai muito satisfeita com o trabalho e atendimento . Sempre recomendo"
14. João T. · Editado um ano atrás · ★★★★★
   "Pires é simplesmente o melhor da região.
   Ótimo atendimento.
   Profissional dedicado.
   Seu carisma e seu profissionalismo conquistou todos da família e hoje somos cliente assíduos do Pires."
15. Patrick M. · um ano atrás · ★★★★★
   "Excelente barbearia!!
   Atendimento rápido, barbeiros ótimos. Ambiente muito agradável."
16. Christian G. · um ano atrás · ★★★★★
   "Melhor barbearia da região, ambiente aconchegante, barbeiros de qualidade … me senti em casa"
17. Eduardo S. · um ano atrás · ★★★★★
   "Melhor barbearia da cidade, ótimos profissionais, além de um bom preço. Recomendo"
18. Luciana P. · Editado 7 meses atrás · ★★★★★
   "levei meu filho desde bebê, ele não troca de barbeiro✔️ a 19 anos . Parabéns pela dedicação sempre Pires."
19. Hélio J. · um ano atrás · ★★★★★
   "Excelente estabelecimento, super agradável.
   Atendimento do Mauricio com excelência.
   Muito competente!
   Recomendo sempre,grande profissional!"
20. Nereu S. · um ano atrás · ★★★★★
   "Mais de 7 anos cortando, com o melhor Barbeiro da grande Florianópolis,  além de um excelente profissional ainda é amigo de todos os clientes!!"
21. Marli N. · um ano atrás · ★★★★★
   "Muito top , meu filho só quer ir no pires desde pequeno. Lugar aconchegante
   Sabe cutivar os clientes antigos."
22. Diogo S. · um ano atrás · ★★★★★
   "Muito top,
   Além de ser bom com a tesoura e bom de papo..
   6 anos cortando cabelo com ele."
23. Gabriel K. · um ano atrás · ★★★★★
   "Melhor barbearia que já fui, mesa com jogos de fliperama, pebolim, café, TV, geladeira cheia, super recomendo"
24. Vitor P. · Editado um ano atrás · ★★★★★
   "A melhor barbearia possível. Local aconchegante e atendimento de qualidade. Sem falar do corte, impecável!"
25. Gui S. · um ano atrás · ★★★★★
   "Ambiente climatizado,  confortável, com banheiro limpo e cafezinho, o melhor da região de SJ ..."
26. Wagner G. · um ano atrás · ★★★★★
   "Recomendo. Local, limpo, climatizado, agradável. Tem água e cerveja gelada. Fora o trabalho de execução... rápido e perfeito."
27. Alex B. · um ano atrás · ★★★★★
   "Excelente experiência, corte profissional, moderno, entende de barba e visagismo. Tem o don de cortar cabelo de criança."
28. Capascar C. · um ano atrás · ★★★★★
   "Excelente ambiente, climatizador, confortável, ótimo profissional.
   Parabéns Maurício
   ."
29. Ian · um ano atrás · ★★★★★
   "A melhor do mundo! Dedicação ao cliente, profissionais qualificados e muita resenha."
