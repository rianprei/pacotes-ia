# Tarefa: criar o site de 1 página da Barbearia Egert - Unidade 03

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Barbearia Egert - Unidade 03" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 48 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548999699220?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (48) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Barbearia+Egert+-+Unidade+03/data=!4m7!3m6!1s0x952737d840787e35:0xd29fd377524a5a5b!8m2!3d-27.5960079!4d-48.6148031!16s%2Fg%2F11z9c87tcm!19sChIJNX54QNg3J5URW1pKUnfTn9I
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Barbearia Egert - Unidade 03 — Barbearia em Kobrasol</title>, e tags Open Graph:
    og:title = "Barbearia Egert - Unidade 03 — Barbearia em Kobrasol"
    og:description = "5,0 estrelas no Google com 48 avaliações. Kobrasol, São José."
    og:image = "https://barbearia-egert-unidade-03.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://barbearia-egert-unidade-03.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Barbearia Egert - Unidade 03 com letreiro", "Corte degradê feito na Barbearia Egert - Unidade 03"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Barbearia Egert - Unidade 03
- Tipo: Barbearia
- Endereço: R. Antônio Scherer - Kobrasol, São José - SC, 88102-090
- Bairro / cidade: Kobrasol / São José - SC
- Telefone: 048999699220
- Link do WhatsApp (usar nos botões): https://wa.me/5548999699220?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (48 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Barbearia+Egert+-+Unidade+03/data=!4m7!3m6!1s0x952737d840787e35:0xd29fd377524a5a5b!8m2!3d-27.5960079!4d-48.6148031!16s%2Fg%2F11z9c87tcm!19sChIJNX54QNg3J5URW1pKUnfTn9I
- Instagram: não tem (não mostrar)
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: 09:00–20:00
- terça-feira: 09:00–20:00
- quarta-feira: 09:00–20:00
- quinta-feira: 09:00–20:00
- sexta-feira: 09:00–20:00
- sábado: 08:00–18:00
- domingo: Fechado

### Fotos enviadas (pasta fotos/) — 1 fotos postadas pelo próprio estabelecimento
- fotos/01.jpg

### AVALIAÇÕES PARA O SITE (15 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Cesarlina · Editado 4 meses atrás · ★★★★★
   "Recomendo a barbearia a todos, excelente atendimento, estrutura top, funcionários de ótima qualidade, e sem falar nos planos e serviços, muito top, vale muito apena, parabéns ao proprietário pela excelência com o cliente"
2. Fernando P. · 3 semanas atrás · ★★★★★
   "Muito bom o atendimento, qualidade do serviço e o local muito limpo.
   
   Recomendo o Alejandro, muito atencioso."
3. Ray C. · 2 meses atrás · ★★★★★
   "Conheci a barbearia pelo Google, estava pesquisando, encontrei ela fui fazer o teste. Supriu minhas expectativas! Ambiente muito agradável e limpo, barbeiros super atento aos detalhes, inclusive o Tonny, que eu sempre corto com ele, rapaz muito atento aos detalhes, sempre dando ideias e trazendo algo novo para o cliente. Super recomendo! Atendimento dele é excelente, um ótimo profissional."
4. Junior S. · 5 meses atrás · ★★★★★
   "Ótimo atendimento e serviço de qualidade. Ambiente muito agradável, equipe atenciosa e sempre caprichando no resultado."
5. Plinio H. · 2 meses atrás · ★★★★★
   "Barbearia muito boa! Preço, qualidade, agilidade e barbeiros muito competentes!
   
   Sempre fui muito bem atendido por todos, mas deixo a minha recomendação ao barbeiro Dayron e ao Thony."
6. Narlon C. · 3 meses atrás · ★★★★★
   "Ótima barbearia com uma excelente
   recepção tive um ótimo atendimento pelo barbeiro Tony com uma ótima qualidade nos cortes"
7. Wilker B. · 5 meses atrás · ★★★★★
   "Atendimento ótimo e organizado, profissionais de qualidade, Alejandro por mais que seja cubano corte sempre com excelência (brincadeiras a parte kkkkkkk) barbearia de qualidade nova unidade com estrutura muito boa, bem iluminada e super bem localizada. Quase 2 anos com a parceria deles 🤝🏻"
8. Joel P. · 2 meses atrás · ★★★★★
   "Barbearia muito boa, um ótimo atendimento,
   O barbeiro Dayron fez um ótimo trabalho 👏🏽👏🏽"
9. Carlos R. · 5 meses atrás · ★★★★★
   "Espaço muito bom, bastante confortável. Atendem com horário marcado. Eventualmente conseguem encaixar por ordem de chegada. Trabalham também com plano de corte e barba. Sou cliente a 1 ano na outra unidade, extremamente satisfeito. Alejandro é fera."
10. Ivo M. · 5 meses atrás · ★★★★★
   "Excelente atendimento, ambiente aconchegante, profissionais de qualidade
   Super indico"
11. Joao A. · 5 meses atrás · ★★★★★
   "Ambiente excelente, atendimento nota 10 pois são sempre a atentos as novidades de mercado."
12. Janette A. · Editado 2 meses atrás · ★★★★★
   "Recomendo muito essa barbearia. Ótimo atendimento com o Dayron, excelente profissional"
13. Uillian M. · 5 meses atrás · ★★★★★
   "Barbearia nota 1000! Você é bem atendido desde o início até a data do agendamento. Eu tenho um plano e é muito bom, faço meu corte 1 vez por seman, estou sempre com o corte em dia! Recomendo muito."
14. Antonio F. · 5 meses atrás · ★★★★★
   "Excelente... Ambiente super confortável e atendimento com o cliente muito bom no app também."
15. Eliton Q. · Editado 2 meses atrás · ★★★★★
   "Antendimento com horário marcado
   Serviço de qualidade
   Profissionais bem atenciosos e detalhistas"
