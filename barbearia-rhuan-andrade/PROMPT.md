# Tarefa: criar o site de 1 página da Barbearia Rhuan Andrade

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Barbearia Rhuan Andrade" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 893 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548984470280?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (893) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Barbearia+Rhuan+Andrade/data=!4m7!3m6!1s0x952749ff8095d207:0x463c350e8a6b01cb!8m2!3d-27.5815589!4d-48.6740908!16s%2Fg%2F11c30y3n5x!19sChIJB9KVgP9JJ5URywFrig41PEY
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Barbearia Rhuan Andrade — Barbearia em Forquilhas</title>, e tags Open Graph:
    og:title = "Barbearia Rhuan Andrade — Barbearia em Forquilhas"
    og:description = "5,0 estrelas no Google com 893 avaliações. Forquilhas, São José."
    og:image = "https://barbearia-rhuan-andrade.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://barbearia-rhuan-andrade.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Barbearia Rhuan Andrade com letreiro", "Corte degradê feito na Barbearia Rhuan Andrade"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Barbearia Rhuan Andrade
- Tipo: Barbearia
- Endereço: R. Antônio Jovita Duarte, 5653 - Forquilhas, São José - SC, 88107-100
- Bairro / cidade: Forquilhas / São José - SC
- Telefone: (48) 98447-0280
- Link do WhatsApp (usar nos botões): https://wa.me/5548984470280?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (893 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Barbearia+Rhuan+Andrade/data=!4m7!3m6!1s0x952749ff8095d207:0x463c350e8a6b01cb!8m2!3d-27.5815589!4d-48.6740908!16s%2Fg%2F11c30y3n5x!19sChIJB9KVgP9JJ5URywFrig41PEY
- Instagram: não tem (não mostrar)
- Serviços listados no Google: wa.me

### Horários (segunda a domingo)
- segunda-feira: 09:00–12:00, 13:00–20:00
- terça-feira: 09:00–12:00, 13:00–20:00
- quarta-feira: 09:00–12:00, 13:00–20:00
- quinta-feira: 09:00–12:00, 13:00–20:00
- sexta-feira: 09:00–12:00, 13:00–20:00
- sábado: 08:00–15:00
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

### AVALIAÇÕES PARA O SITE (284 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Arianny S. · 4 meses atrás · ★★★★★
   "Levei meu filho de 11 meses para o seu primeiro corte de cabelo. Profissionais muito competentes, atenciosos, pacientes e queridos, amei o corte de cabelo, e meu filho ganhou um certificado. Com toda certeza voltarei mais vezes e meu filho só cortará o cabelo com eles!"
2. Gisele B. · 3 meses atrás · ★★★★★
   "Minha experiência foi ótima.
   Levei meus gêmeos de 11 meses para o primeiro corte de cabelo deles.
   Pessoal bem atenciosos , pacientes com as crianças,com certeza voltarem mais vezes."
3. Sergio M. · 7 meses atrás · ★★★★★
   "Uma experiência muito boa serviço de qualidade o Rhuan fez de tudo pra me atender e atendeu super bem
   
   Um ambiente top de Baum faça sua visita que você vai gostar"
4. Mateus S. · um mês atrás · ★★★★★
   "Atendimento maravilhoso! Ambiente limpo, cheiroso, climatizado e o barbeiro johnny é top demais! Educado gentil. Recomendo a barbearia fortemente!"
5. Vanessa G. · 5 meses atrás · ★★★★★
   "Meu filho de 10 anos foi muito bem recebido e acolhido, parabéns a todos 👏🏼👏🏼👏🏼👏🏼 foi a nossa primeira vez e recomendo e claro o serviço muito bem feito."
6. Vitor L. · 6 meses atrás · ★★★★★
   "Fazia muito tempo que eu não saía 100% satisfeito com um corte de cabelo. Já na minha primeira experiência na barbearia, o Diogo conseguiu resolver isso, o corte ficou impecável. Além do atendimento excelente, o espaço é bem localizado e ainda conta com estacionamento privado. Recomendo demais!"
7. Natacha F. · Editado 4 meses atrás · ★★★★★
   "Barbearia com excelente atendimento desde da recepção até a hora que sai da cadeira após o corte.
   Experiência única e diferenciada dentre todas as Barbearias que levei meu filho, essa é a única que atendeu bem todas as nossas expectativas 😃⭐️⭐️⭐️⭐️⭐️"
8. Gabriel F. · 2 meses atrás · ★★★★★
   "Eu achei uma experiência muito boa e fui bem recebido por tds, são bem organizados e o local é bem bonito e localizado"
9. Dienifer R. · 2 meses atrás · ★★★★★
   "Excelente profissional, local muito bem posicionado e organizado com um ótimo atendimento 💛"
10. Rodrigo H. · 3 meses atrás · ★★★★★
   "Atendimento diferenciado local muito limpo mesmo parabéns a equipe muito top total indico 👏"
11. Sarah F. · um ano atrás · ★★★★★
   "Incrível, passaram uma segurança para meu filho pequeno surreal, atendimento maravilhoso, espaço climatizado e com cafezinho. Voltaremos mais vezes, ganharam nosso coração ❤️"
