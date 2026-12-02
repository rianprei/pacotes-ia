# Tarefa: criar o site de 1 página da Barbearia Concept Barber

Você vai criar UM arquivo `index.html` completo (HTML + CSS + JS dentro do mesmo arquivo) para o negócio abaixo.
É uma demonstração que vou mostrar ao próprio dono. Ele precisa abrir no celular e pensar "isso é a minha barbearia, ficou perfeito".

## REGRAS — leia antes de escrever qualquer linha (erros aqui invalidam o trabalho)

1. NÃO INVENTE NADA. Use só os dados desta mensagem. Proibido inventar: serviços, preços, slogans com promessa, número de clientes, anos de experiência, nomes de profissionais, prêmios, endereço, horário, telefone, Instagram. Se um dado não existe aqui, a seção não aparece.
2. Nome do negócio EXATAMENTE como está: "Barbearia Concept Barber" (mesma grafia; só pode ajustar maiúsculas/minúsculas para ficar elegante, ex: "LM STUDIO" pode virar "LM Studio").
3. Nota e avaliações: "4,9 no Google · 38 avaliações". Não arredonde, não aumente.
4. WhatsApp: TODOS os botões de contato abrem o WhatsApp DO NEGÓCIO, exatamente este link:
   https://wa.me/5548999798722?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
   Nunca use outro número. Botão principal no topo ("Agendar pelo WhatsApp") + botão flutuante no canto inferior direito que aparece quando o botão do topo sai da tela, com ícone do WhatsApp em SVG inline. Reserve no fim da página padding-bottom do body ≥ 100px (inclui a altura do botão flutuante) para ele não cobrir conteúdo.
5. Fotos: use SOMENTE as fotos enviadas (pasta fotos/, nomes 01.jpg, 02.jpg...). Referencie como `fotos/01.jpg` etc. PROIBIDO foto de banco de imagem (Unsplash, Pexels), foto gerada por IA ou ícone no lugar de foto. Se alguma foto for de banheiro, documento, cardápio ilegível, print de tela de WhatsApp/DM/menu ou estiver muito escura/borrada, NÃO use (posts de Instagram do próprio estabelecimento são permitidos). Escolha a melhor foto de ambiente/fachada/trabalho para o topo. Galeria: não repita a foto do topo; prioridade ambiente → trabalho (cortes/penteados) → retrato; no máximo 6 fotos, grade de 2 colunas, quadrados (aspect-ratio:1; object-fit:cover), loading="lazy".
   Se não houver nenhuma foto utilizável: topo sem foto, com fundo em gradiente elegante. Nunca foto falsa.
