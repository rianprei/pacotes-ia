# Tarefa: criar o site de 1 página da Barbearia Vitrine Premium

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Barbearia Vitrine Premium" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 43 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548996357257?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (43) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Barbearia+Vitrine+Premium/data=!4m7!3m6!1s0x952735ef1f904203:0x6052d410f19c8a28!8m2!3d-27.6361315!4d-48.6722412!16s%2Fg%2F11yz0jj2vp!19sChIJA0KQH-81J5URKIqc8RDUUmA
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Barbearia Vitrine Premium — Barbearia em Passa Vinte</title>, e tags Open Graph:
    og:title = "Barbearia Vitrine Premium — Barbearia em Passa Vinte"
    og:description = "5,0 estrelas no Google com 43 avaliações. Passa Vinte, Palhoça."
    og:image = "https://barbearia-vitrine-premium.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://barbearia-vitrine-premium.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Barbearia Vitrine Premium com letreiro", "Corte degradê feito na Barbearia Vitrine Premium"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Barbearia Vitrine Premium
- Tipo: Barbearia
- Endereço: R. Pref. Reinoldo Alves, 1086 - Passa Vinte, Palhoça - SC, 88132-001
- Bairro / cidade: Passa Vinte / Palhoça - SC
- Telefone: 048996357257
- Link do WhatsApp (usar nos botões): https://wa.me/5548996357257?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (43 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Barbearia+Vitrine+Premium/data=!4m7!3m6!1s0x952735ef1f904203:0x6052d410f19c8a28!8m2!3d-27.6361315!4d-48.6722412!16s%2Fg%2F11yz0jj2vp!19sChIJA0KQH-81J5URKIqc8RDUUmA
- Instagram: não tem (não mostrar)
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: Fechado
- terça-feira: 09:00–20:00
- quarta-feira: 09:00–20:00
- quinta-feira: 09:00–20:00
- sexta-feira: 09:00–20:00
- sábado: 09:00–17:00
- domingo: Fechado

### Fotos enviadas (pasta fotos/) — 5 fotos postadas pelo próprio estabelecimento
- fotos/01.jpg
- fotos/02.jpg
- fotos/03.jpg
- fotos/04.jpg
- fotos/05.jpg

### AVALIAÇÕES PARA O SITE (16 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Gabriel V. · 10 meses atrás · ★★★★★
   "Barbearia sensacional! Corte perfeito, conversa boa e aquele atendimento que faz a gente querer voltar sempre. Recomendo sem pensar duas vezes!"
2. Giovani R. · 10 meses atrás · ★★★★★
   "Jhonni que salva meus cortes de cabelo! Muito bom, recomendo! Excelente atendimento."
3. Vini P. · 10 meses atrás · ★★★★★
   "Corto cabelo com o Johnnie a mais de 5 anos !!!
   Baita profissional, excelente local…
   Melhor barbearia da região."
4. Gilsonei M. · 9 meses atrás · ★★★★★
   "Sou cliente do Johnny a bastante tempo, é um excelente profissional. Com toda certeza o melhor da região. Barbearia e profissional TOP"
5. Henrique C. · 10 meses atrás · ★★★★★
   "Barbearia sensacional, serviço exemplar e muito profissionalismo! Manda muito bem! Recomendo"
6. DGSOficial · 10 meses atrás · ★★★★★
   "Barbearia cumpre o que promete! Excelente atendimento ao cliente. Conheci por  acaso a barbearia e goste demais, sem duvidas ganhou um cliente."
7. Lucas R. · 6 meses atrás · ★★★★★
   "Na Barbearia Vitrine Premium, a resenha é garantida, Johnnie que salva nós quase toda semana! Um profissional experiente, talentoso e cuidadoso em cada detalhe, sempre garantindo um resultado impecável.
   
   Se você procura uma barbearia com profissionais de alto nível, ambiente diferenciado e um atendimento que realmente não decepciona, a Vitrine Premium é o lugar certo. Recomendo demais!"
8. Guinchos M. · 10 meses atrás · ★★★★★
   "Top, baita profissional, atencioso com o meu pequeno recomendo muito! faz alguns anos já que cortamos os cabelos só com ele."
9. Ramon K. · 10 meses atrás · ★★★★★
   "serviço de qualidade de verdade, recomendo totalmente
   
   já corto o cabelo com o Johnnie faz tanto tempo que nem preciso mais dizer o que eu quero fazer kkkkkkkkkk"
10. Emerson R. · 9 meses atrás · ★★★★★
   "O Johny é um excelente profissional, muito talentoso e com atenção a cada detalhe. Além disso, é um cara do bem e que oferece um ótimo atendimento, o que torna a experiência ainda melhor. Sucesso na nova jornada!"
11. Dilnei N. · 10 meses atrás · ★★★★★
   "Barbearia top! Atendimento firmeza, ambiente da hora e o Johnnie é monstro no corte. Recomendo! 👊✂️"
12. Guilherme F. · 10 meses atrás · ★★★★★
   "Sem dúvidas o melhor atendimento da região! Cortamos com ele, meus dois filhos e eu. Meu filho de 9 anos é autista  e o atendimento realmente é diferenciado!"
13. Julio S. · 9 meses atrás · ★★★★★
   "A melhor barbearia, barbeiros qualificados!!
   Excelente atendimento, recomendo a todo."
14. Alex W. · 10 meses atrás · ★★★★★
   "Melhor barbearia da cidade de Palhoça, atendimento vip, excelentes profissionais, indico a todos."
15. Jorge S. · 10 meses atrás · ★★★★★
   "O Johnnie é um baita profissional. Depois de algumas trocas mal sucedidas, encontrei o cara que acertou o corte. Não troco mais."
16. Gabriel G. · 10 meses atrás · ★★★★★
   "Barbearia Vitrine Premium é sinônimo de qualidade e profissionalismo. Corto com o Johnnie há mais de 4 anos e posso afirmar com tranquilidade: o serviço é excelente em todos os detalhes."
