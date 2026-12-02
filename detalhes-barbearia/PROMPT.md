# Tarefa: criar o site de 1 página da Detalhes Barbearia

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Detalhes Barbearia" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "4,8 no Google · 249 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548998010181?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (249) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Detalhes+Barbearia/data=!4m7!3m6!1s0x95274c2460b48187:0xac55e0b224084c84!8m2!3d-27.5035102!4d-48.6461514!16s%2Fg%2F11hbr7rnx7!19sChIJh4G0YCRMJ5URhEwIJLLgVaw
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Detalhes Barbearia — Barbearia em Praia João Rosa</title>, e tags Open Graph:
    og:title = "Detalhes Barbearia — Barbearia em Praia João Rosa"
    og:description = "4,8 estrelas no Google com 249 avaliações. Praia João Rosa, Biguaçu."
    og:image = "https://detalhes-barbearia.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://detalhes-barbearia.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Detalhes Barbearia com letreiro", "Corte degradê feito na Detalhes Barbearia"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Detalhes Barbearia
- Tipo: Barbearia
- Endereço: R. Bento dos Santos, 420 - Praia João Rosa, Biguaçu - SC, 88160-292
- Bairro / cidade: Praia João Rosa / Biguaçu - SC
- Telefone: 048998010181
- Link do WhatsApp (usar nos botões): https://wa.me/5548998010181?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 4,8 (249 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Detalhes+Barbearia/data=!4m7!3m6!1s0x95274c2460b48187:0xac55e0b224084c84!8m2!3d-27.5035102!4d-48.6461514!16s%2Fg%2F11hbr7rnx7!19sChIJh4G0YCRMJ5URhEwIJLLgVaw
- Instagram: não tem (não mostrar)
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: 08:00–20:00
- terça-feira: 08:00–20:00
- quarta-feira: 08:00–20:00
- quinta-feira: 08:00–20:00
- sexta-feira: 08:00–20:00
- sábado: 08:00–18:00
- domingo: 10:00–16:00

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

### AVALIAÇÕES PARA O SITE (22 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Paulo M. · 2 meses atrás · ★★★★★
   "Corto só com o José, melhor barbeiro que tem, sempre atencioso e com um ótimo serviço!"
2. Priscila R. · 10 meses atrás · ★★★★★
   "Fui atendida hoje pelo Renato, muito atencioso e profissional. Gostaria de deixar os parabéns."
3. Anderson B. · 10 meses atrás · ★★★★★
   "O melhor corte que já fiz foi sem dúvidas com o José venezuelano o cara é toop ."
4. Diogo N. · 11 meses atrás · ★★★★★
   "Local bacana, atendimento internacional, boa Hehehe, José  é do trabalho, 07h ou às 12h sempre que está disponível está atendendo."
5. Arthur C. · 3 anos atrás · ★★★★★
   "Ambiente moderno e agradável (tem até um play pra jogar enquanto espera, se quiser tomar uma gelada um whisky ou até msm um café… tem tbm), assim como os profissionais, que por sinal dão um banho no atendimento e no corte. Letícia, Felipe, Matheus é seu Paulo são feras demais!!!!!!"
6. Jaydione M. · 4 anos atrás · ★★★★★
   "Ambiente agradável e o atendimento da Letícia é ótimo, excelente profissional. Para a meninada (e adultos apaixonados) tem até um PS5 pra curtir uns jogos. Super recomendo  !!"
7. Bruno P. · 8 anos atrás · ★★★★★
   "Muito top  os  cara  sao nota  10  atendimento ecelente  sem  falar  na  cerveja  gelada  lugar  de  facil  estacionamento e  vc  que  gosta  de jogar  uma  sinuca    tem  ate  uma  mesa  la  resumindo   lugar  top  de  mais"
8. Tatiana R. · Editado 3 anos atrás · ★★★★★
   "Ótimo atendimento, Iuri e Letícia nos atenderam super bem. Todos os funcionários atenciosos e educados. Recomendo, excelente atendimento e preço justo."
9. Ronaldo C. · 8 anos atrás · ★★★★★
   "Sou completamente satisfeito com o serviço de qualidade! Fui a primeira vez para comprovar e já e terceira vez que volto. Sem conta no ambiente super aconchegante!"
10. Jukinha · 3 anos atrás · ★★★★★
   "Atendimento top demais....lugar tranquilo....vídeo game enquanto espera sua vez ... cervejinha gelada .....lugar de paz kkkk"
11. Kleber J. · 3 anos atrás · ★★★★★
   "Atendimento nota 10, educados e atenciosos, qualidade profissional inquestionável. Se busca por excelência é o lugar certo. Recomendo."
12. Inez M. · Editado 5 anos atrás · ★★★★★
   "Muito bem atendida pelos profissionais, atenciosos comunicativos, meu neto há tempo corta os cabelos lá,💞"
13. Luis R. · 4 anos atrás · ★★★★★
   "Atendimento rápido, bem organizado ambiente climatizado e profissionais de alta qualidade. Recomendo lugar nota 10"
14. Jairo C. · 6 anos atrás · ★★★★★
   "Sempre fui muito bem atendido pelo senhor Paulo,um grande profissional com uma experiência incrível."
15. Cesar S. · 8 anos atrás · ★★★★★
   "Ótimo atendimento, ambiente agradável, jogos como sinuca e PS4 e aquela cerveja gelada, além do serviço ser de primeira, recomendo."
16. Richard C. · 6 anos atrás · ★★★★★
   "Excelente local para cortar o cabelo em Biguaçu. Bom atendimento, boa estrutura, profissionais qualificados. Eu indico"
17. Samuel S. · 3 anos atrás · ★★★★★
   "SAO SUPER ATENCIOSOS, ESTRUTURA EXCELENTE, OS CORTES SUPERAM TODAS AS ESPECTATIVAS, SAO RICOS EM DETALHES E BASTANTE EDUCADOS, MUITO BOM , SUPER RECOMENDO"
18. Marcela S. · 3 anos atrás · ★★★★★
   "Muito bomm, ótimo atendimento, local aconchegante,muita opção de bebidas e entretenimento, profissionais de ótima qualidade.🙏🚀"
19. Leonardo S. · 8 anos atrás · ★★★★★
   "Atendimento de primeira, o ambiente bem iluminado, de fácil acesso e estacionamento, contém mesa de sinuca, bebidas e vídeo game."
20. Oseias S. · 8 anos atrás · ★★★★★
   "Atendimento de primeira, ótimos profissionais. Ambiente climatizado, sinuca, play4... Indico!"
21. Samuel W. · Editado 5 anos atrás · ★★★★★
   "Muito comunicativos kkk
   
   Bom para entreter os clientes nem parece que o tempo passa"
22. Rute F. · 8 anos atrás · ★★★★★
   "Muito agradável , ambiente climatizado,  com entretenimento , e excelentes profissionais! !!"