6. Avaliações: use as 12 primeiras da lista "AVALIAÇÕES PARA O SITE" (ou todas, se houver menos), na ordem dada. A lista mostra até 12 avaliações completas; o total (38) aparece no resumo e o link leva a todas. Texto EXATAMENTE como está (não corrija, não resuma, não traduza, não invente). Autor como está (já vem "Nome I."). Mostre as estrelas da própria avaliação (todas da lista são 5), a data relativa e "via Google". Abaixo, link "Ver todas as avaliações no Google" para: https://www.google.com/maps/place/Barbearia+Concept+Barber/data=!4m7!3m6!1s0x95274b0074600921:0x8c12880422cc82e7!8m2!3d-27.576475!4d-48.6532637!16s%2Fg%2F11y3s649nh!19sChIJIQlgdABLJ5UR54LMIgSIEow
7. Horários: mostre os 7 dias, de segunda a domingo, exatamente como abaixo. Destaque o dia de hoje com JavaScript (no fuso America/Sao_Paulo), mesmo se estiver fechado. "sem informação no Google" aparece assim mesmo (não é "Fechado").
8. Endereço exato + mapa do Google incorporado (iframe com https://maps.google.com/maps?q=<nome+endereço codificado>&output=embed) + botão "Como chegar" (https://www.google.com/maps/dir/?api=1&destination=<nome+endereço codificado>).
9. Dado sem seção correspondente nesta lista não aparece no site (ex.: link externo de agendamento, CNPJ). Ordem das seções: Topo (foto, nome, nota, bairro/cidade, botão WhatsApp) → Avaliações → Galeria → Endereço e horários → Mapa → Rodapé.
10. Rodapé discreto, exatamente: "Demonstração criada por Rian · fotos e avaliações públicas do Google". Nada de "todos os direitos reservados", CNPJ ou e-mail inventado.
11. No <head>: <meta name="robots" content="noindex,nofollow">, viewport mobile, <title>Barbearia Concept Barber — Barbearia em Ceniro Martins</title>, e tags Open Graph:
    og:title = "Barbearia Concept Barber — Barbearia em Ceniro Martins"
    og:description = "4,9 estrelas no Google com 38 avaliações. Ceniro Martins, São José."
    og:image = "https://barbearia-concept-barber.pages.dev/fotos/01.jpg" (troque 01 pela foto que você escolheu para o topo)
    og:url = "https://barbearia-concept-barber.pages.dev/"
    (use exatamente esse host; a imagem do og pode ser a foto do topo, de preferência horizontal 1.91:1 ou quadrada)
12. Visual: mobile-first (perfeito em 390px de largura), moderno e premium. Tema de barbearia: fundo escuro (#0f0f10 a #1a1a1c), detalhes dourados/âmbar, tipografia forte para títulos.
    Fontes: no máximo 2 famílias e 2 arquivos; prefira fontes do sistema (sem requisição externa). Sem frameworks pesados, sem jQuery, sem bibliotecas de carrossel. Página total leve (HTML < 60 KB).
13. Texto da página em português do Brasil, curto e natural. Pode ter UMA frase de apresentação neutra no topo (ex: "Seu horário marcado direto pelo WhatsApp"), sem prometer nada.
14. Acessibilidade: alt descritivo do CONTEÚDO de cada foto (ex.: "Fachada da Barbearia Concept Barber com letreiro", "Corte degradê feito na Barbearia Concept Barber"), não só o nome do negócio, contraste bom, botões com tamanho de toque ≥ 44px.

## O QUE ME ENTREGAR
- Somente o código completo do `index.html`, em um único bloco, pronto para salvar. Sem explicações antes ou depois.
- Antes de responder, confira item por item as regras 1 a 14. Se violou alguma, corrija.

## DADOS DO NEGÓCIO (fonte: perfil do Google Maps)
- Nome: Barbearia Concept Barber
- Tipo: Barbearia
- Endereço: Av. Ceniro Luiz Ribeiro Martins, 89 - Ceniro Martins, São José - SC, 88107-479
- Bairro / cidade: Ceniro Martins / São José - SC
- Telefone: 048999798722
- Link do WhatsApp (usar nos botões): https://wa.me/5548999798722?text=Ol%C3%A1%21%20Vi%20o%20site%20e%20quero%20agendar%20um%20hor%C3%A1rio.
- Nota no Google: 4,9 (38 avaliações)
- Perfil no Google Maps: https://www.google.com/maps/place/Barbearia+Concept+Barber/data=!4m7!3m6!1s0x95274b0074600921:0x8c12880422cc82e7!8m2!3d-27.576475!4d-48.6532637!16s%2Fg%2F11y3s649nh!19sChIJIQlgdABLJ5UR54LMIgSIEow
- Instagram: https://www.instagram.com/conceptbarbearia_?igsh=MXNxNW1pa2pxemhoZQ==
- Serviços listados no Google: nenhum listado (NÃO inventar seção de serviços/preços)

### Horários (segunda a domingo)
- segunda-feira: 08:00–20:00
- terça-feira: 08:00–20:00
- quarta-feira: 08:00–20:00
- quinta-feira: 08:00–20:00
- sexta-feira: 08:00–20:00
- sábado: 08:00–18:00
- domingo: Fechado

### Fotos enviadas (pasta fotos/) — 0 fotos postadas pelo próprio estabelecimento
- nenhuma (usar topo sem foto)

### AVALIAÇÕES PARA O SITE (8 elegíveis: nota 5, texto de 80 a 400 caracteres, ordem do Google)
1. Juliano V. · 2 semanas atrás · ★★★★★
   "Lugar top demais! Super recomendo, rapaziada profissional e deixa tudo no jeito que o cliente quer! Voltarei sempre! Parabéns pelo trabalho!"
2. Kaique R. · 2 semanas atrás · ★★★★★
   "Serviço top de linha!
   
   Profissionais muito qualificados, ambiente pontual e agradável. O corte ficou perfeito. Recomendo demais!"
3. Fernando A. · 3 semanas atrás · ★★★★★
   "Barbearia top, ambiente familiar, os cara sao profissional.. atendimento de alto padrão, recomendo muito vocês irem cortar la !!"
4. Andriel A. · 4 meses atrás · ★★★★★
   "Excelente atendimento do Isaque! Muito profissional, atencioso e caprichoso. O corte ficou exatamente como eu queria, com ótimo acabamento e atenção aos detalhes. O ambiente é agradável e o atendimento faz toda a diferença. Recomendo de olhos fechados e com certeza voltarei!"
5. Daniel S. · 2 semanas atrás · ★★★★★
   "Melhor barbearia da região, já fui em um monte e só consegui cortar fixo aqui , procura pelo Iraque ou Cristian"
6. Rudney S. · 2 anos atrás · ★★★★★
   "Vou toda sexta fazer minha barba. Atendimento top, Isaque sempre muito atencioso e prestativo. Ambiente amplo e sempre tem cerveja gelada. Nota 10"
7. Helen I. · 2 anos atrás · ★★★★★
   "Barbearia top de linha, atendimento especializado, supera todas as espectativas, desde o adulto ao infantil, super satisfeita, local excelente com estacionamento próprio. Super indico você a conhecer!!!"
8. Rodrigo S. · 2 anos atrás · ★★★★★
   "Atendimento e ambiente diferenciado,  barbeiro Isaque nota 1000! Super recomendo."