12. Dari R. · 6 meses atrás · ★★★★★
   "Excelente atendimento, ambiente muito aconchegante. Cortei o cabelo do meu menino de 1 ano pela primeira vez com Rhuan, e adorei, ele é muito tranquilo e paciente, atencioso. A recepcionista uma querida. Irei voltar com certeza."
13. TatuFera T. · 5 meses atrás · ★★★★★
   "Experiência incrível.
   Meu corte de cabelo foi com o Johnny. Corte Old Money. Mandou bem. Atencioso, preço justo.
   A muito agradável, aconchegante e bonito.
   Recomendo."
14. Guylherme A. · 7 meses atrás · ★★★★★
   "Fui atendido muito bem. Quem cortou meu cabelo foi o Jhonny, excelente profissional. Primeira vez q cortei e concerteza não vai ser a última, ganhou um cliente. Estão de parabéns."
15. Claudia B. · 2 anos atrás · ★★★★★
   "Foi maravilhoso eles são super profissionais meu filho ama muito olha no espelho direto nem imagina que é ele que o barbeiro fez conta para todo mundo que eles deixaram o cabelo dele super super da hora igual com meu filho fala eles são muito bom recomendo super profissionais muito obrigado gostamos muito do trabalho de vocês"
16. José C. · 7 meses atrás · ★★★★★
   "Atendimento fantástico, trabalho impecável e o espaço é muito limpo e organizado, ganharam mais um cliente!
   
   O corte ficou ótimo também, parabéns pelo conceito da barbearia!"
17. Alexandre O. · 2 anos atrás · ★★★★★
   "Otimo ambiente, local agradável e atendimento diferenciado, fui atendido pelo barbeiro Lucas onde em minha primeira vez na barbearia foi muito atencioso e conseguiu atender meu gosto no corte de cabelo"
18. Vlademir S. · 11 meses atrás · ★★★★★
   "Excelente, desde a recepção na atenção dispensada, o atendimento atencioso do profissional, entendendo a necessidade do cliente e a execução do serviço exatamente como foi solicitado. - Parabéns à toda a equipe! - Cliente fidelizado!
   Recomendo!"
19. Vanderlei J. · um ano atrás · ★★★★★
   "muito bom espaço bem aconchegante com profissionais muito qualificado muito obrigado"
20. Vinicius S. · 10 meses atrás · ★★★★★
   "Bom dia. Atendimento excepcional. Fui muito bem atendido tanto pela moça que estava na recepção quanto pelo rapaz que realizou o corte. Mesmo sem ter horário agendado, prontamente conseguiram me encaixar para que pudesse estar realizando o corte."
21. Kamiryo W. · Editado 11 meses atrás · ★★★★★
   "O atendimento é excelente, desde quando você entra até o momento de ir embora, todos super simpáticos e atenciosos. Agradeço ao Jhow que fez o meu corte de cabelo, além de não demorar, conseguiu acertar o corte, ficou do jeito que pedi."
22. Guilherme F. · 10 meses atrás · ★★★★★
   "Atendimento excelente. Ambiente muito agradável e organizado. O barbeiro Johnny foi extremamente profissional e fez o corte exatamente como eu pedi, com muita atenção aos detalhes. Com certeza voltarei mais vezes. Recomendo!"
23. Tayana C. · um ano atrás · ★★★★★
   "Foi onde cortamos o cabelo do nosso filho, pela 1ª vez!
   Ele ainda era Bebê, foi uma ótima experiência, super pacientes e amorosos com nosso pequeno!"
24. Aliton M. · Editado um ano atrás · ★★★★★
   "Barbearia de ótima qualidade com atendimento de excelência desde da recepção. A moça que nos recebe é super simpática e atenciosa.  Sempre corto meu cabelo com o Diogo, um profissional educado, detalhista,  atencioso e um excelente"
25. Eduardo P. · um ano atrás · ★★★★★
   "Fui super bem atendido. Desde a recepção ate os profissionais!!  Ja fui atendido por alguns deles, mas tenho meu barbeiro que e o Johnny que e impecável com seu trabalho e tbem ja fui atendido pelo Rhuan tbem profissional excelente!!! Super"
26. Tatiani S. · 9 meses atrás · ★★★★★
   "Primeira vez que levei meu filho, atendimento bom, o corte ficou bom, rapido, lugar limpo e silencioso, super recomento."
27. Luciano I. · um ano atrás · ★★★★★
   "Boa noite!
   Agradeço sempre o atendimento muito cordial, humano e amável de vocês!
   Fomos sempre muito bem atendidos desde a nossa primeira ida! Gratidão também ao"
28. Ygor B. · 9 meses atrás · ★★★★★
   "Atendimento excelente desde a recepção até o momento do corte. Ficou exatamente como o pedido e fico muito feliz de encontrar uma barbearia com ótimo atendimento e profissionalismo no serviço"
29. Desirre V. · um ano atrás · ★★★★★
   "Ambiente super agradável e moderno, profissionais excelentes, atendimento diferenciado com um mega profissionalismo! Super recomendamos"
30. Fellipe S. · um ano atrás · ★★★★★
   "A melhor barbearia da são José toda.
   
   Ambiente excelente e aconchegante. Toda uma gama de profissionais treinados e"
