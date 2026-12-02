# Tarefa: criar o site de 1 página da Tue Barber Club

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Tue Barber Club" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "5,0 no Google · 32 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548984646542?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (32) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Tue+Barber+Club/data=!4m7!3m6!1s0x470542826b540909:0x16e9b58f98322f5e!8m2!3d-27.5249933!4d-48.6442975!16s%2Fg%2F11xlyxwfmn!19sChIJCQlUa4JCBUcRXi8ymI-16RY
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Tue Barber Club — Barbearia em Jardim Janaina</title>, e tags Open Graph:
    og:title = "Tue Barber Club — Barbearia em Jardim Janaina"
    og:description = "5,0 estrelas no Google com 32 avaliações. Jardim Janaina, Biguaçu."
    og:image = "https://tue-barber-club.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://tue-barber-club.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Tue Barber Club com letreiro", "Corte degradê feito na Tue Barber Club"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Tue Barber Club
- Tipo: Barbearia
- Endereço: R. Dr. Tancredo Neves, 539 - Jardim Janaina, Biguaçu - SC, 88162-130
- Bairro / cidade: Jardim Janaina / Biguaçu - SC
- Telefone: 048984646542
- Link do WhatsApp (usar nos botões): https://wa.me/5548984646542?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 5,0 (32 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Tue+Barber+Club/data=!4m7!3m6!1s0x470542826b540909:0x16e9b58f98322f5e!8m2!3d-27.5249933!4d-48.6442975!16s%2Fg%2F11xlyxwfmn!19sChIJCQlUa4JCBUcRXi8ymI-16RY
- Instagram: não tem (não mostrar)
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: Fechado
- terça-feira: 09:00–12:00, 14:00–19:30
- quarta-feira: 09:00–12:00, 14:00–19:30
- quinta-feira: 09:00–12:00, 14:00–19:30
- sexta-feira: 09:00–12:00, 14:00–19:30
- sábado: 09:00–12:00, 13:30–17:00
- domingo: Fechado

### Fotos enviadas (pasta fotos/) — 3 fotos postadas pelo próprio estabelecimento
- fotos/01.jpg
- fotos/02.jpg
- fotos/03.jpg

### AVALIAÇÕES PARA O SITE (10 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. MARCELO V. · um mês atrás · ★★★★★
   "Cortamos nosso cabelo a 8 meses na Barbearia Tue,experiência maravilhosa.Eu e meu filho de 11 anos.Atendimento profissional  corte perfeito e ainda com direito ao café e toda atenção do Matheus.Grande Profissional. PREÇO JUSTO INCRÍVEL. Para nós melhor de BIGUAÇU!"
2. Willian D. · um mês atrás · ★★★★★
   "Excelente profissional! O cara realmente manda muito bem no que faz,  atencioso e se preocupa com cada detalhe do corte. Dá pra ver que trabalha com dedicação e gosta do que faz. Recomendo de olhos fechados para quem procura qualidade e profissionalismo. Sucesso sempre"
3. Lucas C. · um mês atrás · ★★★★★
   "Atendimento de primeira, sempre muito atencioso, pontual e dedicado. Trabalho impecável, com muita qualidade e cuidado em cada detalhe. Além de mandar muito bem no corte, proporciona um ambiente agradável e descontraído. Profissional de confiança, que realmente entende do que faz. Recomendo demais!"
4. Juan S. · um mês atrás · ★★★★★
   "Atendimento excelente. O pessoal entende de cortar cabelo. Sempre saio com a autoestima alta parabéns. Recomendo bastante!"
5. Jadir S. · um mês atrás · ★★★★★
   "Lugar maravilhoso, profissionais diferenciados, só aqui conseguem acertar o meu corte, não troco por nenhuma outra"
6. TH D. · um mês atrás · ★★★★★
   "Melanie atendimento de biguaçu , é melhor barbeiro ! Vale a pena ter o plano mensal"
7. Nicolas G. · um mês atrás · ★★★★★
   "Barbearia de ouro, faz diferença, especialista em detalhes do cabelo, muito top."
8. Juan H. · um mês atrás · ★★★★★
   "profissionalismo sem igual, ambiente agradável, equipamentos e produtos de qualidade."
9. Willian F. · um ano atrás · ★★★★★
   "Barbeiro talentoso, paciente com crianças, ambiente muito agradável e preço justo. Indico para todos!"
10. Silva · um ano atrás · ★★★★★
   "local confortável,o barbeiro é muito gente boa e sabe o que faz, tem um ótimo atendimento"
